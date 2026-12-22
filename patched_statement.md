# Codebase Change Statement: MetaCubeXD

**Current Codebase:** `zhfreal/metacubexd` (`main-patched`, Release `v1.281.0+patch1`)  
**Original Upstream Baseline:** `MetaCubeX/metacubexd` (Release `v1.281.0`)  
**Repository Location:** `./metacubexd-mine`  
**Status:** Production-Ready, Tested across Desktop, Web, and Embedded Router Deployments

---

## 1. Executive Summary

This document specifies the complete architectural, functional, and user-experience delta between the current codebase (`zhfreal/metacubexd @ main-patched`) and the original upstream baseline (`MetaCubeX/metacubexd v1.281.0`).

The modifications against original upstream are organized into two principal categories:

1. **New Features & UI/UX Extensions**: Load-balance active candidate node tagging with real-time strategy indicators (`least-load`, `round-robin`, `consistent-hashing`, `sticky-sessions`), pulsing visual badges, preview dot donut rings, and deterministic natural alphanumeric proxy node ordering.
2. **Bugfixes, Concurrency, Latency Synchronization & Deployment Remediations**: Complete synchronization of group RTT test history and provider metadata, second-resolution epoch timestamp deduplication eliminating ghost records, strict weak ordering compliance for disconnected node sorting stability, and relative subdirectory baseURL deployment for embedded router hosting (`/ui/`).

All changes are maintained strictly as a current-state delta against the original upstream baseline.

---

## 2. New Features

### 2.1 Load-Balance Active Candidate Node Tagging & Strategy Indicators (`packages/ui/`)

- **REST API Schema Extension (`packages/ui/types/index.ts`)**:
  - Extended the `Proxy` TypeScript interface with optional `strategy?: string` and `active?: string[]` metadata fields received from the Mihomo `/proxies` REST API.
  - Exposes the dynamic balancing pool members computed by Mihomo's load-balancer strategies (specifically `least-load`, `round-robin`, `consistent-hashing`, and `sticky-sessions`) directly to UI renderers.
- **Active Load-Balance Node Visual Accents (`packages/ui/components/ProxyNodeCard.vue`)**:
  - Added `isActiveInLB?: boolean` and `lbStrategy?: string` component props.
  - Implemented dynamic `proxy-card--active-lb` CSS styling with secondary glow accents (`border-secondary/70`, `shadow-[0_0_8px_color-mix(in_oklab,var(--color-secondary)_25%,transparent)]`).
  - Rendered a pulsing **`LB`** badge with a localized tooltip (_"Active in {strategy}"_).
  - Dynamically adjusted badge horizontal positioning when `isRecommended` is true to prevent visual badge collisions.
  - Made the `LB` badge consistently visible across all candidate pool nodes (including the node currently selected as `now`).
- **List Item & Table Row Visual Indicators (`ProxyNodeListItem.vue`, `ProxyNodeTableRow.vue`)**:
  - Added `isActiveInLB` and `lbStrategy` prop passthrough.
  - In `ProxyNodeListItem.vue`: Added `bg-secondary/10` background tint and `shadow-[inset_2px_0_var(--color-secondary)]` border styling alongside the pulsing **`LB`** badge.
  - In `ProxyNodeTableRow.vue`: Rendered the pulsing **`LB`** badge in place of the checkmark status column for non-`now` active candidate nodes.
- **Master-Detail View Strategy Badge (`ProxyMasterDetail.vue`)**:
  - Added dynamic strategy pill badge (e.g. `LEAST-LOAD`, `CONSISTENT-HASHING`) in the right-side detail group header.
  - Forwarded `isActiveInLB` and `lbStrategy` props down to all child `ProxyNodeListItem` instances.
- **Preview Dots & Group Previews (`ProxyPreviewDots.vue`, `ProxyNodePreview.vue`)**:
  - Added `activeNodes?: string[]` prop passthrough.
  - Rendered active candidate donut rings around preview dots, visually highlighting which nodes are actively serving load-balanced traffic directly from compact group summaries.
- **Group Title & Node Renderer Integration (`packages/ui/components/proxies/ProxyGroupTitle.vue`, `packages/ui/components/proxies/ProxyNodes.vue`)**:
  - Rendered strategy badge pill in `ProxyGroupTitle.vue` and forwarded `activeNodes` to `ProxyNodePreview`.
  - Bound `isActiveInLB` and `lbStrategy` in `ProxyNodes.vue` down to all node card, list, and table components.

