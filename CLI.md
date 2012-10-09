- Display current version of Hexo

	```
	hexo -v
	hexo version
	```
	
- Setup your site (If `<folder>` is not defined, Hexo will setup in current directory)

	```
	hexo init <folder>
	```
	
- Run server (`Ctrl+C` to stop)

	```
	hexo server
	```
	
- Generate static files

	```
	hexo generate
	```
	
- Deploy

	```
	hexo deploy
	```
	
- Setup deployment (`<branch>` is optional, default is `master`. If `<repository>` is [GitHub Pages](http://pages.github.com/), `<branch>` will be `gh-pages`. You can changed `<branch>` in `_config.yml` after setup is complete.)

	```
	hexo setup_deploy <repository> <branch>
	```
	
- Create a new post

	```
	hexo new_post <title>
	```
	
- Create a new page

	```
	hexo new_page <title>
	```