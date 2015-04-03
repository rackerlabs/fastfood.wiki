#### Generate a changelog

As seen here: https://github.com/rackerlabs/fastfood/releases/tag/v0.1.7

```
$ git log --date=short --no-color \
    --pretty=format:'%h :heavy_minus_sign: %s :small_blue_diamond: %an' \
    refs/tags/v0.1.6..HEAD
```
