Hexo ports some plugins from [Octopress]. So you can use the following plugins as if using [Octopress].

## Blockquote

### Syntax

```
{% blockquote [author[, source]] [link] [source_link_title] %}
content
{% endblockquote %}
```

**Alias**: `quote`

## Code Block

### Syntax

```
{% codeblock [title] [lang:language] [url] [link text] %}
content
{% endcodeblock %}
```

**Alias**: `code`

## Pull Quote

### Syntax

```
{% pullquote [class_name] %}
content
{% endpullquote %}
```

## jsFiddle

### Syntax

```
{% jsfiddle shorttag [tabs] [skin] [width] [height] %}
```

## Gist Tag

### Syntax

```
{% gist gist_id [filename] %}
```

## Youtube

### Syntax

```
{% youtube video_id %}
```

## Vimeo

### Syntax

```
{% vimeo video_id %}
```

[Octopress]: http://octopress.org/