# Opium client

Recovered browser-side assets from opium.best. The loader in this copy is decoded; some assets remain encoded.

This is not a recovered backend. The client uses the original remote Wisp server discovery, so proxy availability depends on those servers.

## Run locally
Run `node serve.js`, then open http://127.0.0.1:8765. Node.js is required.

## Assets
The public asset bundle was retrieved from https://github.com/lightspeedsystems-inc/storage. The local loader and service worker were adjusted to serve assets from this copy.