# Changelog

All notable changes to **investment-management-mcp** are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-23

### Added

- MCP server generated from the API specification (`openapi/openapi.json`), served over Streamable HTTP at `/mcp`.
- 6 tools: `list_orders`, `create_order`, `get_order_by_id`, `cancel_order`, `refund_order`, `get_product_inventory`.
- Authentication: OAuth 2.0 client credentials.
- Unit tests and a CI/CD workflow that builds, tests and deploys to Cloud Run.
- A Postman collection with tests for the MCP endpoint.
