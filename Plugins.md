## Commands

- Install

  ```
  npm install <plugin-name>
  ```

- Update

  ```
  npm update
  ```

- Uninstall

  ```
  npm uninstall <plugin-name>
  ```

- List

  ```
  npm list
  ```

## List

### Generators

Generators generate static files.

- [hexo-generator-feed](https://github.com/tommy351/hexo-plugins/tree/master/generator/feed) - RSS Feed
- [hexo-generator-sitemap](https://github.com/tommy351/hexo-plugins/tree/master/generator/sitemap) - Sitemap

### Renderers

Renderers make Hexo support more template engines.

- [hexo-renderer-coffeescript](https://github.com/tommy351/hexo-plugins/tree/master/renderer/coffeescript) - CoffeeScript
- [hexo-renderer-haml](https://github.com/tommy351/hexo-plugins/tree/master/renderer/haml) - Haml
- [hexo-renderer-jade](https://github.com/tommy351/hexo-plugins/tree/master/renderer/jade) - Jade
- [hexo-renderer-less](https://github.com/tommy351/hexo-plugins/tree/master/renderer/less) - Less

## Writing a plugin

There're 3 types of plugins:

- **Generator**: Generate static file
- **Helper**: Tags used in article
- **Renderer**: Support of other template engine

### Generator

``` js
hexo.extend.generator.register(function(locals, render, callback){
  // code
});
```

### Helper

``` js
hexo.extend.helper.register(tag, function(args, content){
  // code
}, end);
```

### Renderer

``` js
hexo.extend.renderer.register(ext, output, function(file, content, [locals], [callback]){
  // code
}, sync);
```