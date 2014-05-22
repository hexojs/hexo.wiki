# Update hexo to 2.6
`npm update hexo -g`

# Backup your blog
The hexo 2.6 has changed the structure of renderer, so you cannot run `hexo generate` directly if your blog is initialized by previous version of hexo. The blog needs to be re-initialized by hexo 2.6.

`mv _config.yml _config_backup.yml`

`mv source source_backup`

`cp -R themes themes_backup`

# Initialization
`
hexo init
`

# Restore your blog
`
mv _config_backup.yml _config.yml`

`mv source_backup source`

`mv -f themes_backup themes`

# Check and deploy 

Now you can generate the blog and deploy it as previous.

`hexo generate`