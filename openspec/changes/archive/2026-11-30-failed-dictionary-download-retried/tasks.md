## 1. Tests

- [x] 1.1 `dictionary-focus.spec.js`: the dictionary download is cut once, the learner leaves the tab and comes back → «Fenster» gives its two suggestions (fails on `master`: the second turn opens an empty database)
- [x] 1.2 `dictionary-focus.spec.js`: the manifest answers 502 once, the learner leaves the tab and comes back → «Fenster» gives its two suggestions (fails on `master`: the second turn opens no file name)
- [x] 1.3 `dictionary-focus.spec.js`: the pool already holds an empty file under the dictionary's name, made the way `master` made it → «Fenster» gives its two suggestions (fails on `master`: the empty file is taken for the dictionary)
- [x] 1.4 `npm run test:catalog`

## 2. Worker

- [x] 2.1 `sqlite3-dictionary.js`: the file name is set only once the file is in the pool; a turn without it installs again over the pool it keeps
- [x] 2.2 `sqlite3-dictionary.js`: an empty file under the current name is unlinked before the download decision
- [x] 2.3 `sqlite3-dictionary.js`: the dictionary opens without the create flag

## 3. Verify

- [x] 3.1 CI on the tests alone, with `master`'s worker: the three new tests fail with no suggestions — one reset download and no second one; `Invalid DB ctor args {filename: null}`; no download at all — and the rest of the suite passes
- [x] 3.2 `node --check` on the worker and the spec, `npm run test:catalog`, `openspec validate`
