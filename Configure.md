Global configuration will be stored in `_config.yml` in root directory.

## Configuration

### Basic

- `title` - Title of your site
- `subtitle` - Subtitle of your site
- `description` - Description of your site
- `url` - URL of your site
- `author` - Your name
- `email` - Your email

### Permalink

- `root` - Root directory of your site. For example, if URL is `http://yoursite.com/child`, then `url` is `http://yoursite.com/child` and `root` is `/child/`.
- `permalink` - Permalink format of articles ([Configure](Permalink))
- `tag_dir` - Tag directory
- `archive_dir` - Archive directory
- `category` - Default category name

### Server

- `port` - Server port

### Date / Time format

Hexo uses [Moment.js](http://momentjs.com/) to parse and display date. Reference [documentation] to configure.

- `date_format` - Date format
- `time_format` - Time format

### Pagination

- `per_page` - Article displayed per page
- `pagination_dir` - Pagination directory

### Disqus

- `disqus_shortname` - Disqus shortname

### Extensions

- `plugins` - Current enabled plugins
- `theme` - Current theme

## Default

``` yaml
# Basic
title: Hexo
subtitle: Fastest blogging framework
description:
url: http://yoursite.com
author: John Doe
email:

# Permalink
root: /
permalink: :year/:month/:day/:title
tag_dir: tags
archive_dir: archives
category: posts

# Server
port: 4000

# Date / Time format
# Hexo uses Moment.js to parse and display date
# Reference: http://momentjs.com/docs/#/displaying/format/
date_format: MMM D, YYYY
time_format: H:mm:ss

# Pagination
per_page: 10
pagination_dir: page

# Disqus
disqus_shortname:

# Extensions
plugins: []
theme: light
```

## Next step

- [Basics](Basics) - Learn how to create new post and page with Hexo