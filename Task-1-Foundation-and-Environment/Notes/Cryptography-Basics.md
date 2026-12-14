# Cryptography Basics

**ApexPlanet Cybersecurity Internship – Task 1**  
**Topic:** Introduction to Cryptography and Data Protection

## 1. Introduction to Cryptography

Cryptography is the technique of protecting information by converting readable data into an unreadable format to prevent unauthorized access.

It helps maintain the confidentiality, integrity, and authenticity of information during storage and communication.

### Important Terms

- **Plaintext:** Original readable information.
- **Ciphertext:** Encrypted, unreadable information.
- **Encryption:** The process of converting plaintext into ciphertext.
- **Decryption:** The process of converting ciphertext back into plaintext.
- **Key:** A value used by a cryptographic algorithm to encrypt or decrypt data.

## 2. Types of Encryption

There are two major types of encryption: Symmetric Encryption and Asymmetric Encryption.

### 2.1 Symmetric Encryption

Symmetric encryption uses the same secret key for both encryption and decryption.

**How it works:**
1. The sender encrypts the original message using a secret key.
2. The encrypted message is sent to the receiver.
3. The receiver uses the same secret key to decrypt the message.

**Examples:**
- AES (Advanced Encryption Standard)
- DES (Data Encryption Standard)

**Advantages:**
- Fast encryption and decryption.
- Suitable for protecting large amounts of data.

**Disadvantages:**
- The secret key must be shared securely.
- If the key is stolen, the protected data may be exposed.

### 2.2 Asymmetric Encryption

Asymmetric encryption uses two mathematically related keys:

- **Public Key:** Can be shared with others.
- **Private Key:** Must be kept secret by its owner.

**How it works:**
1. The sender encrypts data using the receiver's public key.
2. The encrypted data is sent to the receiver.
3. The receiver decrypts it using their private key.

**Examples:**
- RSA
- ECC (Elliptic Curve Cryptography)

**Advantages:**
- Helps solve the problem of securely sharing encryption keys.
- Supports digital signatures and authentication.

**Disadvantages:**
- Generally slower than symmetric encryption.
- Requires more computational resources.

### Symmetric vs Asymmetric Encryption

| Feature | Symmetric Encryption | Asymmetric Encryption |
|---|---|---|
| Keys used | One shared secret key | Public and private key pair |
| Speed | Faster | Generally slower |
| Key sharing | Secret key must be shared securely | Public key can be shared openly |
| Examples | AES, DES | RSA, ECC |
| Common use | File and data encryption | Key exchange and digital signatures |

## 3. Hashing: MD5 and SHA-256

Hashing is a process that converts input data into a fixed-length value called a hash or message digest.

Unlike encryption, hashing is designed to be one-way. It is not intended to be reversed to recover the original data.

### 3.1 MD5

MD5 (Message Digest Algorithm 5) generates a 128-bit hash value, usually represented by 32 hexadecimal characters.

**Example:**

```bash
echo -n "Hello" | md5sum
```

**Uses:**
- Historical file integrity checks.
- Identifying duplicate files.

**Limitation:** MD5 has known collision vulnerabilities and is not suitable for security-sensitive integrity verification or password storage.

### 3.2 SHA-256

SHA-256 (Secure Hash Algorithm 256-bit) generates a 256-bit hash value, represented by 64 hexadecimal characters.

**Example:**

```bash
echo -n "Hello" | sha256sum
```

**Uses:**
- File integrity verification.
- Digital signatures.
- Security-related data verification.

**Advantage:** SHA-256 is significantly more secure against collision attacks than MD5 and is widely used for integrity verification.

### MD5 vs SHA-256

| Feature | MD5 | SHA-256 |
|---|---|---|
| Hash length | 128 bits | 256 bits |
| Hexadecimal length | 32 characters | 64 characters |
| Security | Weak; collision attacks are practical | Stronger; widely used |
| Recommended for security? | No | Yes, for suitable integrity applications |

