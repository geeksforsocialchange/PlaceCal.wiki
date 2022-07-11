A list of the JS that is used in the PC frontend (for testing).

### platform Libraries
- jQuery
- Hotwire/Turbolinks
- vueJS

### components that are our code
- Datatables (renders tables on admin pages)
- Select2 - input box for choosing partners, tags, etc on admin pages
- Opening times selector
- cocoon - nested forms
- pagination (?)
- maps on public site.

### Libraries installed but not used

#### ansi-regex
- introduced by commit 4d63c20
- exists in `package.json` & `yarn.lock`
- rg "import.*ansi-regex" - no results
- rg "require.*ansi-regex" - no results
- `git grep "import.*ansi-regex" $(git rev-list --all)` - no results
- `git grep "require.*ansi-regex" $(git rev-list --all)` - no results 

### Page / Functionality