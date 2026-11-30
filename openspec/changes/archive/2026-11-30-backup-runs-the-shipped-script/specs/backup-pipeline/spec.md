## ADDED Requirements

### Requirement: A backup runs the script the installed package ships
The backup unit SHALL execute `backup.sh` where the package installs it, so the script that runs is always the one the installed package ships: an install over an earlier package SHALL put a changed script into effect for the next backup run, with no manual step. The package SHALL keep no copy of the script elsewhere, and an install SHALL remove the copy an earlier package placed in the backup user's home.

#### Scenario: An install ships a changed backup.sh
- **WHEN** the package is installed over an earlier one whose `backup.sh` differs, and the backup unit runs afterwards
- **THEN** that run executes the newly shipped script

#### Scenario: A machine set up by an earlier package
- **WHEN** the package is installed where an earlier package copied `backup.sh` into the backup user's home
- **THEN** no copy is left there after the install, and the next backup run executes the shipped script
