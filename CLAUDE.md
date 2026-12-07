# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this
repository.

## Project Overview

This is the PERSCOM documentation site built with Mintlify. PERSCOM is a comprehensive personnel
management suite for police, fire, EMS, military, and public safety agencies. The documentation
covers the product introduction, guides, integrations, and comprehensive API reference.

## Development Commands

- `npx mint dev` - Preview the site locally at http://localhost:3000
- `npx mint broken-links` - Check every page for broken internal links
- `npx mint validate` - Build the site and validate `docs.json` and every page
- `npx mint openapi-check api-reference/openapi.json` - Validate the OpenAPI specification
- `python3 scripts/sort_openapi_paths.py` - Sort the specification's paths (see below)
- `npm run format` - Format JavaScript and JSON files with Prettier using `.prettierrc`

## Project Structure

### Documentation Organization

- `docs/` - General product documentation (introduction, getting started, pricing, etc.)
- `guides/` - Step-by-step guides for users, grouped into subfolders:
  - `guides/personnel/`
  - `guides/organization/`
  - `guides/operations/`
  - `guides/administration/`
- `integrations/` - Documentation for the API, OAuth, the PHP SDK, webhooks, automations,
  widgets, the MCP server (`integrations/mcp.mdx`), and third-party integrations
- `api-reference/` - API documentation: overview pages, `openapi.json`, and `endpoints/`, which
  holds the endpoint pages grouped by resource

### Content Architecture

- `docs.json` - Mintlify configuration file defining site navigation, theming, and structure
- `api-reference/openapi.json` - OpenAPI specification for the PERSCOM API
- All documentation files use `.mdx` format (Markdown with JSX components)

### The Specification Is the Live API Contract

The PERSCOM app proxies `api-reference/openapi.json` from this repository's `master` branch and
serves it at `/spec.json` on the API domain (`https://api.perscom.io/spec.json`). Whatever merges
to `master` is the contract API consumers read, so every change to the specification must match
the API's real behavior.

### API Documentation Structure

The API reference is extensively organized with endpoints grouped by resource:

- Core resources: Users, Groups, Units, Positions, Ranks, Awards, etc.
- Record types: Assignment, Award, Combat, Qualification, Rank, Service, Training records
- Relationship endpoints: User-specific operations for each resource type
- Each endpoint group includes standard CRUD operations plus batch operations
- Each operation has one page at `api-reference/endpoints/<tag-slug>/<summary-slug>.mdx` whose
  only content is the frontmatter `openapi: <method> <path>`; the set of pages, and the endpoint
  groups in `docs.json`, match the specification's operations and tags exactly

### Key Features

- Supports Bearer token authentication for API endpoints
- Features comprehensive navigation with icons and nested groupings
- Configured for light/dark theme support
- Page feedback (thumbs rating, suggest edits) is configured in the Mintlify dashboard, not in
  `docs.json`

### Development Notes

- Uses Prettier for code formatting with specific configuration in `.prettierrc`
- No build process required - Mintlify handles deployment
- Content is organized following Mintlify's conventions with frontmatter metadata
- Before finishing a change, run `npx mint broken-links`, and run `npx mint openapi-check` on
  the specification whenever it changed

## OpenAPI Specification Guidelines

### Endpoint Organization

- **CRITICAL**: All endpoints in `api-reference/openapi.json` must be sorted alphabetically by path
- When adding new endpoints, ensure they are inserted in the correct alphabetical position
- Maintain consistent alphabetical ordering to ensure predictable documentation generation
- Example correct ordering:
  ```
  /{version}/announcements
  /{version}/categories/{category}/awards
  /{version}/categories/{category}/awards/attach
  /{version}/categories/{category}/awards/batch
  /{version}/groups/{group}/units
  /{version}/groups/{group}/units/attach
  /{version}/groups/{group}/units/batch
  ```

### Automated Path Sorting

- Run `python3 scripts/sort_openapi_paths.py` to sort every key under `paths` by plain string
  order, which places literal segments before `{parameter}` segments
  (`/{version}/announcements/batch` before `/{version}/announcements/{announcement}`)
- The script moves whole path entries without changing them, but rewrites the entire file as JSON
  with two-space indentation, escaped non-ASCII characters, and no trailing newline
- Run it after adding new endpoints to maintain proper organization
- The script accepts an optional path argument or defaults to `api-reference/openapi.json`
