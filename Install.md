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