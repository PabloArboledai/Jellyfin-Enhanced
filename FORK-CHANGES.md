# CiverPlay fork of Jellyfin Enhanced

Maintained fork of [n00bcodr/Jellyfin-Enhanced](https://github.com/n00bcodr/Jellyfin-Enhanced)
(GPL-3.0; see `LICENSE`). The functional upstream base is kept intact;
CiverPlay changes land as small, separate, verified commits on top of an
upstream release tag. Future improvements go in their own commits and are
verified with the CiverPlay agent profile matrix before deploying.

- Branch: `civerplay/main`
- Remote `upstream`: https://github.com/n00bcodr/Jellyfin-Enhanced.git
- Base: tag `12.19.0.0` (commit `d069c38269ccfdc751f5f594bc53108e061ac363`)
- License: GPL-3.0. The corresponding source for any deployed build is
  this branch; modifications are marked in code comments and below.

## Updating from upstream

Never overwrite the fork with a new upstream release. Instead:

1. `git fetch upstream --tags`
2. `git merge <new-upstream-tag>` into `civerplay/main`; resolve conflicts
   keeping both sides (upstream fix + CiverPlay change).
3. Bump the fork version in `JellyfinEnhanced.csproj`
   (AssemblyVersion/FileVersion) past the upstream version.
4. Rebuild with the reproducible build script, deploy with backup, and
   verify the full agent profile matrix (admin / family / Series /
   wide non-admin / new registration) before calling it done.
5. Add an entry below for every CiverPlay change.

Plugin auto-update stays OFF on the server (`autoUpdate: false` in
`meta.json`): updating Jellyfin Enhanced always goes through this fork.

## CiverPlay changes

### 12.19.0.1 — 2026-12-15 — Sidebar entries are admin-only

Why: CiverPlay non-admin profiles must not see the "Jellyfin Enhanced"
sidebar section (Enhanced Panel + Bookmarks link). Upstream has no
per-role/per-user switch for the sidebar: Bookmarks depends on a global
flag and the panel button is created unconditionally. Hiding nodes with
external CSS/JS was explicitly rejected; the plugin itself now decides.

What changed (3 small guards + version bump):

- Server (`Controllers/JellyfinEnhancedController.cs`): `BuildPublicConfig`
  adds `SidebarEntriesEnabled = IsAdminUser()`, computed per request from
  the caller's role. Anonymous and non-admin callers get `false`.
- Client (`js/enhanced/settingspanel/ui-entry-points.js`):
  `JE.addPluginMenuButton()` returns without creating the section/link
  nodes when the flag is not `true` (fail closed). Other sidebar entries
  that append into that section (Bookmarks, Calendar, Downloads, Hidden
  Content) therefore never appear for non-admins either.
- Client (`js/enhanced/bookmarks/bookmarks-library-entry.js` and
  `bookmarks-library-page.js`): `injectNavigation()` returns early when
  the flag is not `true`. The Bookmarks feature itself stays enabled
  outside the sidebar; `BookmarksEnabled` is untouched.
- Version: AssemblyVersion/FileVersion 12.19.0.0 → 12.19.0.1.

Authorized by the server owner on 2026-12-15. Verified with the CiverPlay
agent profile matrix (see the deployment report in the CiverPlay ops
workspace): admin accounts keep the section, every non-admin type has the
nodes absent from the DOM (not hidden), mobile and desktop.
