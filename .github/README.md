<p align="center"><img src="../art/header.png" alt="PERSCOM Documentation"></p>

<div align="center">

# PERSCOM Documentation

The official documentation for PERSCOM, built with [Mintlify](https://mintlify.com).

[![Documentation](https://img.shields.io/badge/docs-perscom.io-blue)](https://docs.perscom.io)
[![License](https://img.shields.io/badge/license-MIT-green)](../LICENSE.md)

</div>

## About PERSCOM

[PERSCOM](https://perscom.io) is a powerful personnel management platform built for military
simulation units, emergency services, and public safety organizations. It provides tools for
managing personnel records, assignments, awards, qualifications, and more.

## Documentation Structure

| Path                         | Description                                                    |
| ---------------------------- | -------------------------------------------------------------- |
| `docs/`                      | General product documentation                                  |
| `guides/`                    | Step-by-step user guides, grouped into the subfolders below    |
| `guides/personnel/`          | Personnel guides                                               |
| `guides/organization/`       | Organization guides                                            |
| `guides/operations/`         | Operations guides                                              |
| `guides/administration/`     | Administration guides                                          |
| `integrations/`              | API, OAuth, SDK, webhooks, MCP, and third-party integrations   |
| `api-reference/`             | API overview pages and endpoint pages (`endpoints/`)           |
| `api-reference/openapi.json` | OpenAPI specification for the PERSCOM API                      |
| `docs.json`                  | Mintlify configuration: navigation, theming, and site settings |

The PERSCOM app serves `api-reference/openapi.json` from the `master` branch at
`https://api.perscom.io/spec.json`, so the specification is the live API contract.

## Local Development

### Prerequisites

- [Node.js](https://nodejs.org/) (v20.17 or higher)
- npm

### Setup

1. Clone the repository:
    ```bash
    git clone https://github.com/DeschutesDesignGroupLLC/perscom-docs.git
    cd perscom-docs
    ```

2. Install dependencies:
    ```bash
    npm install
    ```

3. Start the development server:
    ```bash
    npx mint dev
    ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Checks

Run these before committing:

```bash
# Format JavaScript and JSON files with Prettier
npm run format

# Check for broken internal links
npx mint broken-links

# Validate the OpenAPI specification
npx mint openapi-check api-reference/openapi.json

# Sort the specification's paths alphabetically
python3 scripts/sort_openapi_paths.py
```

## Contributing

We welcome contributions to improve the documentation. Please see
[CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

### Quick Contribution Guide

1. Fork the repository
2. Create a feature branch (`git checkout -b improve-docs`)
3. Make your changes
4. Run the [checks](#checks) on your changes
5. Commit your changes (`git commit -m "Improve X documentation"`)
6. Push to the branch (`git push origin improve-docs`)
7. Open a Pull Request

## Resources

- [PERSCOM Website](https://perscom.io)
- [Live Documentation](https://docs.perscom.io)
- [API Reference](https://docs.perscom.io/api-reference/introduction)
- [Community Slack](https://perscom.io/slack)

## License

This documentation is open source and available under the [MIT License](../LICENSE.md).