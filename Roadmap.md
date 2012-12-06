## Watch

Auto detect source file changes so you don't have execute `hexo generate` every time. It's hard to detect what thing needs to regenerate. I am still finding a way to solve it.

```
hexo watch
```

## Preview

Preview the site without generating static files. It's hard to implement too.

```
hexo preview
```

## i18n

I have done a draft [i18n module](https://github.com/tommy351/hexo/commit/8a328ea6a44b9a7ee0cf8424e4b39fa6f306fa8e). The following is the API I thought. It'll be used in themes and plugins.

```
// Register namespace
var i18n = hexo.i18n.register('namespace', ...);

// Get content
i18n['something'];
```

## More deployment options

Hexo can deploy to GitHub and Heroku now. It still needs more deployment options...

- FTP
- Amazon S3
- Nodejitsu
- etc.

## More migration options

Hexo can migrate from Jekyll/Octopress and RSS now. It still needs more migration options...

- WordPress
- Blogger
- Tumblr
- Drupal
- Joomla
- etc.

## Web UI

This sounds really awesome. But I think it takes time to make it come true.