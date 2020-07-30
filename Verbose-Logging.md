## Enable Verbose Logging

Spider prefers not to overwhelm terminal with verbose logs that are redundant for most of the cases. However those verbose logs come quite handy when it comes to debug anything. You can enable verbose logging by using `--verbose` option on build command.

```shell
spider build --verbose

# watching directories with verbose logs
spider build --watch --verbose
```