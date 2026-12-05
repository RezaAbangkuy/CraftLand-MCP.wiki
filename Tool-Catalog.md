# Tool Catalog

Every tool that CraftLand MCP exposes: the 104 mirrored from Craftland, plus 3 proxy tools and 4 file tools.

> [!IMPORTANT]
> This page is a snapshot. The proxy always serves the **live list** it reads from Craftland on startup, so the real catalog can differ if Craftland adds or changes tools. Use `proxy_find_tools` to see current descriptions and required arguments. The full table with one-line descriptions is in `docs/tools.md` in the repository.

## Summary

| Group | Tools | Typical use |
|---|---|---|
| Asset | 14 | List, open, save, import, refresh, delete assets and browse the asset store |
| Entities and components | 12 | Create, read, search, update, clone and remove entities and their components |
| Create new assets | 11 | New scenes, UI, materials, particles, animation controllers, behavior trees, timelines, ECA scripts |
| Prefabs | 5 | Create, instantiate and detach prefabs |
| Scene, camera, UI | 9 | Base maps, ground info, camera state, screenshots, UI snapshots |
| Timeline | 8 | Read and edit tracks, items, keyframes and settings |
| Behavior tree and definitions | 5 | Node templates and project definitions |
| ECA catalog | 12 | Look up ECA actions, events, types, valuations and block schemas |
| ECA graph and scripts | 17 | Read and edit ECA graphs block by block |
| FC registration | 3 | List, create or update, and remove FC asset registrations |
| Game and editor | 8 | Build, read the console, manage modification modules |
| **Mirrored from Craftland** | **104** | |
| Proxy tools | 3 | `proxy_batch`, `proxy_find_tools`, `proxy_diagnose` |
| File tools | 4 | Only with `CRAFTLAND_PROJECT_DIR` |

## Mirrored tools by group

### Asset (14)

`asset-list`, `asset-get`, `asset-open`, `asset-save`, `asset-refresh`, `asset-import`, `asset-delete`, `asset-set-property`, `read-raw-asset`, `asset-supported-types`, `asset-library-categories`, `asset-store-categories`, `asset-store-search`, `asset-store-open`

### Entities and components (12)

`asset-entity-create`, `asset-entity-get`, `asset-entity-search`, `asset-entity-update`, `asset-entity-update-components`, `asset-entity-remove`, `asset-entity-clone`, `asset-entity-get-bounding-box`, `entity-eca-script-update`, `entity-type-schemas-get`, `component-list`, `component-schema-get`

### Create new assets (11)

`scene-create`, `ui-create`, `material-create`, `particle-create`, `physics-material-create`, `playerdata-create`, `bodypart-create`, `animationcontroller-create`, `behavior-tree-create`, `timeline-create`, `eca-create`

### Prefabs (5)

`prefab-create`, `prefab-create-from-entity`, `prefab-instantiate`, `prefab-detach`, `prefab-detach-all`

### Scene, camera, UI (9)

`scene-map-list`, `scene-ground-info`, `scene-ground-height`, `scene-map-regions`, `camera-get-state`, `camera-set-state`, `camera-reset`, `camera-screenshot`, `ui-snapshot`

> `scene-map-list` is required before `scene-create`.

### Timeline (8)

`timeline-get`, `timeline-add-track`, `timeline-add-item`, `timeline-delete`, `timeline-describe-properties`, `timeline-set-property`, `timeline-set-settings`, `timeline-save`

### Behavior tree and definitions (5)

`behavior-tree-list-node-templates`, `definition-list`, `definition-get`, `definition-upsert`, `definition-delete`

### ECA catalog (12)

`eca-list-actions`, `eca-get-action`, `eca-list-events`, `eca-get-event`, `eca-list-types`, `eca-get-type`, `eca-list-valuations`, `eca-get-valuation`, `eca-list-addable-components`, `eca-get-block-type`, `eca-block-config-list`, `eca-block-config-get`

### ECA graph and scripts (17)

`eca-graph-get`, `eca-graph-get-block`, `eca-graph-add-block`, `eca-graph-remove-block`, `eca-graph-connect`, `eca-graph-disconnect`, `eca-graph-set-field`, `eca-graph-set-extra-state`, `eca-graph-copy-blocks`, `eca-graph-paste-blocks`, `eca-graph-add-variable`, `eca-graph-remove-variable`, `eca-graph-list-variables`, `eca-graph-set-component-types`, `eca-graph-apply-operations`, `eca-graph-recommend`, `eca-check-export`

> `eca-graph-apply-operations` applies many graph operations with a single load and save. It is the fastest way to edit a graph.

### FC registration (3)

`fc-asset-registration-list`, `fc-asset-registration-upsert`, `fc-asset-registration-remove`

> The upsert and remove tools support `dryRun`.

### Game and editor (8)

`game-build`, `game-console-get-logs`, `game-console-add-log`, `game-console-clear`, `game-console-subscribe`, `modification-list-available`, `modification-set-state`, `requirement-intake-report`

## Tools that change or destroy data

These are the ones most worth reviewing before you give an agent broad access. Consider blocking some of them with `CRAFTLAND_DENY`.

| Tool | Why it deserves care |
|---|---|
| `asset-delete` | Deletes an asset and cannot be undone |
| `asset-entity-remove` | Removes an entity |
| `fc-asset-registration-remove` | Removes a registration |
| `definition-delete` | Deletes a definition |
| `timeline-delete` | Deletes tracks or items |
| `prefab-detach-all` | Detaches an entire subtree from its prefab links |
| `game-console-clear` | Clears the editor console, which `proxy_diagnose` relies on |

## Cached lookups

These read-only tools are cached for the configured TTL:

`entity-type-schemas-get`, `component-list`, `component-schema-get`, `eca-list-actions`, `eca-list-events`, `eca-list-types`, `eca-list-valuations`, `eca-list-addable-components`, `eca-get-action`, `eca-get-event`, `eca-get-type`, `eca-get-valuation`, `eca-get-block-type`, `eca-block-config-list`, `eca-block-config-get`, `asset-supported-types`, `asset-library-categories`, `asset-store-categories`, `scene-map-list`, `behavior-tree-list-node-templates`

State-dependent tools such as `asset-get`, `asset-list` and `asset-entity-get` are never cached. See [Architecture](Architecture#read-cache).

Next: [Workflows](Workflows)
