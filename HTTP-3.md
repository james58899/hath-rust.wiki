HTTP/3 significantly reduces connection times by replacing TCP + TLS with QUIC, leading to substantial performance improvements in H@H usage scenarios.  
hath-rust includes experimental support for HTTP/3, which can be enabled using the `--enable-h3` option.

## Important Notes
Browsers typically include automatic fallback mechanisms, so enabling HTTP/3 generally doesn't affect quality.  
However, HTTP/3 and QUIC are relatively new technologies. Before enabling HTTP/3 support, please review the considerations below.

### UDP Port Must Be Opened
QUIC relies on UDP as its underlying protocol. If you have a firewall or port forwarding configured, ensure the relevant UDP port is also opened.

### Increased CPU Usage
Current implementations of HTTP/3 and QUIC are not fully optimized, which may lead to higher CPU usage.  
This is usually not a significant issue, as the load can be distributed across multiple CPU cores, and the number of HTTP/3 requests is relatively low.

### Increased Memory Usage
Switching from TCP to QUIC means that buffers previously managed by the operating system are now handled by the application itself.  
As a result, while the program's memory footprint may increase, the overall system memory usage should not change dramatically.

### Few Requests Use HTTP/3
When a browser connects for the first time, it doesn't know HTTP/3 is available, so it won't use it initially. After receiving the first response, the browser learns about HTTP/3 availability via the [Alt-Svc](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Alt-Svc) header and will switch to HTTP/3 for subsequent requests.

Additionally, due to the H@H mechanism and the fact that many third-party readers do not yet support HTTP/3, actual HTTP/3 usage remains low. Based on statistics from my own client, only about 10% of requests use HTTP/3.

### May Be Slower Than HTTP/1.1
Although HTTP/3 is technically superior to HTTP/1.1, real-world factors can reduce its effectiveness. For example, ISP-imposed rate limits on UDP traffic or firewalls that are restrictive toward UDP may cause connection failures.

On low-latency, low-packet-loss networks, QUIC performance might be slightly inferior to traditional TCP. However, on high-latency or high-packet-loss networks, QUIC is typically much faster than TCP.

## Example
### Enabling HTTP/3
```
hath-rust --enable-h3
```

### Enabling HTTP/3 with Docker
Ensure Docker forwards the UDP port to the container as well.
```
docker run -p 443:443 -p 443:443/udp ... ghcr.io/james58899/hath-rust --enable-h3
```

## Testing
To verify HTTP/3 is working properly, you can download curl that supports HTTP/3 from [static-curl](https://github.com/stunnel/static-curl/releases).

Example command:
```
./curl -v -k --http3 https://<public ip>:443
```