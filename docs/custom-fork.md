# BierDav/rclone

`patched` is an upstream rclone release plus the fixes below, built into
`ghcr.io/bierdav/rclone:<release>-custom.<run>` by
`.github/workflows/custom-release.yml` on every push to `patched`. The image
is the upstream `rclone/rclone:<release>` image with the patched binary in
place of `/usr/local/bin/rclone`. The cluster runs it for `gdrive-s3`
(`rclone serve s3` over Google Drive).

Upstream's own workflows are disabled in this fork; only the custom release
runs.

## Patches

- **vfs-rename-over-pending-upload**: renaming a file that has no remote
  object yet over an existing file keeps the existing file's remote object,
  so the upload updates it and removing the file removes it. Without it,
  `serve s3` with `--vfs-cache-mode writes` left the old version of a key on
  the remote when the key was overwritten and deleted within the write-back
  window. An upload of the replaced file in progress is waited for (a queued
  one is dropped), and if the renamed file's own upload ran meanwhile its
  object is moved instead. Tests: `TestRWCacheRenameOverRemoteFile`,
  `TestRWCacheRenameOverUploadingFile` (vfs),
  `TestDeleteOverwriteDuringWriteback` (cmd/serve/s3).

- **vfs-wait-upload-of-deleted-file**: deleting a file whose upload is in
  progress waits for the upload instead of cancelling it, then removes the
  object it created. Google Drive completes an upload whose body it has,
  even when rclone gave up on the response, so a cancelled upload could
  leave the deleted file on Drive. Tests: `TestRWCacheRemoveDuringUpload`
  (vfs), `TestWriteBackRemoveDeletedWaitsForUpload` (vfs/vfscache/writeback).

Both are proposed upstream in rclone/rclone#10636.

- **vfs-open-at-first-read**: a read handle opens the object where its
  first read starts. Before, it opened at 0 and reopened at the offset, so
  every ranged GET in `serve s3` that didn't start at byte 0 cost two
  Google Drive round trips (about 1 s each) before the first byte. Video
  playback in Photos makes several such requests when it reads the moov
  atom at the end of a file. Upstream's `FIXME pending open could be more
  efficient in the presence of seek` in `readAt`. Tests:
  `TestReadFileHandleFirstReadAtOffset`,
  `TestReadFileHandleFirstSeekThenRead`,
  `TestReadFileHandleFirstReadAtStart` (vfs). Not proposed upstream yet.

- **drive-retry-429**: a request that Google Drive refuses with a 429 is
  retried like a 5xx. Google's front end answers single parts of a large
  upload with a 429 and an HTML page ("automated queries") that has no error
  reason, so rclone gave up on the whole file. After about 2.5 GB of one
  upload only every second or third part gets through: a 7 GB video failed on
  every try for two days, and needed up to 8 retries in a row for one part
  (`--low-level-retries` must allow that). Test: `TestResumableUploadRetry`
  (backend/drive). Not proposed upstream yet.

- **vfs-object-of-reloaded-upload**: when an upload that was still waiting
  in the VFS cache at a restart has finished, the file in the directory cache
  gets its object. Before, it looked deleted on the remote if its directory
  had been read during the upload: the first open emptied its cache file, and
  every read returned no data (`serve s3`: "unexpected EOF") until the entry
  expired. The remote was never affected. It matters since `drive-crypt` keeps
  its cache in a volume. Test: `TestRWCacheReadAfterReloadedUpload` (vfs). Not
  proposed upstream yet.

## Updating to a new release

Merge or rebase `patched` onto the new release tag, check that each patch
above is still needed (drop it once upstream has it), and push. The workflow
takes the release from `fs/versiontag.go`.
