## 1. Staging smoke

- [x] 1.1 `smoke.sh`: the installed package with one line added to `backup.sh`, installed over itself onto a home holding the old copy; the next backup run executes the added line (fails on `master`: the copy runs) and no copy is left; the package as built goes back

## 2. Package

- [x] 2.1 `learning-app-backup-db.service`: `ExecStart` runs `/usr/share/learning-app/backup.sh`
- [x] 2.2 `tmpfiles.d`: the `C` line that copied the script is gone
- [x] 2.3 postinst removes `/var/lib/dbmaintainer/backup.sh`
- [x] 2.4 `docs/ops/server-configuration.md` and `infra/staging/README.md` name the shipped script and the new smoke claim

## 3. Verify

- [x] 3.1 CI "Staging smoke" with the smoke alone: red on the two new checks only, every other check and the restore drill green
- [x] 3.2 `bash -n` on `postinst` and `smoke.sh`; `systemd-analyze verify` reads the changed unit without a parse warning
