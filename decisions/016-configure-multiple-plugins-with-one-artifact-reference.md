# ADR: Configure multiple plugins with one artifact reference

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

## Decision

Allow one `ref://<image-name>` entry to carry a `members` map. Each key is the
existing plugin name after `!` in the concrete OCI package URL. Treat that name
as a public identifier scoped to the image. Publishers must keep it stable across
compatible releases. A directory rename that changes the identifier is a breaking
configuration change.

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

The equivalent configuration uses a single artifact reference:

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

### Resolution and configuration

1. Only an entry with `members` uses artifact lookup. Resolve the image basename
   against all concrete OCI catalog or include entries before filtering disabled
   plugins. Require a single repository and revision. Reject missing or ambiguous
   matches regardless of entry order. Preserve ordinary references and existing
   `{{inherit}}` behavior during migration.
2. Match keys exactly against the published selectors for that image. Use explicit
   catalog selectors when available. If a requested selector is absent, check the
   keys of the selected image's `io.backstage.dynamic-packages` metadata. This
   covers legacy overrides that select a sibling absent from the catalog.
   Reject unknown or unverifiable selectors with an actionable error. Never
   append unchecked input to an image URL.
3. Require a nonempty map. Each member supplies `enabled`, `pluginConfig`, or
   both. Reject artifact-level activation or configuration alongside `members`.
   Omitted members retain their defaults. A config-only change preserves the
   member's activation. Require explicit activation for a member without a
   catalog default. Discovering a sibling never activates it.
4. Expand requested members to concrete package entries using the same image
   revision and their respective selectors. Treat a pathless multi-plugin base
   as the image locator during expansion, so it cannot trigger a second install.
   Apply existing per-plugin override rules. Reject duplicate user overrides of
   the same member. Only enabled plugins contribute to the shared app config.

The operator must preserve the map in inline CR and ConfigMap inputs. When the
init container processes plugins, pass the request and its catalog context to
the TypeScript installer. When the operator processes plugins, expand before
filtering enabled packages and generating app config. Both paths must produce
the same result for either catalog order.

## Alternatives Considered

- **Use exported npm names.** These can survive directory moves, but require a
  mapping to selectors. Exported names can differ from source package names.
  A Backstage plugin ID can also be shared by frontend and backend packages.
- **Repeat a reference per plugin.** Separate entries with a suffix or selector
  repeat the artifact and make it harder to see which overrides belong together.
- **Apply one bare reference to every member.** A shared switch and config
  cannot express the example above. Changing bare references could also
  unexpectedly enable siblings on upgrade.

## Consequences

### Positive

Customers can configure siblings independently while inheriting one image
revision. Catalogs with explicit selectors need no new identity field or
additional registry lookup for those selectors.

### Negative

Publishers must document and preserve selector names. A missing catalog selector
can require registry access even for a disable request. Disconnected deployments
need complete catalog entries or accessible mirrored metadata.

### Neutral

Both processing modes need compatible readers before customers adopt the new
syntax. Older readers may silently ignore the map. Migration guidance should
show how to move each suffix into a member key and preserve its settings.
Removal of `{{inherit}}` is a separate decision.
