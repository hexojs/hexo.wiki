Global configuration will be stored in `_config.yml` in root directory.

## Configuration

### Basic

- `title` - Title of your site
- `subtitle` - Subtitle of your site
- `description` - Description of your site
- `url` - URL of your site
- `author` - Your name
- `email` - Your email
- `language` - Language tag (Use [IETF format](http://www.w3.org/International/articles/language-tags/))

### Permalink

- `root` - Root directory of your site. For example, if URL is `http://yoursite.com/child`, then `url` is `http://yoursite.com/child` and `root` is `/child/`.
- `permalink` - Permalink format of articles ([Configure](Permalink))
- `tag_dir` - Tag directory
- `archive_dir` - Archive directory
- `category_dir` - Default name of category

### Server

- `port` - Server port
- `logger` - To enable logger for server
- `logger_format` - Format of logger ([Reference](http://www.senchalabs.org/connect/logger.html))

### Date / Time format

Hexo uses [Moment.js](http://momentjs.com/) to parse and display date. Reference [documentation](http://momentjs.com/docs/#/displaying/format/) for more info.

- `date_format` - Date format
- `time_format` - Time format

### Pagination

- `per_page` - Article displayed per page
- `pagination_dir` - Pagination directory

### Disqus

- `disqus_shortname` - Disqus shortname

### Extensions

- `plugins` - Plugins to enable
- `theme` - Current theme

### Enhancement

- `auto_spacing` - Add space between eastern and Asian characters
- `titlecase` - Title capitalization

### Deployment

Reference [documentation](/Deployment) for more info.

- `type` - Type of deployment

## Default

``` yaml
# Basic
title: Hexo
subtitle: Node.js blog framework
description:
url: http://yoursite.com
author: John Doe
email:
language:

# Permalink
root: /
permalink: :year/:month/:day/:title/
tag_dir: tags
archive_dir: archives
category_dir: posts

# Archives
# 2: Paginate result
# 1: Display result in same page
# 0: Disable
archive: 2
category: 2
tag: 2

# Server
# Hexo uses Connect to serve static files
# Reference: http://www.senchalabs.org/connect/
port: 4000
logger: false
logger_format:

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
plugins:
theme: light

# Enhancement
auto_spacing: false
titlecase: false

# Deploy
deploy:
  type:
```

## Next step

- [Deploy](Deploy)
- [Basics](Basics)