## MODIFIED Requirements

### Requirement: Dictionary worker opens SQLite via OPFS
The browser SHALL include a Dedicated Worker that downloads the content-addressed SQLite
file, imports it into `opfs-sahpool`, and opens it with official SQLite WASM for query
execution. At most one browsing context SHALL have it open at a time, and that context
SHALL be the one in the foreground — on screen and holding the keyboard: a context takes
the `sqlite-opfs-sahpool` Web Lock when it comes to the foreground and releases it when it
leaves.

The download and the import SHALL happen once for the origin rather than once per context
or once per turn, because the OPFS pool outlives every turn. A turn that did not get the
file into the pool — its manifest request, download or import failed — SHALL leave the next
turn of that context to request the manifest, download and import again.

The worker SHALL open the file without the create flag, so that a file missing from the
pool fails the open rather than becoming an empty database. A file under the current hash
that holds no database SHALL count as missing.

#### Scenario: Worker initialises on first boot
- **WHEN** a foreground context takes its turn and no OPFS pool file exists for the current hash
- **THEN** it downloads `dict.{hash12}.sqlite` from the server
- **AND** imports it into `opfs-sahpool`
- **AND** opens the database with `sqlite3.oo1.DB`
- **AND** posts a `{type: "ready"}` message to its page

#### Scenario: Worker uses cached file on subsequent boots
- **WHEN** a foreground context takes its turn and the current hash file already exists in the OPFS pool and holds a database
- **THEN** it opens the existing file without re-downloading
- **AND** posts a `{type: "ready"}` message to its page

#### Scenario: A second context takes over without re-importing
- **WHEN** the context holding the database leaves the foreground and another context takes its turn
- **THEN** no download or import happens
- **AND** the second context opens the same OPFS file

#### Scenario: Worker removes stale dictionary files
- **WHEN** a context has opened the current hash file
- **THEN** it removes older `dict.*.sqlite` files from the OPFS pool
- **AND** reduces pool capacity so the pool does not grow unbounded

#### Scenario: The turn after a failed install installs again
- **WHEN** a context's manifest request, download or import failed in one turn
- **AND** the context takes its next turn
- **THEN** it requests the manifest, downloads `dict.{hash12}.sqlite` and imports it
- **AND** opens the database and answers its own queries

#### Scenario: An empty file under the current hash is replaced
- **WHEN** a foreground context takes its turn and the OPFS pool file for the current hash holds no database
- **THEN** it removes that file, downloads `dict.{hash12}.sqlite` and imports it
- **AND** opens the database and answers its own queries
