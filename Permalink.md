## Variables

- `year` - 4-digit year of article
- `month` - 2-digit month of article
- `day` - 2-digit date of article
- `title` - Filename of article
- `category` - Category (relative path to `source/_posts`) of article

## Examples

Given a post named `nodejs-rock.md` and with the following variables:

```
---
layout: post
title: Node.js Rocks!
date: 2012-10-09 14:09:37
tags:
- Node.js
- JavaScript
---
```

Then result will be:

```
`:year/:month/:day/:title` => /2012/10/09/nodejs-rock
`:year-:month-:day/:title` => /2012-10-09/nodejs-rock
`:category/:year/:month/:day/:title` => /post/2012/10/09/nodejs-rock
```