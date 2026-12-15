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

## Updating to a new release

Merge or rebase `patched` onto the new release tag, check that each patch
above is still needed (drop it once upstream has it), and push. The workflow
takes the release from `fs/versiontag.go`.
