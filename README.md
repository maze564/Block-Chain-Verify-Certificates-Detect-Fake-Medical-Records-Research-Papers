# Block-Chain-Verify-Certificates-Detect-Fake-Medical-Records-Research-Papers

<h1 align="center">
CertVerify 💯
</h1>

<h3 align="center">
Blockchain-Inspired Certificate Verification Platform
</h3>

<p align="center">
<b> "Detect Certificate, Medical Records, Research Papers Tampering Using SHA-256 Cryptographic Hashing & Immutable Blockchain Verification Records" </b>
</p>

---

<h1 align="center">
🤔 The Problem
</h1>

i. In today's digital world, certificates are frequently shared as PDF documents.

ii. Unfortunately, digital documents can be:

• Modified after issuance

• Duplicated without authorization

• Forged and distributed as genuine certificates

• Difficult to verify manually

iii. As a result, employers, universities, and organizations often struggle to determine whether a certificate is authentic or has been tampered with.

iv. Even changing a single character, image, or date inside a PDF creates a completely different digital fingerprint, making traditional verification methods unreliable.

v. Without a secure verification mechanism, trust in digital certificates becomes a serious challenge.

---

<h1 align="center">
💡 The Solution
</h1>

<b> I. CertVerify addresses this problem by combining cryptographic hashing with a blockchain-inspired verification ledger.</b>

<b>II.  Instead of trusting the document itself, the system verifies the document's unique cryptographic fingerprint. </b>

### III. How It Works

1. Every uploaded certificate generates a unique SHA-256 hash.

2. The generated hash acts as the certificate's digital fingerprint.

3. A blockchain-inspired record is created and linked to previous records.

4. Certificate metadata and verification information are securely stored.

5. During verification, a new SHA-256 hash is generated from the uploaded file.

6. The newly generated hash is compared with the original stored hash.

### IV. Verification Result

#### ✔ Authentic Certificate

"The generated hash matches the stored hash."

This confirms that:

• The certificate is original.

• No modifications have been made.

• The document integrity remains intact.

#### ❌ Tampered Certificate

"The generated hash does not match the stored hash."

This indicates that:

• The certificate has been modified.

• The document is no longer identical to the original version.

• The integrity of the certificate has been compromised.

---

<h1 align="center">
 Key Objectives 🎯
</h1>

• Detect certificate tampering instantly.

• Eliminate manual verification processes.

• Ensure document integrity using SHA-256 hashing.

• Maintain immutable verification records.

• Provide fast and secure certificate validation.

• Demonstrate practical blockchain-inspired verification concepts.

• Deliver a cloud-hosted verification platform accessible from anywhere.

---

<h1 align="center">
1. Data Registration Workflow.
</h1>

```mermaid
flowchart TD

A[User Uploads Certificate]
--> B[React Frontend]

B --> C[Spring Boot Upload API]

C --> D[Read File Contents]

D --> E[Generate SHA-256 Fingerprint]

E --> F[Create Blockchain Record]

F --> G[Store Certificate Metadata]

G --> H[(PostgreSQL Database)]

H --> I[Certificate Successfully Registered]
```
---

<h1 align="center">
2. Data Verification Workflow.
</h1>

```mermaid
flowchart TD

A[User Uploads Certificate For Verification]
--> B[React Frontend]

B --> C[Spring Boot Verification API]

C --> D[Generate SHA-256 Fingerprint]

D --> E[Retrieve Stored Fingerprint]

E --> F{Hashes Match?}

F -->|Yes| G[Certificate Is Authentic]

F -->|No| H[Certificate Has Been Modified]
```

---
<h1 align="center">
 3. Production Architecture.
</h1>

