## Built-in Server

Hexo uses [Connect](https://github.com/senchalabs/connect) as static file server. You can configure port in `_config.yml`.

Execute the following command to start server:

```
hexo server
```

### Logger

Edit `_config.yml` to enable logger.

```
logger: true
logger_format:
```

You can change how logger displays by edit `logger_format`.

Reference: <http://www.senchalabs.org/connect/logger.html>

## Pow

Hexo also supports [Pow](http://pow.cx/).

Execute the following command to setup:

```
cd ~/.pow
ln -s /path/to/myapp myapp
```

Then your site will be running at `http://myapp.dev`.