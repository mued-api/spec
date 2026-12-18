# µEd API (µEd-api)

Education Microservices API **specification**.

This repository is intentionally **spec-only**. It defines an **OpenAPI 3.2** contract that educational services can implement to conform to the µEd API.

## Contents

- `openapi.yml` — the main entry point (OpenAPI 3.2)
- `paths/` — endpoint definitions (multi-file structure)
- `LICENSE` — Apache License 2.0

## What the spec covers

At a high level, the API specifies endpoints for:

- generating feedback for student submissions
- educational chat interactions
- analyzing learner data, such as grouping learners by their progress

All request/response shapes, validation rules, and examples live in the spec files.

## Extending the spec for your platform

Platform-specific data that isn't common across implementers doesn't
belong in core schemas. Use the `vendorExtensions` extension point
(namespaced under `x-<platform-slug>` keys) instead of forking or
proposing vendor-specific fields into the core spec. See
[VENDOR_EXTENSIONS.md](VENDOR_EXTENSIONS.md) for the namespace registry,
usage details, and the rule for when a concept graduates into a core
schema.

## Development

### Prerequisites

```bash
npm install
```

### Linting

Lint the OpenAPI spec using [Redocly CLI](https://redocly.com/docs/cli/):

```bash
npm run lint
```

### Bundling

Bundle the multi-file spec into a single file at `dist/openapi.yml`:

```bash
npm run bundle
```

## Viewing the spec

The published spec is also available in an online viewer at [mued.org/spec](https://mued.org/spec/).

For local viewing, open `openapi.yml` in any OpenAPI-capable tool (e.g., Swagger Editor, Swagger UI, Stoplight, Redocly). If you want a single-file version, run `npm run bundle` first and then open `dist/openapi.yml`.

## Contributing

Contributor workflow guidance for issues, branching, reviews, and merging lives in [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The µEd API specification is licensed under the [Apache License 2.0](LICENSE).
