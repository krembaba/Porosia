# CLAUDE.md: Made in Kosovo product passports (BlockJump Challenge 2)

## What we're building

A proof of concept (PoC) for the BlockJump Open Innovation Challenges (Kutia and Compellio), Challenge 2: Digital Product Passports.

Small Kosovo producers who sell on Instagram and Facebook (honey, ajvar, rakia, wine, filigree) create a digital passport for each batch. It records origin, ingredients or materials, production date and certificates. Each passport is registered as a TAR (Tokenised Asset Record) through the Compellio Registry API, and the product carries a QR code. A buyer scans the code and a public page shows the passport and checks it against the checksum stored on-chain: "Verified ✓" if the data is unchanged, a red warning if it was altered. Updates (a new certificate, a correction) are new TAR versions, so the full history stays visible.

Users: producers create passports; buyers, shops and inspectors verify them.

## Deadline and judging

- Submission deadline: **Sunday 13 Dec 2026, 23:59 CET**. Feature freeze: **Sunday 12:00**.
- We submit this repo, a report of at most 4 pages, and a demo video of at most 2 minutes. Without a working Registry API integration the entry is not scored.
- 70%: Scope and functionality. Does it work, does it use the Registry API properly, does it match the report?
- 30%: Plan to adoption (not code).
- Only the Registry integration is judged technically. The UI can be plain. **Put effort into a correct, demonstrable Registry and verification loop, not polish.**

## Rules (non-negotiable)

1. Every passport and every update goes through the Compellio Registry API. Nothing in the demo path is mocked.
2. Verification must not trust our backend. The public page computes the hash itself and reads the checksum **directly from the TAR contract on-chain** (`getChecksum(version)`) with viem. Our API only supplies the passport JSON and the TAR id. The API never returns a "verified" flag.
3. One registration at a time: the Registry does not support parallel registrations. All POST and PUT calls to the Registry go through a single sequential queue.
4. No private keys or secrets in git. Use a git-ignored `.env` and commit `.env.example`. The private key in the Registry's example compose file is public: use it on the local chain only.
5. Never use mainnet. Local chain for development, Etherlink Shadownet testnet for the live demo.
6. Keep it small. If a feature isn't in "Scope" below, ask before building it.
7. Don't invent Registry API shapes. Check the Swagger UI (`http://localhost:8080/swagger`) and the Registry README. If something is unclear, write it down in `docs/registry-notes.md` and ask.

## Compellio Registry: what we know

Source: BlockJump Getting Started guide v1.1 (Registry API and BCBCTI).

- Runs locally with Docker. Copy `docker-compose.yml` from the Registry README's Deployment section into `infra/registry/`, then run `docker compose up -d`. This starts the Registry and a local test chain with prefunded accounts.
  - Registry API: `http://localhost:8080`, Swagger UI at `/swagger`
  - Chain RPC: `http://localhost:8545`, chain ID `31337`
- A TAR is one smart contract per record plus its JSON. The Registry canonicalises the JSON, hashes it and stores the checksum on-chain. The JSON itself stays off-chain.
- TAR id format: `urn:tar:eip155.<chainId>:<contractAddress>`. The contract address is the last segment.
- Endpoints:
  - `POST /api/v1/TAR` with a JSON body → `201` with `{ id, version, checksum, data }`
  - `GET /api/v1/TAR/{id}` → latest version
  - `PUT /api/v1/TAR/{id}` with a JSON body → new version
  - `GET /api/v1/TAR/version/{id}:{n}` → a specific version (older versions stay readable)
- Verification: canonicalise with JCS (RFC 8785), take SHA-256, compare with `getChecksum(version)` on the contract.
- Records should reference a TAR Profile through `@context` (see "Data initialization" in the Registry README).
- Error "Contract deployment failed" means the Registry can't reach the chain or its wallet has no funds.
- Testnet: set `DCAP__PrivateKey`, `DCAP__BlockchainUrl` and `DCAP__BlockchainId` in the Registry's compose file. Etherlink Shadownet uses chain ID `127823`, faucet `shadownet.faucet.etherlink.com`, explorer `shadownet.explorer.etherlink.com`. Use a new wallet made only for this challenge.
- BCBCTI (STIX/TAXII) belongs to the cybersecurity challenge. Ignore it.

### Unknowns the spike must answer first

- The exact `getChecksum` signature and return type, and the checksum format (hex string? `0x` prefix? bytes32?). We need the contract ABI: look in the README, Swagger and the `DCAP.Web` repo. If it isn't there, ask on the challenge Discord.
- Is the checksum computed over the body we send, or over the `data` the Registry returns (does it add fields)?
- Does our JCS implementation (for example the `canonicalize` npm package) produce the same hash as the Registry? Test with real records that contain non-ASCII text (ë, ç), numbers and nested arrays.
- Is version numbering 1-based, and does `getChecksum(1)` return the first version?
- Which `@context` / TAR Profile to use for a product passport.

## Stack

TypeScript everywhere, kept simple:

- pnpm workspace:
  - `apps/api`: Node with Fastify, Drizzle ORM with SQLite (better-sqlite3). **Port 3000**, because the Registry already uses 8080.
  - `apps/web`: React, Vite, TypeScript. Producer screens and the public passport page. Port 5173.
  - `packages/shared`: passport types, API contract types, and `verifyPassportVersion()` (JCS, SHA-256, compare). Used by the web app and the tests.
- viem to read the TAR contract, `qrcode` for QR codes, zod for input validation, vitest for tests.
- `infra/registry/docker-compose.yml`: Registry and local chain, copied from the Registry README.

SQLite keeps "how to run it" short: start the Registry, `pnpm i`, `pnpm dev`.

