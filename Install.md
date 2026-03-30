hath-rust can drop-in replacement for the official jar, just put the executable file in the same directory as the jar and execute it.

## Binary
The gnu variants binary minimum requires glibc 2.35(Ubuntu 22.04).  
When the environment does not meet the requirements, there is a musl variant that can be used.

If you want to run on a platform that is not pre-compiled, you can try to [compile it yourself](https://github.com/james58899/hath-rust/wiki/Build), but it is not guaranteed to work.

1. Enter the directory of H@H
2. Download binary from [Release](https://github.com/james58899/hath-rust/releases)
3. Make the file executable: `chmod +x <file>`
5. (Recommend) Make hath-rust as a service and start it automatically when booting

## Docker
```shell
docker run --name hath \
    -p <PORT>:<PORT> \
    -v <H@H directory>:/hath \
    -w /hath \
    --restart unless-stopped \
    --stop-timeout 600 \
    -d \
    ghcr.io/james58899/hath-rust
```

* `--name` Container name
* `-p` Bind port to host
* `-v` Bind volume to /hath in container
* `-w` Set the working directory for hath-rust, it should contain `cache` `data` `log` `download` `tmp` in the working directory
* `--restart unless-stopped` Auto-restart
* `--stop-timeout 600` Wait 600s before force kill
* `-d` Starts container in background

### Run as non-root user
If the H@H directory has a different owner, you can add the `-u <UID>:<GID>` option to change the user.  
Example of run as current user:
```shell
docker run --name hath \
    -p <PORT>:<PORT> \
    -u $(id -u):$(id -g) \
    -v <H@H directory>:/hath \
    ...
```
Docker by default allows `NET_BIND_SERVICE` to allow bind to ports less than 1024.  
If a bind error occurs, you can try adding `--cap-add NET_BIND_SERVICE`.