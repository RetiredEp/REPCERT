# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

REPCERT is an Express + EJS prototype for issuing and verifying academic certificates. A certificate passes through three stores, and the IDs that link them matter:

- **IPFS (Pinata)**: the uploaded file, identified by its CID (`src/config/ipfs.js`).
- **PostgreSQL**: `submissions` (review requests and their status) and `certificates` (issued records with `tx_hash`). They are joined on `certificate_id`.
- **Ethereum-compatible contract** (`UniversityCertificateManagement`, ABI in `src/blockchain/UniversityCertificateManagement.json`): stores the CID and assigns the certificate ID.

Flow: student submits → file pinned to IPFS, `submissions` row saved as `pending` → admin approves → server signs `issueCertificate(cid)`, decodes the certificate ID from the event log, inserts into `certificates`, marks the submission `approved` → verifier reads `certificates(id)` and `verifyCertificate(id)` straight from the contract (it doesn't compare an uploaded file against the record).

## Commands

```sh
npm ci
npm start                 # node src/index.js on PORT (default 5000)
npx nodemon src/index.js  # auto-reload; nodemon is a devDependency but has no script
```

There are no tests, linter or build step. `npm test` calls `mocha`, which is not installed. There is no schema migration or contract deployment script: the SQL columns are defined only by the queries in `src/models/`, and the contract must already be deployed at `CONTRACT_ADDRESS`. (`project_structure.text` lists an `ethereum/` folder with compile and deploy scripts, but that folder isn't in this repo.)

Run from the repo root: `src/config/db.js` loads `.env` from the current directory, and the other modules load `../../.env` relative to their own location. Required variables (see README): `DATABASE_URL`, `GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET`, `PINATA_API_KEY`/`PINATA_SECRET_API_KEY`, `BLOCKCHAIN_RPC_URL`, `CONTRACT_ADDRESS`, `ADMIN_ACCOUNT`/`ADMIN_PRIVATE_KEY`, plus optional `PORT`, `NODE_ENV=development` and `ADMIN_OVERRIDE_EMAIL`.

## Architecture

The layers are `src/routes/*` → `src/controllers/*` → `src/models/*` (raw `pg` queries through the shared pool in `src/config/db.js`). Views live in `src/views/{admin,student,verifier}`. Flash messages are exposed to every view as `res.locals.flash`.

- **Contract access is duplicated.** `src/blockchain/contractHelper.js` (signing/issuance) and `src/controllers/verifierController.js` (read-only calls) each build their own Web3 instance and contract. Both connect to the RPC endpoint and read the ABI when the module is first required, so a bad RPC URL or ABI fails at startup.
- **Event decoding is fragile.** `issueCertificateOnBlockchain` assumes `receipt.logs[0]` is the issuance event, with `certificateId` indexed (topic 1) and `certificateCID` in the data. It returns `certificateId: null` instead of throwing if decoding fails.
- **Approval isn't atomic.** `approveSubmission` (`src/controllers/adminController.js`) issues `BEGIN`/`COMMIT` through `pool.query`, which can land on different pooled connections, so the SQL "transaction" is not real. The blockchain write can't be rolled back either. Partial failures have to be reconciled by tx hash.
- **Auth is only partly wired.** `src/config/passport.js` defines the Google strategy and the domain checks (`@vitapstudent.ac.in` for students, with the student ID taken from the email's local part after the last `.`; `@vitap.ac.in` for admins, with `ADMIN_OVERRIDE_EMAIL` allowed in development). But `src/index.js` never calls `passport.initialize()`/`passport.session()`. Routes don't check roles or ownership: student pages take `studentId` from the URL or query, and admin routes are open. The session secret is hardcoded in `src/index.js`.
- `src/config/ipfs.js` requires `form-data`, which is not a direct dependency (it is resolved through `axios`). Uploads are always sent with content type `application/pdf`.

Use only synthetic certificates and a test-only signing account (README).