## Repo layout

```
apps/api/        Fastify API, Registry client, sequential queue, DB
apps/web/        React app: /producer/* and /p/:id
packages/shared/ passport types, API types, verification logic
infra/registry/  Registry docker-compose (local chain or testnet)
scripts/         spike.ts, seed.ts, tamper.ts
docs/            registry-notes.md, report notes, screenshots
```

## Data model

- `producers`: id, name, village, municipality, product types, public contact (Instagram handle). No private phone numbers.
- `passports`: id (short and URL-safe, used in the QR link `/p/<id>`), producerId, productName, category, batchCode, tarId, chainId, contractAddress, currentVersion, createdAt.
- `passport_versions`: passportId, version, data (the exact JSON that was registered, stored as text), registryChecksum, changeNote, createdAt.

Store the registered JSON exactly as registered, because the public page hashes it. `scripts/tamper.ts` edits a stored version (for example the origin village) to demonstrate that the page detects it.

## Passport JSON (draft: adjust to the TAR Profile found in the spike)

Every update sends the full record with PUT, not a diff.

```json
{
  "@context": "<TAR Profile for the passport, see spike>",
  "type": "ProductPassport",
  "passportId": "mk-7f3k2",
  "product": { "name": "Mjaltë bliri", "category": "honey", "description": "Linden honey" },
  "batch": { "code": "2026-09-A", "productionDate": "2026-09-14", "quantity": 120, "unit": "jar 450 g" },
  "producer": { "name": "...", "village": "...", "municipality": "...", "country": "XK", "instagram": "@..." },
  "composition": [ { "name": "Linden honey", "share": "100%", "origin": "..." } ],
  "certificates": [ { "name": "...", "issuer": "...", "number": "...", "issuedOn": "2026-06-01", "validUntil": "2027-06-01" } ],
  "issuedAt": "2026-12-12T10:00:00Z"
}
```

## API contract (shared by Dion and Shpat: change only by agreement)

Producer side (no auth in the PoC; the UI picks a demo producer):

- `GET  /api/producers`
- `POST /api/passports` → registers TAR version 1 → `{ id, tarId, version }`
- `GET  /api/passports?producerId=` → list
- `GET  /api/passports/:id` → passport with all versions
- `POST /api/passports/:id/versions` with `{ data, changeNote }` → PUT to the Registry → `{ version }`

Public:

- `GET /api/public/passports/:id` → `{ id, tarId, chainId, contractAddress, versions: [{ version, data, changeNote, createdAt }] }`

The public page decides whether a version is verified. It reads the chain through its own configured RPC (`VITE_RPC_URL` per chain id), never through our API.

## Pages

Producer (`/producer`):
- List of batches; "New batch" form.
- Batch detail: QR code (downloadable PNG for the label), version history, "Add certificate / update" (creates a new version), link to the public page.

Public (`/p/:id`), mobile-first:
- Product, batch, producer, origin, composition, certificates.
- Status per version: ✓ Verified (hash matches the on-chain checksum), ✗ Does not match the on-chain record, or ⚠ Could not reach the chain.
- Version history (v1 created, v2 certificate added, ...).
- "How this was checked": TAR id, contract address, version, computed hash vs on-chain checksum, explorer link when on the testnet.

Phone demo: the phone must reach both the web app and the chain RPC. Locally, run Vite with `--host`, use the laptop's LAN IP in `PUBLIC_BASE_URL` (used in QR links), and make sure the local chain RPC is reachable from the phone (CORS included). On the Shadownet testnet the page can use the public RPC instead.

## Build order

1. **Spike (gates everything else).** `scripts/spike.ts`: create a TAR, read it back, update it, read versions 1 and 2, compute JCS + SHA-256 locally, read `getChecksum(n)` from the chain with viem, assert they match. Write the findings into `docs/registry-notes.md`.
2. **Skeleton and contract.** Workspace, shared types, API routes returning mock data that matches the contract, web routes. Push, so the public page can be built in parallel.
3. **API.** Registry client, sequential queue, database, real endpoints, `scripts/seed.ts`.
4. **Producer UI and QR codes.**
5. **Public page and verification** (Shpat).
6. **Integration.** Full flow end to end; `scripts/tamper.ts`; vitest tests showing verification passes for untouched data and fails for tampered data.
7. **Testnet (if time) and README.**

## Definition of done (this is also the demo video)

1. A producer creates a batch passport → TAR registered → QR code shown.
2. A phone scans the QR code → public page → ✓ Verified, with history.
3. `pnpm tamper <passportId>` → the page shows ✗ and which version failed.
4. The producer adds a certificate → version 2 → the page shows both versions, both verified.
5. A fresh clone runs by following the README.

## Out of scope

Auth and login, Porosia integration, payments, scan counters, multi-language UI, production deployment, mobile app. Only if there is time left on Saturday: hash uploaded certificate PDFs into the passport.

## Team

- **Dion:** repo, spike, API, Registry client and queue, producer UI, QR codes, seed data, testnet switch, README.
- **Shpat:** public page, verification (`packages/shared` verify logic and the viem chain read), tamper script, verification tests.

Work on branches (`dion/*`, `shpat/*`) and merge to `main` through pull requests. `main` must always run.

## Commands (update as they are created)

- `docker compose -f infra/registry/docker-compose.yml up -d`
- `pnpm i && pnpm dev` (API on :3000, web on :5173)
- `pnpm seed`
- `pnpm tamper <passportId>`
- `pnpm test`

## Conventions

- TypeScript strict mode. Validate API input with zod.
- Small commits with clear messages. Never commit `.env`.
- If something about the Registry is unclear, note it in `docs/registry-notes.md` and ask instead of guessing.
