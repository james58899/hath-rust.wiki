hath-rust can drop-in replacement for the official jar, just put the executable file in the same directory as the jar and execute it.

If you want to switch back to the official version, be sure to check **Verify cache integrity** on the settings page.

## Binary
The pre-compiled binary minimum requires glibc 2.31(Ubuntu 20.04).

If you want to run on an older system, you can use the docker image below or [compile it yourself](https://github.com/james58899/hath-rust/wiki/Build).

1. Enter the directory of H@H
2. Download binary from [Release](https://github.com/james58899/hath-rust/releases)
3. Make the file executable: `chmod +x <file>`
5. (Recommend) Make hath-rust as a service and start it automatically when booting

## Docker
```bash
docker run -p <PORT> \
    -v <H@H directory>:/hath \
    -w /hath \
    --restart unless-stopped \
    --stop-timeout 600 \
    -d \
    ghcr.io/james58899/hath-rust
```

* `-p` Bind port to host
* `-v` Bind volume to /hath in container
* `-w` Set working directory for hath-rust, it should contain `cache` `data` `log` `download` `tmp` in working directory
* `--restart unless-stopped` Auto restart
* `--stop-timeout 600` Wait 600s before force kill
* `-d` Starts container in background