FROM caddy:builder AS builder

# Pure-Go brotli (molecule-man/go-brrr via ueffel/caddy-brotli) - no cgo, so the
# binary stays static and the image stays cross-compilable. Benchmarked faster
# than the cgo cbrotli module on this site's payloads; see README.
RUN mkdir -p /var/tmp/go-build
ENV GOTMPDIR=/var/tmp/go-build
RUN xcaddy build \
  --with github.com/ueffel/caddy-brotli \
  --with github.com/mholt/caddy-l4

FROM caddy:latest
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
