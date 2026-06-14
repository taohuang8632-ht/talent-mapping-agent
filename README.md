# Talent Mapping Agent

> A portable Windows desktop tool for company organization mapping, organization-change intelligence, and AI-assisted talent research.

[Download latest release](https://github.com/taohuang8632-ht/talent-mapping-agent/releases/latest) | [Download v4.1 ZIP](https://github.com/taohuang8632-ht/talent-mapping-agent/releases/download/v4.1/Talent.Mapping.Agent.v4.1.zip) | [Release notes](docs/release-notes/v4.1.md)

## Overview

Talent Mapping Agent is built for talent mapping and executive-search research workflows where a researcher needs to maintain a clean company organization graph, track public organization changes, and turn signals from news, official websites, and hiring pages into structured mapping updates.

The application runs as a portable Windows desktop package. Mapping data, API configuration, imported data, and user edits are stored locally in the extracted folder, so the app can be copied to another machine without a separate database setup.

## Key Features

- Company organization mapping canvas with expandable company, BU, subsidiary, team, direction, role, and candidate nodes.
- AI-assisted organization-change radar for converting public signals into clean graph patches.
- Parallel company intelligence crawler for news, official website, and hiring-page research.
- Mapping update queue with evidence, confidence, target node, and suggested structure change.
- Node editing, deletion, import/export, local notes, manual positioning, and operation history.
- Child node type editor, supporting changes such as `BU -> subsidiary` or `BU -> team`.
- Portable local storage with API keys excluded from the distributed release.

## Download & Installation

### Windows Portable

1. Download `Talent.Mapping.Agent.v4.1.zip` from the latest GitHub Release.
2. Extract the ZIP file to a local folder.
3. Run `Talent Mapping Agent.exe`.
4. Optional: open Settings in the app and add your own AI/search API keys.

Direct download:

```text
https://github.com/taohuang8632-ht/talent-mapping-agent/releases/download/v4.1/Talent.Mapping.Agent.v4.1.zip
```

### System Requirements

- Windows 10 or later.
- Internet access is required for live search, crawling, and AI-assisted analysis.
- No external database is required.

## Data & Privacy

- Runtime data is stored in `mapping/` next to the executable.
- Main mapping file: `mapping/mapping-store.json`.
- API configuration file: `mapping/api-config.json`.
- The release package does not include a real API key.
- Operation history is capped to the latest 30 saves to avoid oversized local snapshots.

## Release Asset

| Version | Asset | Size | SHA256 |
| --- | --- | ---: | --- |
| v4.1 | [Talent.Mapping.Agent.v4.1.zip](https://github.com/taohuang8632-ht/talent-mapping-agent/releases/download/v4.1/Talent.Mapping.Agent.v4.1.zip) | 130.7 MB | `6806e8910f97b3b59892a581bc16d1bdc33a9dc39a4b148ea525b2511789cd38` |

## Project Status

This repository currently distributes the packaged desktop release. Source packaging notes and release notes are maintained in the repository, while the Windows portable build is published through GitHub Releases.
