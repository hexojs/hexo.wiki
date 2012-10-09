## GitHub

### Setup

Execute the following command:

```
hexo setup_deploy <repository>
```

Then Hexo will create a folder named `.deploy` , initialize
git and setup remote repository.

### Deploy

After the site is generated, execute the following command to deploy your site.

```
hexo deploy
```

### Custom Domain

Create a file named `CNAME` in `source` folder with the following content:

```
your-domain.com
```

Reference [GitHub Pages](https://help.github.com/articles/setting-up-a-custom-domain-with-pages) for more info.