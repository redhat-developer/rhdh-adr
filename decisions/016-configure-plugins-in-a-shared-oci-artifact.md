# ADR: Configure plugins in a shared OCI artifact

## Context

A platform engineer may want to enable a backend plugin, supply its configuration,
and disable the frontend bundled in the same OCI image. Today this can require
repeating the image URL and selecting a directory with `!plugin-path` on each entry.

A bare `ref://` resolves to one package. When an image has several catalog entries,
the TypeScript installer can pick the first matching image name. The operator
uses the name after `!` when present, as described in
[ADR-003](003-operator-plugin-config-processing.md#notes). Replacing each legacy
reference with the same bare reference can therefore target the wrong plugin or
fail lookup. Customers need an unambiguous migration before RHDH removes
`{{inherit}}`.

### Why the processing mode matters

Consider two catalog entries for the same image, with selectors that differ
from its name. Assume these are the only entries available to each resolver.

- `oci://registry.example.org/team/tools:1.2!tools-ui`
- `oci://registry.example.org/team/tools:1.2!tools-backend`

| Customer input today | TypeScript installer with these includes | Go operator with these inline defaults and strict resolution |
| --- | --- | --- |
| `ref://tools` | Selects the first entry. Reversing the list changes the target. | No matching plugin |
| `ref://tools-backend` | No matching image | Selects the backend |
| `ref://tools!tools-backend` | No matching image | No matching plugin |

The [installer](https://github.com/redhat-developer/rhdh-plugins/blob/ba91e0b110a4391e977e8d5105f72aafe3fb95fb/workspaces/install-dynamic-plugins/packages/install-dynamic-plugins/src/installer.ts#L253-L289)
indexes image names. The [operator](https://github.com/redhat-developer/rhdh-operator/blob/bbdda0f98f87bb2aedfcf174a2a8f39c27c06bdc/pkg/model/dynamic-plugins-reference.go#L154-L231)
compares the reference with each plugin's extracted name. This lets it
distinguish two directories in the same image. See
[operator PR #3556](https://github.com/redhat-developer/rhdh-operator/pull/3556).
With operator processing off, inline matches can still resolve in Go.
Unmatched references can pass through to the installer, where lookup can
still fail.

The following legacy installer configuration is the migration example.
Strict Go lookup can also fail here because it looks for a base named
`tools` before applying the selector.

```yaml
plugins:
  - package: oci://registry.example.org/team/tools:{{inherit}}!tools-ui
    enabled: false
  - package: oci://registry.example.org/team/tools:{{inherit}}!tools-backend
    enabled: true
    pluginConfig:
      tools:
        region: east
```

## Decision

Use one resolution contract across Helm and both operator processing modes.
Given equivalent catalog data and user settings, switching modes or reversing
catalog order must preserve the selected packages, activation and application
configuration, or produce the same actionable error.

The syntax remains open for review. **Option 2** is the only choice that meets
the [current spike requirements](https://redhat.atlassian.net/browse/RHIDP-17645)
for one suffix-free artifact reference. If the feature owner accepts one
reference per plugin, **Option 1** minimizes migration work and **Option 3**
extends an existing operator convention. Choose one migration syntax and
preserve existing unambiguous references.

### Option 1 — Keep the selector on each reference

Replace the registry, repository and `{{inherit}}` tag with `ref://<image-name>`.
Keep each selector and its settings in place.

```yaml
plugins:
  - package: ref://tools!tools-ui
    enabled: false
  - package: ref://tools!tools-backend
    enabled: true
    pluginConfig:
      tools:
        region: east
```

Both resolvers would split the reference at the first `!`, look up `tools`
by image name and select the requested plugin. For example, the second entry
resolves to `oci://registry.example.org/team/tools:1.2!tools-backend`.
This keeps the existing flat configuration and needs no new CRD field.
Customers repeat the image name for each plugin and still use path suffixes.

### Option 2 — Group members under one artifact reference

Move each selector into a `members` map and keep its settings together.

```yaml
plugins:
  - package: ref://tools
    members:
      tools-ui:
        enabled: false
      tools-backend:
        enabled: true
        pluginConfig:
          tools:
            region: east
```

Require a nonempty map. Each member supplies `enabled`, `pluginConfig`, or
both. Reject artifact-level activation or configuration alongside `members`.
The operator must preserve the map in its CRD, inline configuration and
ConfigMap handling. Each resolver must expand the map before filtering
disabled packages. Older readers may silently ignore the map.

### Option 3 — Reference individual catalog plugins

Use the name that ADR-003 assigns to each catalog entry. For an OCI URL
with a selector, use the text after the first `!`. Otherwise use the image
basename. The two names can differ, as they do in this example.

```yaml
plugins:
  - package: ref://tools-ui
    enabled: false
  - package: ref://tools-backend
    enabled: true
    pluginConfig:
      tools:
        region: east
```

The operator already resolves these references against the two inline entries.
The installer would need to index individual names too. Every configurable
member needs a catalog entry. A bare plugin name cannot identify which image
to inspect for an unlisted sibling.

Preserve an existing image-name reference when it has one unambiguous target.
If a name matches both a selector and a different image, reject the ambiguity
and identify both candidates. For example, a separate image named
`tools-backend` could collide with the backend above. Audit such collisions
before rollout. Moving a plugin to another image preserves customer YAML
only if the catalog continues to expose the same name.

### Benefits and trade-offs

| Option | Benefits | Costs and limitations |
| --- | --- | --- |
| 1. Selector suffix | Edit only the package string. The image disambiguates identical selectors. | Repeats the artifact and retains the suffix. Both constraints need revisiting. |
| 2. Members map | One reference selects the revision for all configured siblings. Meets the spike as written. | Introduces a nested API and CRD change. Older readers may ignore the map. |
| 3. Catalog plugin name | Uses ordinary plugin YAML and existing Go lookup. Customers need no image name. | Requires unique names and complete catalog coverage. Uses multiple references and can collide with legacy image names. |

### Choosing a tag or digest

All three options keep `ref://` catalog-managed. Existing direct OCI
references remain valid. To select a tag use
`oci://registry.example.org/team/tools:1.2!tools-backend`. To pin an immutable
revision use `oci://registry.example.org/team/tools@sha256:<digest>!tools-backend`.
Repeat the full digest for each sibling that must use the same image.
Extending `members` to direct OCI references is outside this decision.

### Repository impact

| Repository | Option 1 — Selector suffix | Option 2 — Members map | Option 3 — Catalog plugin name |
| --- | --- | --- | --- |
| `rhdh-plugins` | Split the image and selector before lookup. | Validate and expand members before filtering and merging. | Index individual names, preserve unambiguous image lookups and detect collisions. |
| `rhdh-operator` | Parse both parts in Go using the existing package field. | Extend the CRD and Go types. Expand members in operator mode or preserve them for the installer. | Reuse name extraction. Check ambiguity and fallback behavior in both modes. No new CRD field. |
| `rhdh-chart` | Already forwards the package string. | Existing template preserved nested settings in a render test. Document and validate the field. | Already forwards ordinary references. |
| `rhdh-plugin-export-overlays` | Reuse existing OCI selectors. | Use the same selectors as member keys. | Audit generated defaults for missing members and duplicate names. Publish missing entries before migration. |

For all options, update the installer dependency and migration guide in
`rhdh`. Run the same fixtures through Helm, inline CR and ConfigMap inputs
with operator processing on and off where applicable. Reverse catalog order,
include disabled defaults, and verify the frontend stays disabled and only
the backend contributes configuration. Cover a missing sibling, duplicate
names and a single-plugin image whose name differs from its selector.

Also test a catalog default and a direct override for the same registry,
repository and selector with a different tag or digest. The TypeScript installer
keys OCI entries by repository (including registry) and selector, while the Go
operator merges by full package string, including the revision. Verify that
each mode installs the requested revision exactly once and leaves sibling
settings intact. Treat differences as a compatibility issue to resolve before
documenting override precedence.

### Resolution rules

1. For Options 1 and 2, resolve the image basename against concrete OCI
   entries before filtering disabled plugins. Require one repository and
   revision. For Option 3, look up the complete catalog entry by name as
   described above. Reject ambiguous matches in every mode.
2. For Options 1 and 2, use explicit catalog selectors when available.
   If the requested sibling is missing, verify the selector against the
   selected image's `io.backstage.dynamic-packages` metadata. Reject unknown
   or unverifiable selectors. Option 3 requires a catalog match.
3. Resolve each override to its concrete catalog package and revision.
   Treat a pathless multi-plugin base as the image locator so it cannot trigger
   a second install. Reject duplicate user overrides of the same member.
   Omitted members retain their defaults. A config-only change preserves
   activation. Require explicit activation for a member without a default.
4. Apply the same rules in the TypeScript installer and operator processing
   mode. Only enabled plugins contribute to the shared app config.
   Test config-only overrides of disabled defaults and conflicting scalar
   settings from two enabled plugins. Today a Go overlay can enable a plugin
   when activation is omitted, and Go can overwrite a conflicting scalar
   that TypeScript rejects. Require an explicit error for conflicting values
   in the new flow, independent of iteration order.

## Alternatives Considered

- **Use exported npm names.** These can survive directory moves, but require a
  mapping to selectors. Exported names can differ from source package names.
  A Backstage plugin ID can also be shared by frontend and backend packages.
- **Apply one bare reference to every member.** A shared switch and config
  cannot express the example above. Changing bare references could also
  unexpectedly enable siblings on upgrade.

## Consequences

### Positive

Customers can configure siblings independently while inheriting one image
revision. Catalogs with explicit selectors need no new identity field or
additional registry lookup for those selectors.

### Negative

All three options can expose directory names. Publishers must preserve those
identifiers across compatible releases. For Options 1 and 2, a missing selector
can require registry access even for a disable request. Disconnected deployments
need complete catalog entries or accessible mirrored metadata.

### Neutral

Both processing modes need compatible readers before customers adopt the new
syntax. Deprecation warnings should point customers to the selected syntax
once it ships. Removal of `{{inherit}}` is a separate decision.
