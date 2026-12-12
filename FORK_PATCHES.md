# Google Chat fork patch stack

Base: upstream OpenClaw `main` at `888703c4af1125188e0151ce1a2bb0a8b66bc3fa` (2026-12-12). Branch: `maintain/googlechat-patch-stack-2026-12-12`.

## Policy

- Always rebase this stack onto the latest upstream `main`. Never pin it to an old base or a release tag.
- Keep each layer a separate commit. On every refresh, compare each layer with upstream and drop it as soon as upstream does the same.
- Keep fork patches minimal. Prefer upstreaming a layer to carrying it.

## Layers in replay order

1. `6682c8944c4` keeps sessions separate within a space when `sessionThread` is enabled. Delivery still targets the space.
2. `afd8a073f34` requests Chat markup on create and edit to preserve link syntax and line breaks.
3. `23897c6733e` applies group routing and mention policy to human DMs with an app added, keeping them separate from the owner's session.
4. `716aa69c376` renders and chunks tool sends in one thread and reports delivered chunks so a final answer is acknowledged once.
5. `a857654dc38` keeps one editable activity message ahead of final answers and clears it after confirmed delivery.
6. `78f84229133` folds progress for the same space and thread into the activity message using a host-controlled marker.
7. `9c019549d0d` preserves media, multi-part progress and queued answers outside that fold.
8. `d75cf169c44` delivers long automatic progress in full.

Upstream now passes the channel context and observed delivery callback through the followup runner. The November patch to core followup delivery and its redundant test were dropped. Keep the Google Chat handling of that callback.

## Refresh

Compare each layer with upstream main before replaying it. Regenerate metadata with `pnpm config:channels:gen` and `pnpm config:docs:gen`. Build and test Google Chat, session keys, message-tool execution and queued delivery. Back up runtime state before migrations and check gateway health and a real model turn after restart.
