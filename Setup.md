## Init

Choose a directory you like, and execute the following command:

```
hexo init <folder>
```

Then Hexo will create the structure like this:

```
.
|-- _config.yml
|-- plugins
|-- source
|   |-- _posts
|   `-- _stash
`-- themes
    `-- light
```

### _config.yml

Global [configuration](wiki/Configure) data.

### plugins

[Plugins](wiki/Plugins) folder.

### source

The files in this folder will be rendered and saved in `public` folder. File or folder whose name started with `.` or `_` will be ignored except `_posts` folder.

### themes

[Themes](wiki/Themes) folder.

## Next step

- [Configure](wiki/Configure)