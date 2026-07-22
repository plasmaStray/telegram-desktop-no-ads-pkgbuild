# Repository instructions

## Purpose

This repository maintains a local custom build of
`vehlwn/telegram-desktop-no-ads-pkgbuild`. The customization keeps the useful
ad-removal and UI-cleanup patches while preserving normal Telegram Desktop
features.

The remote `origin` is the upstream repository. There is no separate remote
fork. Upstream development lives on `origin/master`; all local customization
belongs on `custom_patch`.

## Branch policy

- Treat `origin/master` as read-only upstream state.
- Make and commit local changes only on `custom_patch` unless the user says
  otherwise.
- When an upstream update is requested, fetch `origin` and rebase
  `custom_patch` onto `origin/master`. Do not merge upstream into the custom
  branch unless the user explicitly requests a merge.
- Do not push, force-push, rewrite published refs, or create another remote
  without an explicit request.
- Preserve unrelated local and untracked files. Build outputs are disposable,
  but do not delete them unless asked.

## Patch policy

`remove-ads.patch` comes from the upstream package, but the custom branch must
retain only the patches with these purposes:

- update the source `.gitignore`;
- disable sponsored messages;
- disable sponsored ads on videos;
- disable stories;
- disable reply background color;
- disable reply background emoji;
- allow copying text from restricted posts;
- remove top-bar suggestions and premium ads;
- remove AI buttons, including buttons in message input and image captions.

The custom build must preserve these standard features:

- reactions and the “who reacted” UI;
- webpage previews for outgoing and incoming messages;
- pinning and the pinned-message bar;
- voice/video message recording;
- private and group calls;
- mute/unmute controls;
- click-to-copy behavior for monospace/code text.

Identify upstream patches by their subject and behavior, not by their numeric
position. Patch numbers and implementation details may change between Telegram
versions. Preserve upstream patch headers where practical; missing numbers in
the retained mailbox series do not need to be renumbered.

When refreshing `remove-ads.patch`:

1. Start from the version on the new `origin/master`.
2. Select the allowed patches by semantic purpose.
3. Review changed or newly introduced upstream patches instead of silently
   accepting them. Ask the user if a new patch changes user-visible behavior
   and is not covered by the policy above.
4. Ensure none of the preserved Telegram features are disabled indirectly by
   the retained diff.
5. Update the `sha256sums` entry for a modified local patch; do not replace a
   real checksum with `SKIP` merely to avoid recalculating it.

## Packaging policy

- Keep `options=('!debug')`: do not create the large split debug package.
- Do not disable LTO in `PKGBUILD` or strip LTO flags from CMake. The current
  build machine has enough memory, and LTO follows the system makepkg policy.
- Preserve new dependencies, compatibility patches, checksums, and build-system
  changes introduced by upstream unless they conflict with this customization.
- Do not hard-code assumptions from an old Telegram version. Compare the full
  upstream `PKGBUILD` during every version update.

## Validation

For ordinary edits, run focused inexpensive checks such as:

- `bash -n PKGBUILD`
- `git diff --check`
- inspect all `Subject: [PATCH ...]` lines in `remove-ads.patch`
- verify that the patch checksum in `PKGBUILD` matches the file when it changes

Downloading sources, applying patches with makepkg, or performing other
moderately expensive validation is appropriate when needed for an update.

Do not run the full `makepkg -se` compilation unless the user explicitly asks
for a build. A full build compiles Telegram Desktop and creates the installable
Arch Linux package; it can take hours. Likewise, do not install a built package
with `pacman -U` unless explicitly requested.

## Local artifacts

Build logs, downloaded source archives, `src/`, `pkg/`, `td/`, and generated
package archives are local artifacts and must remain untracked.
