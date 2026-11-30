# backup-pipeline Specification

## Purpose
Define how the production data stores are backed up together, how a restore is proven rather than assumed, and where the backup key is kept.

## Requirements

### Requirement: Both stores are backed up as one coherent archive
Every backup run SHALL capture the SQLite database and the CouchDB data tree in a single archive, taken back to back, so a restore recovers matching account rows and userdbs. Backup SHALL read CouchDB with access scoped to the backup service.

#### Scenario: A backup run
- **WHEN** the backup timer fires
- **THEN** one archive contains the SQLite snapshot and /var/lib/couchdb

#### Scenario: A restore
- **WHEN** an operator restores from an archive
- **THEN** both stores come from the same moment and an existing token authenticates against its userdb

### Requirement: A restore is proven by drill, not assumed
The staging run SHALL restore a real backup archive into the running container following the runbook's restore procedure — services stopped, files back, ownership corrected, services restarted — after destroying both stores, and SHALL verify coherence of the result: the seeded token authenticates via `/auth/check`, the seeded userdb document is served through the authenticated proxy, and the boot orphan-userdb report is clean. Each assertion SHALL report PASS or FAIL on its own line and the run SHALL exit nonzero on any FAIL. The runbook's restore section and the drill SHALL agree; a divergence is a defect in one of them.

#### Scenario: A staging run
- **WHEN** `infra/staging/run.sh` completes its smoke phase
- **THEN** the restore drill seeds data, backs it up, destroys the SQLite database and the userdb, restores from the archive, and every coherence assertion reports PASS

#### Scenario: The runbook drifts
- **WHEN** the restore procedure in `docs/ops/runbook.md` no longer matches what a restore actually requires
- **THEN** the drill fails instead of the next real restore

### Requirement: Borg key custody is documented
Operator documentation SHALL state where the borg passphrase lives (the systemd encrypted credential `/etc/credstore.encrypted/borg-passphrase`, decrypted by the backup unit), that losing the passphrase loses every archive with no recovery, how it is rotated, and a read-only command that verifies the key still opens the repository.

#### Scenario: An operator checks the key
- **WHEN** the operator runs the documented `borg list` dry check
- **THEN** success proves the stored passphrase still opens the repository without touching any archive

### Requirement: A backup runs the script the installed package ships
The backup unit SHALL execute `backup.sh` where the package installs it, so the script that runs is always the one the installed package ships: an install over an earlier package SHALL put a changed script into effect for the next backup run, with no manual step. The package SHALL keep no copy of the script elsewhere, and an install SHALL remove the copy an earlier package placed in the backup user's home.

#### Scenario: An install ships a changed backup.sh
- **WHEN** the package is installed over an earlier one whose `backup.sh` differs, and the backup unit runs afterwards
- **THEN** that run executes the newly shipped script

#### Scenario: A machine set up by an earlier package
- **WHEN** the package is installed where an earlier package copied `backup.sh` into the backup user's home
- **THEN** no copy is left there after the install, and the next backup run executes the shipped script