```mermaid
flowchart LR

User[User Browser]

subgraph Frontend
Vercel[React + Vite<br/>Hosted on Vercel]
end

subgraph AWS_Experience
EC2[AWS EC2<br/>Spring Boot]
RDS[(AWS RDS PostgreSQL)]
EC2 --> RDS
end

subgraph Public_Demo
RenderAPI[Spring Boot API<br/>Render]
RenderDB[(PostgreSQL<br/>Render)]
RenderAPI --> RenderDB
end

User --> Vercel

Vercel -. AWS Deployment Journey .-> EC2

Vercel --> RenderAPI
```

---
<h1 align="center">
 4. Architecture Request & Response
</h1>

```mermaid
flowchart LR

User[Client]

subgraph AWS_Cloud

EC2[AWS EC2 Instance]

subgraph Spring_Boot_Application

Controller[REST Controllers]

Service[Business Logic]

Blockchain[Blockchain Layer]

JPA[JPA Repository]

end

RDS[(AWS RDS PostgreSQL)]

end

User -->|HTTP Requests| EC2

EC2 --> Controller

Controller --> Service

Service --> Blockchain

Blockchain --> JPA

JPA --> RDS

RDS --> JPA

JPA --> Blockchain

Blockchain --> Service

Service --> Controller

Controller -->|JSON Response| User
```

---
<h1 align="center">
  Application Walkthrough 
</h1>

<h1 align="center"> 1. Home Interface</h1>

The landing page introduces the platform and provides access to certificate registration, verification, and blockchain records.

<img width="1582" height="1001" alt="Home Page" src="https://github.com/user-attachments/assets/5f311ee6-b77c-4e04-b4a8-1882c0608020" />

<br>

<img width="1564" height="1011" alt="Features Section" src="https://github.com/user-attachments/assets/e8871023-4854-4505-9bdc-5194842aadb9" />

---

<h1 align="center">
 2. Admin Authentication
</h1>

To prevent unauthorized certificate registration, the upload portal is protected by an admin authentication layer.

<img width="1584" height="888" alt="Admin Login" src="https://github.com/user-attachments/assets/e4924065-dd4c-408d-a528-b15a5047ed21" />

---

<h1 align="center">
 3. Data Registration
</h1>

Administrators can upload certificates by providing:

- Certificate File
- Owner Name
- Email Address

During registration:

- SHA-256 fingerprint is generated
- Blockchain record is created
- Certificate metadata is stored
- Verification data is persisted

<img width="1655" height="934" alt="Certificate Upload Form" src="https://github.com/user-attachments/assets/0be4f924-76d0-4d23-b5b4-cd690836d220" />

<br>

<img width="1742" height="830" alt="Certificate Uploaded Successfully" src="https://github.com/user-attachments/assets/597ca6ac-e6cc-4449-ab5e-40feed566e29" />

---

<h1 align="center">
 4. Data Verification

</h1>

Users can upload an existing certificate to verify its authenticity.

The system:

1. Generates a new SHA-256 fingerprint
2. Retrieves the original stored fingerprint
3. Compares both values
4. Returns the verification result

<img width="1670" height="1006" alt="Certificate Verification" src="https://github.com/user-attachments/assets/8d7b3a01-11e2-4f0d-a89d-b1b6aa8b4dc1" />

---

<h1 align="center">
 Blockchain Ledger
</h1>

Every uploaded certificate generates a blockchain-inspired record.

Each block contains:

- Block Index
- Certificate Hash
- Previous Hash
- Timestamp
- Current Hash

This creates a tamper-evident verification chain.

<img width="1631" height="1013" alt="Screenshot 2026-05-29 162121" src="https://github.com/user-attachments/assets/ce29c839-fc88-406c-9a3b-9a4738f30b16" />

---

## Conclusion

In a world where digital documents can be easily copied, edited, and forged, trust becomes a challenge.

CertVerify addresses this challenge by providing a secure verification mechanism based on cryptographic hashing and blockchain-inspired integrity checks. A single modification to a document is enough to trigger detection, ensuring that authenticity can be verified with confidence.

This project reflects the complete software development journey—from problem identification and system design to cloud deployment and production readiness—demonstrating how technology can be used to build trust in digital information.