### 2.2 Deterministic Natural Alphanumeric Proxy Node Ordering (`packages/ui/utils/index.ts`)

- **Natural Alphanumeric Sorting Engine**:
  - Implemented `compareNatural(a: string, b: string): number` using `a.localeCompare(b, undefined, { numeric: true, sensitivity: 'base' })`.
  - Replaced naive ASCII string comparisons across `NAME_ASC` and `NAME_DESC` ordering types so multi-digit numbered nodes (e.g. `node-2`, `node-10`, `w2-vless`, `w106-vless`) sort in natural human numerical order.
  - Applied `compareNatural` as the universal tie-breaker across latency and quality sort modes, guaranteeing identical, stable order across multiple UI re-renders and browser engines.

---

## 3. Bugfixes

### 3.1 Group RTT Test & Provider Proxy Latency History Synchronization Fix (`packages/ui/stores/proxies.ts`)

- **Root Cause in Upstream Baseline**:
  - Triggering an RTT test for an entire proxy group updated the latest delay on node cards, while nodes defined in both root config and proxy providers lost historical test records in tooltips.
  - `recordLatencyTestResult()` only called `replaceNodeLatency()`, omitting `appendLatencyHistoryEntry()`.
  - In `fetchProxiesImpl()`, when proxy nodes were defined under top-level `proxies:` (with empty `history: []` in `GET /proxies`) and also loaded via `proxy-providers` (with full history and `extra`), the provider's richer data was filtered out by `!(proxy.name in proxiesData)`.
- **Resolution**:
  - Unified latency history recording by directly invoking `appendLatencyHistoryEntry(resolvedNodeName, finalTestUrl, resultDelay)` inside `recordLatencyTestResult()`.
  - Merged provider `history`, `extra`, and `provider` metadata into root proxies when shared between `proxiesData` and `proxy-providers`.
  - Handled failed/timed-out nodes during group delay tests by recording timeout failure entries (`NOT_CONNECTED`) for unreturned members.
  - Chronologically derived `alive` state from the latest merged history entry (`latestEntry.delay > 0`), ensuring fresh test results take precedence over stale state.

### 3.2 Group RTT Test History Deduplication & Second-Resolution Epoch Normalization (`packages/ui/stores/proxies.ts`)

- **Root Cause in Upstream Baseline**:
  - `proxyGroupLatencyTest()` called `await fetchProxies()` and immediately followed with `recordLatencyTestResults()`, creating duplicate synthetic client-side entries on top of kernel records.
  - Deduplicating history by raw ISO timestamp strings failed across Go backend timezone offsets (e.g. `+08:00`) vs. JavaScript UTC ISO strings (`Z`), causing ghost duplicate records in client memory.
- **Resolution**:
  - Removed redundant post-fetch `recordLatencyTestResults()` from `proxyGroupLatencyTest()`, relying on `fetchProxies()` to synchronize authentic kernel state.
  - Removed duplicate `appendLatencyHistoryEntry()` calls in `proxyLatencyTest()` and `proxyProviderLatencyTest()`.
  - Implemented `mergeDelayHistories()` indexing and deduplicating entries by epoch second resolution (`Math.round(timestamp / 1000)`).
  - Added unit test assertions in `packages/ui/stores/__tests__/proxies.spec.ts` verifying latency history length preservation and second-resolution deduplication across providers.

### 3.3 Strict Weak Ordering Disconnected Node Stability Fix (`packages/ui/utils/index.ts`)

- **Root Cause in Upstream Baseline**:
  - In `sortProxiesByOrderingType`, the comparison logic for disconnected nodes returned `1` whenever `a.latency === NOT_CONNECTED` even when both `a` and `b` were disconnected, violating JavaScript's strict weak ordering contract and causing non-deterministic jumps on re-renders.
- **Resolution**:
  - Fixed strict weak ordering so when both nodes are disconnected (`aDis && bDis`), `diff = 0`, sinking disconnected nodes to the bottom while sorting them stably via `compareNatural(a.name, b.name)`.

### 3.4 Relative Subdirectory BaseURL Deployment for Embedded Router Environments (`packages/ui/nuxt.config.ts`, `package.json`)

- **Root Cause in Upstream Baseline**:
  - Hosting static dashboard assets under a subdirectory (such as Mihomo/OpenWrt `/ui/`) failed when Nuxt emitted root-relative `/_nuxt/...` asset URLs.
