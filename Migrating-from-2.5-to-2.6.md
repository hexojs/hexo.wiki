## Update to 2.6

``` bash
$ npm update hexo -g
```

## Install Renderer Plugins

EJS, Stylus, Marked renderer plugins are removed from the core module since 2.6. You have to install them manually.

``` bash
$ npm install hexo-renderer-ejs --save
$ npm install hexo-renderer-stylus --save
$ npm install hexo-renderer-marked --save
```

Or you can re-initialize your blog.

``` bash
$ hexo init <folder>
$ cd <folder>
$ npm install
```