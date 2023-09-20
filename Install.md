hath-rust can drop-in replacement for the official jar, just put the executable file in the same directory as the jar and execute it.

If you want to switch back to the official version, be sure to check **Verify cache integrity** on the settings page.

## Binary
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