- **Resolution**:
  - Configured `appBaseURL = process.env.NUXT_APP_BASE_URL || './'` and `app.buildAssetsDir = process.env.NUXT_APP_BUILD_ASSETS_DIR || '_nuxt/'` in `packages/ui/nuxt.config.ts`, alongside `NUXT_PUBLIC_APP_VERSION` runtime version override.
  - Updated `build:ui` in `package.json` to explicitly set `NUXT_APP_BASE_URL=./`.

---

## 4. File Modification Matrix

| File Path                                            | Status       | Change Type              | Description of Delta Relative to Upstream Baseline (`v1.281.0`)                                                                                                                                                                                                 |
| :--------------------------------------------------- | :----------- | :----------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `packages/ui/types/index.ts`                         | **Modified** | **New Feature**          | Extended `Proxy` interface with `strategy?: string` and `active?: string[]` metadata fields.                                                                                                                                                                    |
| `packages/ui/components/ProxyNodeCard.vue`           | **Modified** | **New Feature**          | Added `isActiveInLB` and `lbStrategy` props, `proxy-card--active-lb` CSS glow styling, pulsing `LB` badge with tooltip, and collision prevention with `isRecommended`.                                                                                          |
| `packages/ui/components/ProxyNodeListItem.vue`       | **Modified** | **New Feature**          | Added `isActiveInLB` and `lbStrategy` props, `bg-secondary/10` background tint, inset shadow styling, and pulsing `LB` badge.                                                                                                                                   |
| `packages/ui/components/ProxyNodeTableRow.vue`       | **Modified** | **New Feature**          | Added `isActiveInLB` and `lbStrategy` props, rendering pulsing `LB` badge in status column.                                                                                                                                                                     |
| `packages/ui/components/ProxyMasterDetail.vue`       | **Modified** | **New Feature**          | Added strategy pill in detail group header and forwarded active candidate props to list items.                                                                                                                                                                  |
| `packages/ui/components/ProxyPreviewDots.vue`        | **Modified** | **New Feature**          | Added `activeNodes?: string[]` prop passthrough and active candidate donut rings around preview dots.                                                                                                                                                           |
| `packages/ui/components/ProxyNodePreview.vue`        | **Modified** | **New Feature**          | Forwarded `activeNodes` to `ProxyPreviewDots`.                                                                                                                                                                                                                  |
| `packages/ui/components/proxies/ProxyGroupTitle.vue` | **Modified** | **New Feature**          | Added strategy badge pill in group title and forwarded `activeNodes` to `ProxyNodePreview`.                                                                                                                                                                     |
| `packages/ui/components/proxies/ProxyNodes.vue`      | **Modified** | **New Feature**          | Forwarded `isActiveInLB` and `lbStrategy` props down to node cards, list items, and table rows for load-balance groups.                                                                                                                                         |
| `packages/ui/utils/index.ts`                         | **Modified** | **Feature & Bugfix**     | Implemented `compareNatural` natural alphanumeric string comparison helper; fixed strict weak ordering bug for disconnected nodes (`aDis && bDis => diff = 0`).                                                                                                 |
| `packages/ui/stores/proxies.ts`                      | **Modified** | **Bugfix**               | Unified latency history recording with `appendLatencyHistoryEntry`, merged provider metadata and `alive` derivation into root proxies, removed redundant duplicate recording in `proxyGroupLatencyTest`, and implemented second-resolution epoch deduplication. |
| `packages/ui/nuxt.config.ts`                         | **Modified** | **Deployment & Release** | Configured `appBaseURL = './'`, `app.buildAssetsDir = '_nuxt/'` for relative subpath hosting, and parameterized `appVersion`.                                                                                                                                   |
| `package.json`                                       | **Modified** | **Deployment & Release** | Bumped version to `1.281.0+patch1` and updated `build:ui` script to set `NUXT_APP_BASE_URL=./`.                                                                                                                                                                 |
| `apps/desktop/package.json`                          | **Modified** | **Release**              | Bumped version to `1.281.0+patch1`.                                                                                                                                                                                                                             |
| `packages/ui/package.json`                           | **Modified** | **Release**              | Bumped version to `1.281.0+patch1`.                                                                                                                                                                                                                             |
| `packages/ui/stores/__tests__/proxies.spec.ts`       | **Modified** | **Testing**              | Added unit tests verifying latency history preservation, second-resolution deduplication, and provider metadata merging.                                                                                                                                        |
