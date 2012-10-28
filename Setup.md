## Init

Choose a directory you like, and execute the following command:

```
hexo init <folder>
```

Then Hexo will create the structure like this:

```
|-- .gitignore
|-- _config.yml
|-- package.json
|-- source
|   |-- _posts
        |-- _hello-world.md
|   |-- _drafts
|-- themes
    |-- light
```

### _config.yml

Global [configuration](Configure) data.

### package.json

Application data. **Don't delete this.**

### source

Files in this folder will be rendered and saved in `public` folder. File or folder whose name started with `.` or `_` will be ignored except `_posts` folder.

### themes

[Themes](Themes) folder.

## Next step

- [Configure](Configure)