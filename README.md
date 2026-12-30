# UCP agent profile

The public [Universal Commerce Protocol](https://ucp.dev/) agent profile that Corvus MCP bridges send to Shopify stores as `meta["ucp-agent"].profile`, so the store can negotiate capabilities (catalog search and lookup, cart, checkout, order, ask).

Served from (use this URL):

https://cdn.jsdelivr.net/gh/loganventer/Corvus.Config.Agent.UcpProfile@main/ucp-agent.json

Shopify rejects the other hosts: GitHub raw serves `text/plain` ("Invalid content type") and GitHub Pages sends `Cache-Control: max-age=600` without `public` ("Invalid cache control"). jsDelivr serves `application/json` with `Cache-Control: public`.

UCP version: 2026-08-25. The capability set follows Shopify's documented example profile.
