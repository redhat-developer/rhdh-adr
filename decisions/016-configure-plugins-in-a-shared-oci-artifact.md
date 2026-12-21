# ADR: Configure individual plugins packaged in one OCI image

## Context

A team running Red Hat Developer Hub (RHDH) needs a backend service in the
`east` region. The team wants to keep the web interface turned off. The
publisher ships both plugins in one package. How can the team configure
each plugin separately and still get version updates from RHDH?

**Open for review.** Should customers name the package and plugin together,
list plugins under one package, or just use individual plugin names?

### How to read a plugin reference

An **OCI image** is a package stored in a registry using the Open Container
Initiative (OCI) format. One image can contain
several dynamic plugins, each in its own directory. The **plugin catalog**
provides a list of available packages and their default settings. In this
example, the catalog lists two directories in the same image.

```text
oci://registry.example.org/team/tools:1.2
├── tools-ui          Web interface (frontend)
└── tools-backend     Service (backend)
```

The catalog entry for the backend is
`oci://registry.example.org/team/tools:1.2!tools-backend`.

| Part | Meaning |
| --- | --- |
| `registry.example.org/team` | Where the image is published |
| `tools` | Image name shared by both plugins |
| `1.2` | Image version tag chosen by the catalog |
| `!tools-backend` | The **selector** tells the installer which directory to extract |

### What customers write today

In `dynamic-plugins.yaml`, `{{inherit}}` asks RHDH to look up the image in
the catalog and use its location and version. The selector still chooses
the plugin. This example uses illustrative plugin names and settings.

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

Here, `enabled` controls whether RHDH installs a plugin. `pluginConfig` provides
the settings that plugin contributes to the application.

The goal is to replace `{{inherit}}` with `ref://`, a shorthand for looking up
a package in the catalog. For an image with one plugin, a name such as
`ref://search` can be enough. In our example, replacing both package strings
with `ref://tools` loses the information that distinguishes the two plugins.

### Why the same YAML can behave differently today

RHDH has two places where a short name can become a complete package URL.
The TypeScript installer runs before RHDH starts, including when teams deploy
with Helm. The RHDH operator, a Go program that manages deployments on
Kubernetes, can also perform the lookup. It can read catalog entries supplied
directly in its configuration (inline) before the installer runs.

Assume the only catalog entries are `tools:1.2!tools-ui` followed by
`tools:1.2!tools-backend`, both from the registry above. The table shows
which plugin would receive an override.

| Reference today | TypeScript installer using catalog files | Go operator resolving against inline catalog entries |
| --- | --- | --- |
| `ref://tools` | Frontend, because it appears first | No match |
| `ref://tools-backend` | No match | Backend |
| `ref://tools!tools-backend` | No match | No match |

