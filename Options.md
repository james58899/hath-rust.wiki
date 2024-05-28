The options of hath-rust are similar to the official ones. You can refer to the [Official wiki](https://ehwiki.org/wiki/Hentai@Home#Software).

```
Usage: hath-rust [OPTIONS]

Options:
      --port <PORT>                      Overrides the port set in the client's settings
      --cache-dir <CACHE_DIR>            Cache data location [default: cache]
      --data-dir <DATA_DIR>              Login data location [default: data]
      --download-dir <DOWNLOAD_DIR>      Downloader save location [default: download]
      --log-dir <LOG_DIR>                Logs location [default: log]
      --temp-dir <TEMP_DIR>              Temporary location for proxy request [default: tmp]
      --disable-logging                  Disable writing non-error logs to file
      --flush-log                        Flush the logs to disk every line
      --max-connection <MAX_CONNECTION>  Override the max connection soft limit, should only be used in special cases [default: 0]
      --disable-ip-origin-check          Disable server command ip check
      --proxy <PROXY>                    Configure proxy for fetch cache
      --force-background-scan            Force background cache scan, even if verify cache integrity is enabled
  -h, --help                             Print help
  -V, --version                          Print version
```

## Docker example
```bash
docker run ... ghcr.io/james58899/hath-rust --port <PORT>
```