**Important:** Hashing is not encryption. Passwords should be stored using dedicated password-hashing algorithms such as Argon2id, bcrypt, or scrypt, rather than plain MD5 or SHA-256.

## 4. Digital Certificates

A digital certificate is an electronic document that helps verify the identity of a website, server, or organization.

It connects an identity with a public key and is generally issued and digitally signed by a trusted Certificate Authority (CA).

### Main Components

- Subject: The identity of the certificate owner.
- Public Key: The public key associated with the owner.
- Issuer: The Certificate Authority that issued the certificate.
- Validity Period: The period during which the certificate is valid.
- Digital Signature: Helps verify that the certificate was issued by the trusted authority and has not been modified.

### Importance of Digital Certificates

- Verify website and server identities.
- Help prevent impersonation.
- Support secure HTTPS communication.
- Establish trust between communicating systems.

**Example:** When visiting an HTTPS website, the browser checks its digital certificate to help verify the server's identity.

## 5. SSL and TLS

SSL (Secure Sockets Layer) and TLS (Transport Layer Security) are cryptographic protocols designed to protect communication over networks.

TLS is the modern replacement for SSL. Older SSL versions are deprecated and should not be used.

### How TLS Works

1. A client connects to a server.
2. The server presents its digital certificate.
3. The client verifies the certificate.
4. The client and server establish shared session keys through a secure handshake.
5. They use symmetric encryption to protect the communication.

### Importance of TLS

- Encrypts data during transmission.
- Helps authenticate servers.
- Protects data integrity.
- Reduces the risk of eavesdropping and tampering.

**Example:** HTTPS uses HTTP over TLS to protect communication between a browser and a web server.

## 6. Introduction to OpenSSL

OpenSSL is an open-source toolkit used for cryptographic operations, certificate management, and secure communication.

It supports encryption, decryption, hashing, key generation, and certificate inspection.

### Useful OpenSSL Commands

**1. Check OpenSSL Version**

```bash
openssl version
```

Displays the installed OpenSSL version.

**2. Generate a Random Secret Key**

```bash
openssl rand -hex 16
```

Generates 16 random bytes represented as hexadecimal text.

**3. Generate an SHA-256 Hash**

```bash
echo -n "Hello" | openssl dgst -sha256
```

Calculates the SHA-256 hash of the input.

**4. Encrypt a File Using AES-256-CBC**

```bash
openssl enc -aes-256-cbc -salt -pbkdf2 -in plaintext.txt -out encrypted.txt
```

Encrypts a file using AES-256-CBC and prompts for a password.

**5. Decrypt the Encrypted File**

```bash
openssl enc -aes-256-cbc -d -pbkdf2 -in encrypted.txt -out decrypted.txt
```

Decrypts the encrypted file using the same password.

**Note:** Keep encryption passwords secure. Do not share or commit secret keys and passwords to GitHub.

## 7. Applications of Cryptography in Cybersecurity

Cryptography is widely used in cybersecurity for:

- Protecting sensitive files and information.
- Securing online banking and web communication.
- Verifying file integrity.
- Authenticating websites and servers.
- Protecting data during transmission.
- Supporting secure authentication and digital signatures.

## 8. Key Differences: Encryption, Hashing and Encoding

| Feature | Encryption | Hashing | Encoding |
|---|---|---|---|
| Purpose | Protect confidentiality | Verify integrity | Represent data in another format |
| Reversible? | Yes, with the correct key | Designed to be one-way | Yes |
| Uses a secret key? | Usually yes, depending on the method | No | No |
| Example | AES | SHA-256 | Base64 |

## Conclusion

Cryptography is an essential part of cybersecurity. Symmetric and asymmetric encryption protect sensitive information, hashing helps verify data integrity, digital certificates support authentication, and TLS secures network communication.

OpenSSL provides practical tools to perform cryptographic operations such as hashing, encryption, and decryption.
