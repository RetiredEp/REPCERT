# REPCERT

REPCERT is a senior design project for issuing and verifying academic certificates. A student submits a document, a university administrator reviews it, and a verifier looks up an issued certificate by ID. The system keeps three records with different purposes:

| Storage | What it holds |
| --- | --- |
| IPFS via Pinata | The uploaded certificate file, identified by its content identifier (CID) |
| PostgreSQL | Student submissions, review status, certificate IDs and issuance transaction hashes |
| Ethereum-compatible contract | The certificate CID and the contract's validity record |

## Follow a certificate

1. The student form collects a name, student ID, course and certificate file. Express uploads the file to Pinata and saves a pending submission.
2. An administrator can reject the request or approve issuance. On approval the server signs an `issueCertificate` transaction and reads the issued ID from the event log.
3. The verifier page accepts a certificate ID. It reads `certificates(id)` and `verifyCertificate(id)` from the configured contract and displays the result. This checks the on-chain record. The verifier form does not compare a newly uploaded document against that record.

## Configure a development instance

### What connects the three records

The CID identifies the file. The submission ID identifies one review request in PostgreSQL. The certificate ID is assigned by the contract and decoded from the issuance event. After approval, the server stores the transaction hash and certificate ID, then associates that ID with the submission. The student's approved list joins the two SQL tables by certificate ID. The verifier takes the same ID and reads the contract directly. [Approval controller](src/controllers/adminController.js) · [Student queries](src/models/submissionModel.js) · [Verifier lookup](src/controllers/verifierController.js)

### Prerequisites

Use Node.js with npm, PostgreSQL, Google OAuth credentials, Pinata credentials and a test-chain contract compatible with the [included ABI](src/blockchain/UniversityCertificateManagement.json). Use synthetic certificates and a fresh test-only signing account.

The default branch includes the compiled contract artifact. A fresh installation also needs a compatible deployed contract and a database schema. The queries in [the models](src/models) specify the expected columns for `submissions` and `certificates`. The branch has no schema migration or contract deployment script.

Set these variables in a private root `.env`:

| Variables | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google OAuth web client. Register the callback at `http://localhost:5000/auth/google/callback` for local use. |
| `PINATA_API_KEY`, `PINATA_SECRET_API_KEY` | Pinata upload credentials |
| `BLOCKCHAIN_RPC_URL`, `CONTRACT_ADDRESS` | RPC endpoint and matching contract on that network |
| `ADMIN_ACCOUNT`, `ADMIN_PRIVATE_KEY` | Matching test account and signing key authorized to issue certificates |
| `PORT` | Optional HTTP port, default 5000 |

From the repository root:

```sh
npm ci
npm start
```

Open `http://localhost:5000`. The OAuth callback distinguishes university student and staff email domains. `NODE_ENV=development` also enables the optional `ADMIN_OVERRIDE_EMAIL` for local work.

## Implementation notes

[Routes](src/routes) connect the EJS screens to [controllers](src/controllers). [Contract integration](src/blockchain/contractHelper.js) handles signing and event decoding. Approval spans both a blockchain transaction and SQL writes, so recovery after a partial failure needs reconciliation by transaction hash.

Keep this prototype local until role and ownership checks guard the routes, Passport session middleware is wired into the entry point, the session secret is externalized and upload limits are enforced. Use a fresh issuer identity for any deployment.
