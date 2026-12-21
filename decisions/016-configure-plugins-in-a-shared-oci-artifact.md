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

For example, assume the catalog supplies `oci://registry.example.org/team/tools:1.2`
with members `tools-ui` and `tools-backend`. A customer can migrate from this
configuration:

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

Choose one public syntax for multi-plugin references. The decision is open
for review. **Option 1** is the smallest migration if the feature owner agrees
to retain suffixes and allow repeated references. **Option 2** meets the
[current spike requirements](https://redhat.atlassian.net/browse/RHIDP-17645)
for one artifact reference without a path suffix. Prefer Option 2 if those
requirements stand. Supporting both would introduce two ways to express the
same override and require rules for mixing them.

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

### Comparison

| Question | Option 1 | Option 2 |
| --- | --- | --- |
| What changes in customer YAML? | Edit each package string | Group entries by image |
| How many references for two plugins? | Two | One |
| Where is the existing selector visible? | Package suffix | Member key |
| What changes in both resolvers? | Parse a qualified ref | Expand a new map |
| Meets the spike as written? | No | Yes |

### Choosing a tag or digest

Both options preserve direct OCI references. Only customers using
`{{inherit}}` need to migrate. Use `ref://` to follow the catalog's registry,
repository and revision. Use `oci://` to choose a tag or pin a digest.

| Version choice for the backend | Option 1 | Option 2 |
| --- | --- | --- |
| Follow the catalog | `ref://tools!tools-backend` | `ref://tools` with `tools-backend` under `members` |
| Choose a tag | `oci://registry.example.org/team/tools:1.2!tools-backend` | Same direct OCI reference as Option 1 |
| Pin a digest | `oci://registry.example.org/team/tools@sha256:<digest>!tools-backend` | Same direct OCI reference as Option 1 |

A tag can move. To keep both plugins on the same immutable image, use the
same full digest on both direct entries and retain their respective selectors.
Neither option adds tag or digest overrides to `ref://`. Supporting `members`
on a direct OCI reference would be a separate extension to Option 2.

### Repository impact

Both options require changes to the TypeScript installer and the Go operator.
Only Option 2 adds a field to the operator API.

| Repository | Option 1 — Selector suffix | Option 2 — Members map |
| --- | --- | --- |
| `rhdh-plugins` | Parse the suffix before catalog lookup so the installer resolves the image and keeps the requested selector. | Validate and expand the map into individual package entries before the installer merges overrides and filters disabled plugins. |
| `rhdh-operator` | Teach the Go resolver to match the image and selector separately. The existing `package` string carries both, so the CRD stays unchanged. | Extend the CRD and Go types so inline and ConfigMap processing preserve the map. Expand it in operator mode or forward it to the installer in init container mode. |
| `rhdh-chart` | No template change expected. The chart already forwards the package string. | No template change expected. The existing chart rendered `dynamicPlugins.plugins` with nested member settings intact. Schema validation and examples can document the new field. |
| `rhdh-plugin-export-overlays` | No catalog format change expected. Existing OCI entries already carry selectors after `!`. | No catalog format change expected. The map keys reuse those same selectors. |

For either option, `rhdh` must consume the updated installer dependency so the
hub image supports the syntax. Update the migration guide and add end-to-end
tests for Helm and both operator processing modes. Verify that the example
keeps the frontend disabled and applies the backend configuration regardless
of catalog order.

Also test a catalog default and a direct override for the same registry,
repository and selector with a different tag or digest. The TypeScript installer
keys OCI entries by repository (including registry) and selector, while the Go
operator merges by full package string, including the revision. Verify that
each mode installs the requested revision exactly once and leaves sibling
settings intact. Treat differences as a compatibility issue to resolve before
documenting override precedence.

### Resolution rules for either option

1. For the new `ref://` syntax, resolve the image basename against all concrete OCI
   catalog or include entries before filtering disabled plugins. Require a
   single repository and revision. Reject missing or ambiguous matches
   regardless of entry order. Preserve ordinary references and existing
   `{{inherit}}` behavior during migration.
2. Match the selector exactly against published selectors for that image.
   Use explicit catalog selectors when available. If a requested selector
   is absent, check the keys of the selected image's
   `io.backstage.dynamic-packages` metadata. This covers legacy overrides
   that select a sibling absent from the catalog. Reject unknown or
   unverifiable selectors with an actionable error.
3. Resolve each override to a concrete package using the same image revision.
   Treat a pathless multi-plugin base as the image locator so it cannot trigger
   a second install. Reject duplicate user overrides of the same member.
   Omitted members retain their defaults. A config-only change preserves
   activation. Require explicit activation for a member without a default.
4. Apply the same rules in the TypeScript installer and operator processing
   mode. Only enabled plugins contribute to the shared app config.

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

Both options expose directory names. Moving a selector into a map changes
where customers write it, but a directory rename still breaks configuration.
Publishers must document and preserve selector names. A missing catalog selector
can require registry access even for a disable request. Disconnected deployments
need complete catalog entries or accessible mirrored metadata.

### Neutral

Both processing modes need compatible readers before customers adopt the new
syntax. Deprecation warnings should point customers to the selected syntax
once it ships. Removal of `{{inherit}}` is a separate decision.
