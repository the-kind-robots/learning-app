## Why

A failed first install of the dictionary left an empty database under the dictionary's name, and from then on the worker never downloaded the real one: word completion stayed broken on that device across reloads (#835). The worker took an installed pool for an installed dictionary, and opened the missing file with the create flag.

## Changes

- A turn whose manifest request, download or import failed leaves the dictionary uninstalled, so the next turn installs it again.
- The worker opens the dictionary without the create flag: a file missing from the pool fails the open instead of becoming an empty database.
- A file under the current hash that holds no database is removed and downloaded again, so a device that already has one recovers by itself.

## Capabilities

### New Capabilities

### Modified Capabilities
- `dictionary-storage`: «Dictionary worker opens SQLite via OPFS» — a failed install is repeated on the next turn, the file is opened without the create flag, an empty file counts as missing — [delta](specs/dictionary-storage/spec.md).

## Decisions

- The worker remembers the dictionary's file name only once the file is in the pool; the pool itself stays installed and paused between turns — over uninstalling the pool after a failure, which would cost every later turn a fresh install.
- The repeat waits for the next turn, as every other failure does — over retrying inside the failed turn, which would hold the lock the next tab may need.
- An empty file is told by its page count, read through a read-only connection while the pool is checked — over hashing the file, which reads the whole dictionary on every start.
