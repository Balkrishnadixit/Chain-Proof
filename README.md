# Chain-Proof

# Chain Proof

A document should be easy to verify and impossible to silently alter.

ChainProof is a document verification platform that allows organizations and individuals to prove that a document existed at a specific point in time without storing the actual document on a blockchain.

Instead of uploading files on-chain, ChainProof generates a SHA-256 hash of the document and stores only that hash on Ethereum. If the document changes even by a single character, the hash changes and verification fails.

The idea is simple:

* Upload a document
* Generate a cryptographic fingerprint
* Store that fingerprint on Ethereum
* Verify authenticity anytime in the future

This approach keeps documents private while still providing a public and immutable proof of existence.



## Why I Built This

Most document verification systems depend on a central authority.

A university verifies degrees.

A company verifies contracts.

A government verifies certificates.

The problem is that verification often depends on a database controlled by a single organization.

ChainProof takes a different approach.

The blockchain acts as a public source of truth while sensitive document contents remain private.

The goal of this project was to understand:

* Smart contract development
* Cryptographic hashing
* Blockchain transactions
* Document verification systems
* Backend architecture
* Security and data integrity

Rather than starting with tools and frameworks, I started with a first-principles question:

> How can someone prove a document is authentic without exposing the document itself?

The answer led to ChainProof.



## How It Works

### Registration

1. User uploads a document
2. Backend generates a SHA-256 hash
3. Hash is registered on Ethereum Sepolia
4. Transaction hash is returned
5. Metadata is stored in PostgreSQL

The original file is never written to the blockchain.



### Verification

1. User uploads a document
2. System generates a new SHA-256 hash
3. Blockchain is queried for that hash
4. If the hash exists, the document is authentic
5. Ownership and timestamp information are displayed

Even a one-character modification produces a different hash and fails verification.


## Example

Suppose a university issues a degree certificate.

The certificate hash is stored on-chain.

Years later an employer receives a copy of that certificate.

The employer uploads the document to ChainProof.

If the generated hash matches the blockchain record:

✓ Certificate is authentic

If it does not match:

✗ Certificate was modified or never registered

No phone calls.
No manual verification.
No trusted intermediary.



## Features

### Authentication

* JWT Authentication
* Secure password hashing
* Protected APIs

### Document Registration

* Upload documents
* SHA-256 hashing
* Blockchain registration
* Transaction proof generation

### Verification

* Authenticity verification
* Ownership lookup
* Registration timestamp lookup
* Blockchain proof display

### Dashboard

* Registered documents
* Verification history
* Transaction records

### Organization Support

* Verified organizations
* Degree verification
* Contract verification
* Certificate issuance

### Public Verification

* Public verification URLs
* QR-code based verification
* No login required


## Tech Stack

### Frontend

* Next.js
* TypeScript
* Tailwind CSS

### Backend

* Node.js
* Express
* JWT Authentication

### Blockchain

* Solidity
* Hardhat
* Ethereum Sepolia

### Database

* PostgreSQL



## Project Structure

```text
chainproof/

frontend/
backend/
contracts/
docs/
docker/

README.md
```



## Smart Contract Responsibilities

The smart contract stores:

* Document hash
* Owner address
* Registration timestamp

The smart contract never stores:

* PDF files
* Degree certificates
* Contracts
* Images
* Personal information

Only cryptographic proofs are stored on-chain.



## Security Decisions

### Store Hashes, Not Documents

Documents may contain sensitive information.

Hashes provide proof without exposing data.

### Prevent Duplicate Registration

A document hash can only be registered once.

This prevents ownership conflicts and duplicate records.

### Immutable Proof

Once registered, the record cannot be modified.

The blockchain becomes the source of truth.

### Auditability

Every registration creates an Ethereum transaction.

Every verification can be traced back to that transaction.



## Future Improvements

* Multi-signature approvals
* Organization onboarding
* IPFS support
* Batch certificate issuance
* QR code verification
* Role-based permissions
* Email notifications
* Certificate templates
* Gas optimization
* Smart contract upgradeability



## Running Locally

### Clone Repository

```bash
git clone <repo-url>
cd chainproof
```

### Install Dependencies

```bash
npm install
```

### Start PostgreSQL

```bash
docker compose up -d postgres
```

### Run Backend

```bash
cd backend
npm run dev
```

### Run Frontend

```bash
cd frontend
npm run dev
```

### Deploy Smart Contract

```bash
cd contracts
npx hardhat run scripts/deploy.ts --network sepolia
```


## What This Project Demonstrates

This project demonstrates practical understanding of:

* Blockchain fundamentals
* Ethereum smart contracts
* Cryptographic hashing
* Secure backend development
* REST API design
* Database modeling
* Authentication systems
* Transaction verification
* Real-world document workflows

The focus of ChainProof is not storing files on a blockchain.

The focus is using cryptography and immutable records to prove authenticity while keeping documents private.
