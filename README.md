<!-- omega-readiness-v1 -->
<p><a href="https://github.com/OmegaShell/OmegaXi"><img src="https://raw.githubusercontent.com/OmegaShell/.github/main/profile/assets/omega-xi.svg" width="48" alt="OmegaXi"/></a></p>

**Source reference · [OmegaXi](https://github.com/OmegaShell/OmegaXi)** · [Upstream](https://github.com/tronscan/tronscan-node-client)

Independent explorer research reference; engine selection and integration pending.

This repository has no separate commercial release target; readiness is tracked at the parent product. Original upstream documentation and license follow.
<!-- end omega-readiness-v1 -->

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
