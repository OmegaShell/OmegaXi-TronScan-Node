<!-- omega-reference-overview -->
> **OmegaShell research reference:** TRON explorer Node.js client reference. This repository preserves upstream documentation and is maintained for evaluation in [OmegaXi](https://github.com/OmegaShell/OmegaXi). It is not a standalone released Omega product. Existing upstream attribution and license terms apply.
<!-- end omega-reference-overview -->


<h1 align="center">
  Tronscan Client
  <br>
</h1>

<h4 align="center">
  Node Client for the <a href="https://github.com/tronscan/tronscan-frontend/blob/dev2019/document/api.md">Tronscan.org API</a>
</h4>

<p align="center">
  <a href="#how-to-use">How to Use</a>
</p>

# How to use

## Requirements

* Node v9.8.0

## Running tests

```bash
> npm test
```

## Usage

Install the package

```bash
> npm install @tronscanteam/apiclients
```

Use the HTTP Client

```javascript
import {Client} from "@tronscanteam/apiclients";

const client = new Client();

let recentBlocks = await client.getBlocks({
  sort: '-number',
  limit: 10,
});
```
