# Local Hermes Agent patches

## Configurable reverse-proxy WebSocket origins

Hermes Dashboard is bound securely to:

    127.0.0.1:9119

It is exposed through Cloudflare Tunnel at:

    https://hermes.hamisland.uk

Hermes Agent 0.18.2 compared the browser WebSocket Origin header with
the local bind address. This caused legitimate WebSocket connections to
be rejected with:

    origin_mismatch origin=https://hermes.hamisland.uk bound=127.0.0.1

The browser then reported:

    Chat connection interrupted (code 1006)

A small local patch in:

    hermes_cli/web_server.py

allows explicitly configured reverse-proxy origins through the
environment variable:

    HERMES_ALLOWED_ORIGINS

The systemd setting is stored in:

    /etc/systemd/system/hermes-dashboard.service.d/allowed-origins.conf

Current value:

    HERMES_ALLOWED_ORIGINS=https://hermes.hamisland.uk

Multiple origins may be configured as a comma-separated list.

After upgrading Hermes:

1. Check whether upstream Hermes supports external allowed origins.
2. Test the dashboard Chat WebSocket.
3. Reapply this patch only if the origin mismatch returns.
4. Keep the dashboard bound to 127.0.0.1.
