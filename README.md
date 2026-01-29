# task6-EL-

## 🛠 Tools Used
* **Primary:** OpenSSL (v3.x or higher)
* **Environment:** Linux/macOS Terminal or Windows PowerShell

---

## 🔐 Core Concepts & Commands

### 1. Symmetric Encryption (AES-256-CBC)
Symmetric encryption uses a single secret key for both encryption and decryption.


* **Encrypt:**
    ```bash
    openssl enc -aes-256-cbc -salt -pbkdf2 -in plaintext.txt -out encrypted.enc
    ```
* **Decrypt:**
    ```bash
    openssl enc -aes-256-cbc -d -pbkdf2 -in encrypted.enc -out decrypted.txt
    ```

### 2. Asymmetric Encryption (RSA)
Uses a Public/Private key pair. The public key is shared, while the private key remains confidential.


* **Generate Private Key:**
    ```bash
    openssl genrsa -out private_key.pem 2048
    ```
* **Extract Public Key:**
    ```bash
    openssl rsa -in private_key.pem -pubout -out public_key.pem
    ```

### 3. Hashing and Integrity (SHA-256)
Hashing creates a fixed-length "fingerprint" of a file to ensure it hasn't been modified.
* **Generate Hash:**
    ```bash
    openssl dgst -sha256 file.txt
    ```

### 4. Digital Signatures
Ensures the authenticity of a sender and the integrity of the message.
* **Sign a file:**
    ```bash
    openssl dgst -sha256 -sign private_key.pem -out signature.sig message.txt
    ```
* **Verify the signature:**
    ```bash
    openssl dgst -sha256 -verify public_key.pem -signature signature.sig message.txt
    ```

---

## 📊 Summary Comparison

| Feature | Symmetric (AES) | Asymmetric (RSA) |
| :--- | :--- | :--- |
| **Speed** | Very Fast | Slow |
| **Key Management** | Single Shared Key | Public/Private Key Pair |
| **Use Case** | Large Data Encryption | Key Exchange & Signatures |

## 📝 Observations
* **Salting:** Crucial for symmetric encryption to prevent dictionary attacks.
* **Key Length:** Used 2048-bit RSA and 256-bit AES for modern security standards.
* **Verification:** Digital signatures fail if even a single character in the original message is altered.

## 🏁 Final Outcome
Attained a strong fundamental understanding of how data is secured in transit and at rest using industry-standard tools.
