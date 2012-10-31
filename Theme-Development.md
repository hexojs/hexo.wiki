## Structure

```
|-- _config.yml
|-- layout
|-- source
```

### _config.yml

Theme configuration data.

### layout

Layouts folder. You can use [EJS] or [Swig] as template engine, or you can install [renderer plugins](Plugins) to use your favorite template engine.

Basic layouts:

- **archive**: Archive
- **category**: Category archive
- **index**: Index
- **page**: Page
- **post**: Post
- **tag**: Tag archive

### source

Source files folder. The files in this folder will be rendered and copied to `public` folder when installing. (Files or folders whose name started with `.` or `_` won't be copied)

## Variable

### site

Global site data.

- posts: All posts. Sorted by published date.
- pages: All pages. Sorted by published date.
- categories: All categories. Sorted alphabetically.
- tags: All tags. Sorted alphabetically.

### page

Page data. The content is various from pages.

### config

Global [configuration](Configure).

### theme

Theme configuration.

## Helper

You can use helpers in the templates.

*※The following syntax is written in EJS.*

### css

Append CSS file.

#### Syntax

```
<%- css(path) %>
```

#### Example

Input: 

```
<%- css('style.css') %>
```

Output:

```
<link rel="stylesheet" href="style.css" type="text/css">
```

### js

Append JavaScript file.

#### Syntax

```
<%- js(path) %>
```

Input: 

```
<%- js('script.js') %>
```

Output:

```
<script type="text/javascript" src="script.js"></script>
```

### escape

Escape content to save HTML.

#### Syntax

```
<%- escape(string) %>
```

### trim

Clear all spaces in content.

#### Syntax

```
<%- trim(string) %>
```

#### Example

Input:

```
<%- trim('Today is a good day.') %>
```

Output:

```
Todayisagoodday.
```

### strip

Clear all HTML tags in content.

#### Syntax

```
<%- strip(string) %>
```

#### Example

Input:

```
<%- strip('<h1>I'm a title.</h1>') %>
```

Output:

```
I'm a title.
```

### partial

Load other layout. You can use `locals` to define variables in the partial layout. (Same as [express-partials])

#### Syntax

```
<%- partial(layout, locals) %>
```

### titlecase

Transform string to proper title capitalization.

#### Syntax

```
<%- titlecase(string) %>
```

#### Example

Input:

```
<%- titlecase('Hexo is a fast, simple web framework.') %>
```

Output:

```
Hexo is a Fast, Simple Web Framework.
```

### tagcloud

#### Syntax

```
<%- tagcloud(tags, options) %>
```

#### Options

- **min_font**: Minimal font size. (Default is `10`)
- **max_font**: Maximum font size. (Default is `20`)
- **unit**: Unit of font size. (Default is `px`)
- **amount**: Amount of the tags. (Default is `40`)
- **orderby**: Order of the tags. (Default is `name`)
- **order**: Sort order. `1`, `asc` means ascending sort; `-1`, `desc` means descending sort. `rand`, `random` means random sort. (Default is `1`)

[EJS]: https://github.com/visionmedia/ejs
[Swig]: http://paularmstrong.github.com/swig/
[express-partials]: https://github.com/publicclass/express-partials