## Post

### Create

Execute the following command to create a new post:

```
hexo new_post <title>
```

Then you will get a file named `title.md` in `source/_posts` folder with the following content:

```
---
layout: post
title: title
date: YYYY-MM-DD HH:mm:ss
comments: true
tags:
---
```

### Configure

You can use [YAML Front Matter](https://github.com/mojombo/jekyll/wiki/YAML-Front-Matter) to configure specific files.

The following is the default variables. You can add custom variable whatever you like.

- `layout` - Layout of the article
- `title` - Title of the article
- `date` - Published date of your article
- `comments` - To enable comments in this article
- `tags` - Tags of the article.

### Category

Category is the relative path to `source/_posts` folder. For example, `source/_posts/Fruit/title.md` gets one category named `Fruit`; `source/_posts/Fruit/Apple/title.md` gets two category named `Fruit` and `Apple`.

### Tags

```
# Single tag
tags: Apple

# Multiple tags
tags: [Apple, Banana]

tags:
- Apple
- Banana
```

## Page

### Create

Execute the following command to create a new post:

```
hexo new_page <title>
```

Then you will get a file named `index.md` in `source/title` folder with the following content:

*※ Page doesn't support tag and category.*

```
---
layout: post
title: title
date: YYYY-MM-DD HH:mm:ss
comments: true
---
```

### Configure

You can use [YAML Front Matter](https://github.com/mojombo/jekyll/wiki/YAML-Front-Matter) to configure specific files.

The following is the default variables. You can add custom variable whatever you like.

- `layout` - Layout of your article
- `title` - Title of your article
- `date` - Published date of your article
- `comments` - To enable comments in this article

## Generate

Execute the following command to transform your articles into HTML files:

```
hexo generate
```