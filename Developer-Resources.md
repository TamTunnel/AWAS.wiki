# Developer Resources

Everything you need to build with AWAS: tools, examples, libraries, and references.

## Official Resources
- Repository: https://github.com/TamTunnel/awas
- Wiki Home: https://github.com/TamTunnel/awas/wiki
- Specification: [[Specification]]
- Implementation Guide: [[Implementation Guide]]
- Security Practices: [[Security Practices]]
- FAQ: [[FAQ]]
- Example AI Manifest: [[Example AI Manifest]]

## Example Projects and Code
- Examples directory: /examples (sample manifests, annotated HTML, server stubs)
- Quick-start manifest templates: /examples/manifests
- Headless E2E tests: /examples/tests

## Tools and Validators
- JSON Schema validators: Ajv (Node), jsonschema (Python), serde_json + schemars (Rust)
- DOM selector testing: Playwright, Puppeteer, Selenium
- Linting: ESLint configs for data-awas-* attributes (example in /examples)
- Load testing: k6, Artillery for per-action rate/latency

## Client Libraries (community)
- JavaScript/TypeScript: awas-client-js (parse manifest, execute actions in browser)
- Python: awas-client-py (requests + Playwright helpers)
- Rust: awas-client-rs (manifest types + fetch)

Note: See the repo Issues for links or status of community libs if not yet published.

## Reference Standards and Prior Art
- JSON Schema (validation patterns)
- OpenAPI (API documentation style)
- Schema.org (semantic markup you can reuse in selectors)
- robots.txt, sitemap.xml (discovery and access patterns)
- CORS, CSP, HSTS (security headers)

## Interop and Extensibility
- Use `x-*` fields for custom metadata
- Reference OpenAPI specs via `x-openapi` links
- Cross-link to schema files: `/.well-known/ai-actions.schema.json`

## Community and Support
- Discussions: GitHub Discussions (open a thread for proposals/questions)
- Issues: create issues for bugs, enhancements, and spec clarifications
- Security: responsible disclosure via SECURITY.md or GitHub Security tab
- Chat: link to community chat (Discord/Slack) if available

## Roadmap and Contributions
- See the project board and open milestones in the repo
- Good first issues are labeled; PRs welcome
- Please add tests and update docs when changing the spec
