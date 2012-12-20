## 0.3.0 (2011-12-20)

- New router system
- Added **preview** for seeing your site without generating static files (can't watch file changes for now)

  ```
  hexo preview
  ```

- Added **routes** for displaying all routes of the site

  ```
  hexo routes
  ```

- Replace EOL with `\n` when reading files to prevent parsing error on Windows ([Issue #14])
- Use [graceful-fs](https://github.com/isaacs/node-graceful-fs) to prevent EMFILE error ([Issue #15])

[hexo-generator-feed] & [hexo-generator-sitemap] also updated for the new router system.

## 0.2.1 (2011-12-16)

- Use [yamljs](https://github.com/jeremyfa/yaml.js) to parse YAML ([Issue #13])
- Only load plugins in initialized folders

## 0.2.0 (2011-12-16)

- Added [img](http://octopress.org/docs/plugins/image-tag/) tag ported from [Octopress](http://octopress.org/) ([Issue #8])
- Added rsync deployer (not tested yet, report your issue [here][Issue #9]) ([Issue #9])
- Added i18n support
- ~~Use [js-yaml](https://github.com/nodeca/js-yaml) to parse YAML~~
- Optimize generating speed
- Fixed bugs

[Light] & [Phase] also updated for i18n.

## 0.1.11 (2011-12-07)

- Fixed deployment didn't commit deleted files
- Fixed files in source folder didn't copied to public folder

## 0.1.9 (2011-12-07)

- Added `-t`, `--theme` for ignoring theme installation when generating.

  ```
  hexo generate -t
  hexo generate --theme
  ```
- Optimize generating speed
- Fixed "permalink" parameter of articles

**New theme**: [Phase]

## 0.1.8 (2011-12-04)

- Use [Stream](http://nodejs.org/api/stream.html) to copy files - faster generating speed!
- Not to load plugins twice
- Added **Safe Mode** to ignore plugins. Added `--safe` in command like this.

  ```
  hexo generate --safe
  ```

- I found that NPM won't update your plugins unless you add them into `package.json`. So please install the plugin with `--save` and NPM will add it to `package.json` automatically.

  ```
  npm install <plugin-name> --save
  ```


## 0.1.7 (2011-12-02)

- Expose `render` function
- Added `env` variable to global variable
- API updated: ([Issue #7])
  - `page.source` - Path of source file of post
  - `page.path` - Relative path of post
  - `page.permalink` - Permalink of post
- Fixed layout of command list
- Load config & plugins before console start
- Transform command into lower case - you can enter `Config`, `CONFIG` or `config` in console

**Please execute the following code to update plugins and themes after update:**

```
npm update
cd themes/light
git pull
```

## 0.1.6 (2011-11-18)

- Update Hexo and Light theme to fix link/photo layout ([Issue #6])
- Layout fallback

## 0.1.5 (2011-11-15)

- Added [Migrator plugin](http://zespia.tw/hexo/docs/migrate.html)
- Ignore global configuration when users set `permalink`, `updated` in articles ([Issue #5])
- Load plugins when initializing

## 0.1.4 (2012-11-12)

- Added [Backtick Code Block](http://octopress.org/docs/plugins/backtick-codeblock/) based on [Octopress](https://raw.github.com/imathis/octopress/master/plugins/backtick_code_block.rb)
- Only add line number when using code block plugin or backtick code block
- Added **"plain"** to escape highlight.
- Smarter permalink configuration
	- Add `/` to the end of permalink automatically
	- `.htm` or `.html` are now available for permalink
	- Use default configuration when undefined
- Fixed Gist file ([Issue #3], thanks to [dca](https://github.com/dca))

## 0.1.3 (2012-11-05)

- Fixed error occurred when initializing ([Issue #1])

[Issue #1]: https://github.com/tommy351/hexo/issues/1
[Issue #3]: https://github.com/tommy351/hexo/issues/3
[Issue #5]: https://github.com/tommy351/hexo/issues/5
[Issue #6]: https://github.com/tommy351/hexo/issues/6
[Issue #7]: https://github.com/tommy351/hexo/issues/7
[Issue #8]: https://github.com/tommy351/hexo/issues/8
[Issue #9]: https://github.com/tommy351/hexo/issues/9
[Issue #13]: https://github.com/tommy351/hexo/issues/13
[Issue #14]: https://github.com/tommy351/hexo/issues/14
[Issue #15]: https://github.com/tommy351/hexo/issues/15
[Light]: https://github.com/tommy351/hexo-theme-light
[Phase]: https://github.com/tommy351/hexo-theme-phase
[hexo-generator-feed]: https://github.com/tommy351/hexo-plugins/tree/master/generator/feed
[hexo-generator-sitemap]: https://github.com/tommy351/hexo-plugins/tree/master/generator/sitemap