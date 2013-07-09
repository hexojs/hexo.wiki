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