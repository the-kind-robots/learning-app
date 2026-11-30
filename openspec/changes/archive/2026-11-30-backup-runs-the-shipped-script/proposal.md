## Why

The backup unit runs a copy of `backup.sh` in the `dbmaintainer` home, and that copy is made once: the `tmpfiles.d` `C` line copies only while the destination does not exist (#836). An install over an earlier package keeps the earlier script running, so whatever a later package changes in it — what goes into the archive, how the snapshot is checked — never runs there.

## Changes

- The backup unit runs `/usr/share/learning-app/backup.sh`, the file the package installs, in place. The `tmpfiles.d` line that copied it is gone.
- postinst removes the copy an earlier package left in the `dbmaintainer` home.
- The staging smoke installs the package over itself with a changed `backup.sh`, onto a home that still holds the old copy, and proves the next backup run executes the shipped script and no copy is left.

## Capabilities

### New Capabilities

### Modified Capabilities
- `backup-pipeline`: the backup runs the script the installed package ships — [delta](specs/backup-pipeline/spec.md).

## Decisions

- The unit runs the shipped file in place — over postinst reinstalling the copy on every configure. Only dpkg writes that file, so the service, whose home is writable to it, cannot change the code it runs, and there is no second copy to keep in step.
- The old copy is removed, not left: nothing runs it any more, and a script at the path the operations reference named would be read as the one that runs.
- The removal is a plain `rm -f` in postinst — over a `tmpfiles.d` `r` line, which postinst's `systemd-tmpfiles --create` does not apply, and `--remove` would apply every package's removal lines. It runs on every configure: the package version does not change between builds, so there is nothing to gate it on, and it is idempotent.
- `WorkingDirectory=~` stays. The script reads nothing relative to it; keeping it changes nothing about the run but the file it executes.
