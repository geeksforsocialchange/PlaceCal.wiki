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
- `rg "import.\*ansi-regex"` - no results
- `rg "require.\*ansi-regex"` - no results
- `git grep "import.*ansi-regex" $(git rev-list --all)` - no results
- `git grep "require.*ansi-regex" $(git rev-list --all)` - no results

#### async

- introduced by commit eb09b2f0
- a very common word so less confident about this
- exists in `package.json` & `yarn.lock`
- `rg "import.\*async"` - no results
- `rg "require.\*async"` - no results
- `git grep "import.*async" $(git rev-list --all)` - no results
- `git grep "require.*async" $(git rev-list --all)` - no results

#### `"cocoon": "^0.1.1"`

- introduced by commit 990abe27
- was this added by mistake? Perhaps someone meant to add `@nathanvda/cocoon`.
- [library repo](https://github.com/brentlintner/cocoon), 12 commits last updated 9 years ago.
- exists in `package.json` & `yarn.lock`
- `rg "import.\*^(@nathanvda/)cocoon"` - no results
- `rg "require.\*^(@nathanvda/)cocoon"` - no results
- `git grep "import.*^(@nathanvda/)cocoon" $(git rev-list --all)` - no results
- `git grep "require.*^(@nathanvda/)cocoon" $(git rev-list --all)` - no results

#### esbuild-rails

- introduced by commit 810e5b10
- would be called as a plugin in `esbuild.config.js`
- exists in `package.json` & `yarn.lock`
- `rg "import.\*esbuild-rails"` - no results
- `rg "require.\*esbuild-rails"` - no results
- `git grep "import.\*esbuild-rails" $(git rev-list --all)` - no results
- `git grep "require.*^(@nathanvda/)cocoon" $(git rev-list --all)` - no results

### Page / Functionality
