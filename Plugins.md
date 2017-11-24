## Deprecated

Submit your plugins [here](http://hexo.io/plugins/).

## Usage

### Install

Execute the following command.

``` bash
$ npm install <plugin-name> --save
```

### Update

Execute the following command.

``` bash
$ npm update
```

### Uninstall

Execute the following command. Don't forget to disable the plugin before uninstalling.

``` bash
$ npm uninstall <plugin-name>
```

## Server
- [hexo-admin](http://jaredly.github.io/hexo-admin/) - a GUI for editing posts, runs at localhost:4000/admin

## Generator

Generator is used to generate static files.

- [hexo-generator-feed] - RSS Feed
- [hexo-generator-sitemap] - Sitemap
- [hexo-generator-baidu-sitemap] - Sitemap for baidu, the [hexo-generator-sitemap] is not match for baidu.
- [hexo-generator-minify] - generate site with minified CSS and JS
- [hexo-generator-alias] - Generate alias pages for redirecting to posts, pages or URL.
- [hexo-yuidoc] - Generate YUIDoc
- [hexo-console-optimize] - To optimize CSS/JS/HTML/Image
- [hexo-generator-atom-markdown-writer-meta] - Generate Json files used by Atom [Markdown-Writer](https://github.com/zhuochun/md-writer)
- [hexo-generator-autoprefixer] - Autoprefix CSS files after hexo generate
- [hexo-generator-api](https://github.com/tjwudi/hexo-generator-api) - Generate JSON API for your awesome hexo blog, which can be used in Mobile Apps etc.
- [hexo-asset-pipeline](https://github.com/hexojs/hexo-asset-pipeline) - A hexo plugin to minify/optimize HTML, CSS, JS and images.
- [hexo-filter-cleanup](https://github.com/mamboer/hexo-filter-cleanup) All in one Minifier & Optimization plugin for Hexo (HTML, JS, CSS, Favicon, Images and asset concatenation)

## Renderer

Renderer is used to process specific files.

- [hexo-renderer-ejs] - EJS
- [hexo-renderer-coffeescript] - CoffeeScript
- ~~hexo-renderer-discount - Discount~~ Deprecated since Node.js 0.10+
- [hexo-renderer-stylus] - Stylus
- [hexo-renderer-yasr] - Stylus (with Nib, Axis, Jeet, Rupture & Autoprefixer)
- [hexo-renderer-haml] - Haml
- [hexo-renderer-jade] - Jade
- [hexo-renderer-less] - Less
- [hexo-renderer-sass] - SCSS (using Node-Sass)
- [hexo-renderer-ruby-sass] - Sass (Ruby Sass with Compass support)
- [hexo-renderer-marked] - Markdown
- [hexo-renderer-markdownjs] - Markdown
- [hexo-renderer-markdown-it] - Markdown (with CommonMark support)
- [hexo-renderer-pandoc] - Markdown / Textile / reST / ...
- [hexo-renderer-myth](https://github.com/deepak1556/hexo-renderer-myth) - Myth support
- [hexo-renderer-dot] - doT
- [hexo-renderer-handlebars](https://github.com/jaredly/hexo-renderer-handlebars) - Handlebars
- [hexo-renderer-mathjax](https://github.com/phoenixcw/hexo-renderer-mathjax) - MathJax
- [hexo-renderer-rider](https://github.com/firede/hexo-renderer-rider) - Stylus with Rider, Autoprefixer

## Migrator

Migrator helps you migrate from other system easily.

- [hexo-migrator-rss] - RSS
- [hexo-migrator-wordpress] - WordPress
- [hexo-migrator-joomla](https://github.com/welksonramos/hexo-migrator-joomla) - Joomla
- [hexo-migrator-image](https://github.com/akfish/hexo-migrator-image) - Migrates any remote or local images referenced in Markdown files
- [hexo-migrator-cnblogs](https://github.com/htynkn/hexo-migrator-cnblogs/) - Migrate from your CnBlogs to Hexo
- [hexo-migrator-dropbox](http://kywk.github.io/hexo-migrator-dropbox/) - Download the posts form Dropbox to Hexo
- [hexo-migrator-issue] - Pull the issues from a Github repository into Hexo as posts.

## Tag

Tag helps you insert specified content in your post quickly.
- [hexo-soundcloud](https://github.com/andrewboni/hexo-soundcloud) - Allows you to embed SoundCloud tracks easily
- [hexo-qiniu-sync](https://github.com/gyk001/hexo-qiniu-sync) - This is a hexo tag plugin which help you to embed static file stored on qiniu.
- [hexo-math](https://github.com/akfish/hexo-math) - Render math equations with [MathJax](http://www.mathjax.org/)
- ~~[hexo-tag-uml](https://github.com/akfish/hexo-tag-uml) - Render UML sequence diagram in your blog powered by [Jumly](http://jumly.tmtk.net/)~~ Deprecated, replaced by [Hexo Diagram](https://github.com/akfish/hexo-diagram)
- [hexo-tag-bootstrap] - A collections of [Bootstrap](http://getbootstrap.com) tag plugins.
- [hexo-tag-googlemaps](https://www.npmjs.org/package/hexo-tag-googlemaps) - Used to add google maps to a page.
- [hexo-tag-emojis](https://github.com/sergiolepore/hexo-tag-emojis) - Allows you to insert [emojis](http://www.emoji-cheat-sheet.com/) on your blog posts.
- [hexo-tag-vimhighlight](https://github.com/ppwwyyxx/hexo-tag-vimhighlight) - Use vim to highlight code in your markdown source.
- [hexo-tag-codepen] - Embed code from [CodePen](http://codepen.io/)
- [hexo-tag-eval] - Execute helper in your post.

### Multimedia

- [hexo-tag-owl] - A tag about Hexo with media plug-in.
- [hexo-tag-asset-res] - Tag to reference img or file in [post asset](http://hexo.io/docs/writing.html#Asset_Folder) with relative path.
- [hexo-tag-githubimage] - Inserts an image tag using a github content distribution
- [hexo-local-images](https://github.com/wsk3201/hexo-local-image) - Allows you to embed images stored on github
- [hexo-tag-flickr] - Embed Flickr photo on your blog posts.
- [hexo-tag-gdriveimage](https://github.com/sergiolepore/hexo-tag-gdriveimage) - Allows you to embed an image stored on your Google Drive account.
- [hexo-tag-video](https://github.com/geekplux/hexo-tag-video) - The tag plugin of Hexo to insert a video

## Helper

Helper is used in theme to help you insert specified content quickly.

- [hexo-summarizer] - Automatic summarization
- [hexo-helper-simple-tagcloud] - Pick tags in a more reasonable way, escape characters causes problem.

## Deployer

Deployer plugin helps you deploy your site on web without complicated commands.

- [hexo-deployer-jsftp](https://github.com/frikeldon/hexo-deployer-jsftp) - Deploy your blog to remote FTP server.
- [hexo-deployer-appengine](https://github.com/doug/hexo-deployer-appengine) - Deploy your blog to remote Google AppEngine server, optionally setting a password on the site.

## Console

Console is the interface between Hexo and you.

- [hexo-git-backup] - you can backup your blog by git,any git server is ok, including github or gitcafe. now it is support themes backup! You can backup all your blog with your theme or not,Later will be better.
- [hexo-gzip] - gzip hexo static files, in order to avoid Apache2/Nginx gzipping at the fly (better performance)
- [hexo-broken-link-checker](https://github.com/sergiolepore/hexo-broken-link-checker) - Detects links that don't work, missing images and redirects.
- [hexo-relative-path] - Replaces links to local file with relative path, easier publish to any web hosts.
- [hexo-livereload] - Refresh the browser when files changed
- [hexo-heroku-auto-publisher] - Pull github issues to Hexo as posts automatically on Heroku. This plugin can transform Hexo project to a Heroku app.
- [hexo-processor-copyassets] - You can customize what files are not rendered but can direct copy while executing hexo generate.
- [hexo-console-rename] - Update post file name according to `front-matter`. Also can be used to migrate file names when `new_post_name` pattern changed.
- [hexo-console-clean-asset-folder] - Clean empty asset folders.

## Development

Check [plugin development](http://hexo.io/docs/plugins.html) for more info.

You can edit this page to add your plugin to the list.

[hexo-generator-feed]: https://github.com/hexojs/hexo-generator-feed
[hexo-generator-sitemap]: https://github.com/hexojs/hexo-generator-sitemap
[hexo-generator-baidu-sitemap]: https://github.com/coneycode/hexo-generator-baidu-sitemap
[hexo-renderer-coffeescript]: https://github.com/hexojs/hexo-renderer-coffeescript
[hexo-renderer-haml]: https://github.com/hexojs/hexo-renderer-haml
[hexo-renderer-jade]: https://github.com/hexojs/hexo-renderer-jade
[hexo-renderer-less]: https://github.com/hexojs/hexo-renderer-less
[hexo-migrator-rss]: https://github.com/hexojs/hexo-migrator-rss
[hexo-migrator-wordpress]: https://github.com/hexojs/hexo-migrator-wordpress
[hexo-summarizer]: https://github.com/vfasky/hexo-summarizer
[hexo-gzip]: https://github.com/itwars/hexo-gzip
[hexo-renderer-markdownjs]: https://github.com/battlemidget/hexo-renderer-markdownjs
[hexo-renderer-pandoc]: https://github.com/wzpan/hexo-renderer-pandoc
[hexo-relative-path]: https://github.com/kywk/hexo-relative-path
[hexo-tag-eval]: https://github.com/kywk/hexo-tag-eval
[hexo-tag-bootstrap]: https://github.com/wzpan/hexo-tag-bootstrap
[hexo-generator-minify]: https://github.com/flerro/hexo-generator-minify
[hexo-livereload]: https://github.com/hexojs/hexo-livereload
[hexo-renderer-sass]: https://github.com/knksmith57/hexo-renderer-sass
[hexo-renderer-ruby-sass]: https://github.com/abstracthat/hexo-renderer-ruby-sass
[hexo-yuidoc]: https://github.com/hexojs/hexo-yuidoc
[hexo-renderer-dot]: https://github.com/hexojs/hexo-renderer-dot
[hexo-generator-alias]: https://github.com/hexojs/hexo-generator-alias
[hexo-renderer-ejs]: https://github.com/hexojs/hexo-renderer-ejs
[hexo-renderer-stylus]: https://github.com/hexojs/hexo-renderer-stylus
[hexo-renderer-marked]: https://github.com/hexojs/hexo-renderer-marked
[hexo-tag-flickr]: https://github.com/visioncan/hexo-tag-flickr
[hexo-console-optimize]: https://github.com/FlashSoft/hexo-console-optimize
[hexo-tag-owl]: https://github.com/m80126colin/hexo-tag-owl
[hexo-migrator-issue]: https://github.com/songchenwen/hexo-migrator-issue
[hexo-heroku-auto-publisher]: https://github.com/songchenwen/hexo-heroku-auto-publisher
[hexo-generator-atom-markdown-writer-meta]: https://github.com/timnew/hexo-generator-atom-markdown-writer-meta
[hexo-tag-asset-res]: https://github.com/timnew/hexo-tag-asset-res
[hexo-tag-codepen]: https://github.com/timnew/hexo-tag-codepen
[hexo-processor-copyassets]: https://github.com/f111fei/hexo-processor-copyassets
[hexo-console-rename]: https://github.com/timnew/hexo-console-rename
[hexo-console-clean-asset-folder]: https://github.com/timnew/hexo-console-clean-asset-folder
[hexo-helper-simple-tagcloud]: https://github.com/timnew/hexo-helper-simple-tagcloud
[hexo-tag-githubimage]: https://github.com/wizicer/hexo-tag-githubimage
[hexo-generator-autoprefixer]: https://github.com/LingyuCoder/hexo-generator-autoprefixer
[hexo-git-backup]: https://github.com/coneycode/hexo-git-backup
[hexo-renderer-markdown-it]: https://github.com/celsomiranda/hexo-renderer-markdown-it
[hexo-renderer-yasr]: https://github.com/celsomiranda/hexo-renderer-yasr