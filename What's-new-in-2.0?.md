## 2.0.0-beta1

### Key Changes

- Multi-thread generate
- Added support for more GFM features (#222)
- Added link tag (#216)
- Added OpenShift DIY cartridge deployment. (#226)
- Added Warehouse support for Swig (#232)

### New API

- Logger
- Model
- file2
- Post create
- Swig extension (#233)

### Minor Changes

- `db.json` only stores original file contents.
- New util: escape
- New methods for YAML Front Matter: `parse`, `stringify`
- Added `original_content` property to post/page model.
- Theme config inherits root config (#235)
- Only load plugins whose name is `hexo-` prefixed. (#234)

### Fixed

- Suffix `archive_dir` only if non-empty (#237)

## 2.0.0-beta2

### New API

- file2.watch

### Minor changes

- Modified match rule of `is_current` helper.
- Added lodash (`_`) to theme variable.
- Display theme source file render error in console directly.

### Fixed

- Deleted all categories/tags before updating posts.
- Fixed `Error: Callback was already called.`
- Code block indent

## 2.0.0-rc1

### New

- Open external links in new tab (#251)

### Minor changes

- Added `path` to page variables
- Prints Swig render error with file name
- CSS/JS helper: Prefix root URL to the path if it's not prefixed with `/` or any protocol. Accept multi arguments.
- Modified paginator helper
- Display uncaught exceptions with `log.error`
- Comments in JSDoc format

### Fixed

- Block quote tag plugin
- Modified "More" link to pass W3C validator (#250)
- Version console typo (#248)
- rsync deployer plugin: fixed `delete` option bug (#245)
- Replace post/page data instead of update after source file updated