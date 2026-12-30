FROM docker.io/library/caddy:2.11.9-builder@sha256:409a9e515de42fb07fda78ac23b0c37f75d6a039858c399cad3de5c1c97eeeeb AS builder
# Caddy 2.11.9's go.mod pins golang.org/x/net v0.60.0. Lift it to v0.63.0 in
# the build. Verified: the resulting binary reports golang.org/x/net v0.63.0
# and builds all three plugins.
RUN xcaddy build \
    --with github.com/caddy-dns/cloudflare@v0.2.4 \
    --with github.com/mholt/caddy-ratelimit@v0.1.0 \
    --with github.com/corazawaf/coraza-caddy/v2@v2.7.1 \
    --replace golang.org/x/net=golang.org/x/net@v0.63.0

FROM docker.io/library/caddy:2.11.9@sha256:ba5419d52b77fc3e52d78418342ed27f009d9d36dbae790d12a5dfbbde1b4ab7
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
