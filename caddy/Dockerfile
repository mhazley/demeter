# Caddy with the Route 53 DNS plugin (needed for the DNS-01 wildcard cert).
# Pin both tags to the current Caddy release when you build it.
FROM caddy:2-builder AS builder
RUN xcaddy build --with github.com/caddy-dns/route53

FROM caddy:2
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