The [installer](https://github.com/redhat-developer/rhdh-plugins/blob/ba91e0b110a4391e977e8d5105f72aafe3fb95fb/workspaces/install-dynamic-plugins/packages/install-dynamic-plugins/src/installer.ts#L253-L289)
looks up the image name and keeps the first match. Reversing the catalog
order sends the same override to the backend. The [operator](https://github.com/redhat-developer/rhdh-operator/blob/bbdda0f98f87bb2aedfcf174a2a8f39c27c06bdc/pkg/model/dynamic-plugins-reference.go#L154-L231)
uses the selector as the plugin name when present, following
[ADR-003](003-operator-plugin-config-processing.md#notes) and
[operator PR #3556](https://github.com/redhat-developer/rhdh-operator/pull/3556).

With `OPERATOR_DP_PROCESSING=true`, the operator must resolve the reference.
Even the legacy example can fail here because the operator looks for
`tools` before applying the selector. With processing off, the operator can
still resolve inline matches. It passes unmatched names to the installer
for another lookup.

## Decision

**The same catalog and customer settings must produce the same result**
across Helm and both operator modes, regardless of catalog order. In this
example, only `tools-backend` should be installed from the image, and only
its settings should contribute to the application configuration. If RHDH
cannot identify the plugin, it should explain which reference failed and why.

The open question is what customers should name in their YAML. We propose
choosing one of the following forms and preserving existing references with
a single clear meaning.

| Option | Main benefit | Main cost |
| --- | --- | --- |
| 1. Name the image and plugin together | Change only the package strings | Repeat the image name and keep the `!` suffix |
| 2. Name the image once and list its plugins | See all settings for one image together | Introduce a new field that older versions may ignore |
| 3. Name each plugin directly | Customers can ignore how plugins are packaged | Every plugin needs a unique name and a catalog entry |

The [design task](https://redhat.atlassian.net/browse/RHIDP-17645) asks for
one image reference without a path suffix. Choose **Option 2** if that
requirement stands. Options 1 and 3 require agreement to allow one reference
per plugin.

### Option 1 — Keep the selector on each reference

Replace everything before `!` with `ref://tools`. Keep the rest of each entry.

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

RHDH would look up `tools` by image name and use the suffix on each entry to choose
the directory. An image name helps distinguish identically named directories
in different images. Both lookup implementations need to understand this
combination, but the configuration fields stay the same.

### Option 2 — List the plugins under one image

Move each name after `!` into a new field called `members`. A member is one
plugin inside the image. Its settings go under its name.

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

RHDH would turn this group into two ordinary plugin entries before deciding
which ones to install. Require at least one member. Each member must supply
`enabled`, `pluginConfig`, or both. Reject those fields at the image level
when `members` is present so each setting has one clear owner.

### Option 3 — Look up each plugin by its catalog name

Use the operator's existing naming rule. Take the name after `!` when present.
Otherwise use the image name.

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

The operator already finds both plugins with these inline catalog entries.
The installer would need to learn the same rule. A publisher could move the
backend to another image without changing customer YAML if the catalog keeps
the name `tools-backend`.

There are two limits. If the catalog omits the backend, its name alone gives
RHDH no image to inspect. If a separate image is also named `tools-backend`,
the same reference could mean two different packages. Check for these cases
before migration and report both candidates when a name is ambiguous.

### What if I choose the version myself?

All three options preserve direct `oci://` references. Customers who already
specify a tag or digest can keep their existing entries.

| Goal | Example backend package |
| --- | --- |
| Choose a tag | `oci://registry.example.org/team/tools:1.2!tools-backend` |
| Pin the exact image contents | `oci://registry.example.org/team/tools@sha256:<digest>!tools-backend` |

A tag can point to different contents over time. A digest identifies fixed
contents. Replace `<digest>` with the full digest and use it on each entry
that must come from the same image. This proposal keeps version selection
in the catalog for `ref://` and leaves `members` on direct OCI URLs out of scope.

## Alternatives Considered

- **Use exported npm package names.** These names can survive directory
  moves, but RHDH needs a way to match them to directories. Exported names
  can differ from source package names. A Backstage plugin ID can also be
  shared by a frontend and backend.
- **Apply one set of settings to the whole image.** A single switch cannot
  turn the backend on while keeping the frontend off. It could also enable
  new plugins unexpectedly after an upgrade.

## Consequences

### What customers and publishers can expect

- **Existing defaults still apply.** Leaving out a plugin keeps its catalog
  defaults. Changing only its configuration preserves its enabled state.
  A plugin with no default needs an explicit `enabled` value. Discovering
  a new directory alone must never enable it.
- **Names must remain stable.** All three options can expose directory names.
  Renaming a published selector can break existing configurations.
- **Some lookups may need registry access.** Options 1 and 2 must verify an
  unlisted selector using the image's `io.backstage.dynamic-packages` metadata.
  Even a disable request could need this check. Disconnected installations
  need complete catalog entries or access to the metadata through a mirror.
  Option 3 always requires a catalog entry.
- **Upgrade before migrating.** Older versions may silently ignore `members`.
  Update the installer and operator before recommending the chosen syntax
  in warnings or migration guides. Removing `{{inherit}}` is separate work.

### What changes in each repository

The operator's Kubernetes custom resource definition (CRD) specifies which
fields users can put in their deployment configuration. Only Option 2 adds
a field to that API.

| Repository | Option 1 — Selector suffix | Option 2 — Members map | Option 3 — Catalog plugin name |
| --- | --- | --- | --- |
| `rhdh-plugins` | Split the image and selector before lookup. | Validate and expand members before filtering and merging. | Index individual names, preserve unambiguous image lookups and detect collisions. |
| `rhdh-operator` | Parse both parts in Go using the existing package field. | Extend the CRD and Go types. Expand members in operator mode or preserve them for the installer. | Reuse name extraction. Check ambiguity and fallback behavior in both modes. No new CRD field. |
| `rhdh-chart` | Already forwards the package string. | Existing template preserved nested settings in a render test. Document and validate the field. | Already forwards ordinary references. |
| `rhdh-plugin-export-overlays` | Reuse existing OCI selectors. | Use the same selectors as member keys. | Audit generated defaults for missing members and duplicate names. Publish missing entries before migration. |

For every option, `rhdh` must ship the updated installer and migration guide.

### How to verify consistent behavior

Run the same examples through Helm and the operator. Test both inline settings
and settings supplied in a Kubernetes ConfigMap, with operator processing on
and off where supported.

| Test | Expected result |
| --- | --- |
| Reverse the catalog order, including disabled entries | Only the backend runs and its region remains `east`. Look up names before filtering disabled entries. |
| Two repositories or versions match the image name in Options 1 and 2 | Report the ambiguity. Never select the first match. |
| A catalog entry names only the shared image | Use it to locate the image in Options 1 and 2. Do not install an extra copy. Reject unknown or unverifiable selectors. |
| A single-plugin image and its selector have different names | Preserve existing unambiguous references. Test collisions with other image and plugin names. |
| Two user entries target the same plugin | Report the duplicate and identify both entries. |
| Change only the configuration of a disabled plugin | Keep it disabled. Today the operator can enable it when `enabled` is omitted. |
| Two enabled plugins set different values for the same application setting | Report the conflicting key. Today Go can overwrite a value that TypeScript rejects. |
| Override a catalog version with a direct tag or digest for the same plugin | Install the requested revision once and preserve other plugins' settings. |

The last case needs explicit verification. The installer matches a plugin by
registry, repository and selector. The operator currently compares the full
package URL, including the version. Resolve any difference before documenting
which version takes precedence.
