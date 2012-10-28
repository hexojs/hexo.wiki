## GitHub

### Configure

Edit `_config.yml` to configure.

```
deploy:
  type: github
  repository:
  branch:
```

Fill `repository` with the GitHub repository link. If the repository link is like `username.github.com`, then `branch` is `master`, otherwise is `gh-pages`.

### Setup

Execute the following command.

```
hexo setup_deploy
```

Then Hexo will create a folder named `.deploy` , initialize
git and setup remote repository.

### Deploy

After the site is generated, execute the following command to deploy.

```
hexo deploy
```

### Custom Domain

Create a file named `CNAME` in `source` folder with the following content:

```
your-domain.com
```

Reference [GitHub Pages](https://help.github.com/articles/setting-up-a-custom-domain-with-pages) for more info.

## Heroku

### Configure

Edit `_config.yml` to configure.

```
deploy:
  type: heroku
  repository:
```

Fill `repository` with the Heroku repository link.

### Setup

Execute the following command.

```
hexo setup_deploy
```

Then Hexo will create two files: `Procfile` and `app.js`, and initialize git and setup remote repository.

### Deploy

After the site is generated, execute the following command to deploy.

```
hexo deploy
```

Reference [Heroku documentaion](https://devcenter.heroku.com/) for more info.