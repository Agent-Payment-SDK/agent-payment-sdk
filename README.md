<!-- SPDX-License-Identifier: Apache-2.0 -->
# Agent-Payment-SDK

No agent payment moves without resolved authority.

The Agent Payment SDK gates every AI-agent payment behind a governance decision. Before money moves, the action is checked for admissibility — purpose, scope, spend limits, delegated authority — and a signed Evidence Pack™ is emitted. Strong-Customer-Authentication aware.

This repository is the **public, patent-safe contract surface** for the SDK: schemas, client types, and runnable examples under Apache-2.0. It deliberately contains **no mechanism** — decision computation and evidence signing live in the KYE Protocol™ runtime and are reached only through the published contract.

## Install
```bash
npm install @agent-sdk/agent-payment-sdk
pip install agent-agent-payment-sdk
```

## Quickstart
```ts
import { Client } from "@agent-sdk/agent-payment-sdk";
const client = new Client({ baseUrl: process.env.KYE_BASE_URL });
const verdict = await client.authorizePayment(action);
```

## Verification
Every Evidence Pack™ this SDK returns is **replay-verifiable from public keys alone** — no access to the runtime internals is required to confirm what happened and who authorised it.

## License
Apache-2.0. See [LICENSE](./LICENSE).

_Part of the KYE Protocol™ ecosystem — https://kyeprotocol.com_
