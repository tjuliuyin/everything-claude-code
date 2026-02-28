---
name: weak-password-detection
description: Use this skill when reviewing code that handles passwords, hashing, or cryptographic operations. Detects weak/broken algorithms (MD5, SHA-1, DES, RC4, etc.) and provides concrete fix recommendations with secure alternatives (bcrypt, Argon2, scrypt, PBKDF2).
---

# Weak Password Algorithm Detection Skill

This skill identifies insecure cryptographic algorithms used for password storage or hashing and provides actionable remediation guidance.

## When to Activate

- Reviewing authentication or password storage code
- Auditing code that calls hashing libraries (`hashlib`, `crypto`, `MessageDigest`, etc.)
- Seeing any of these identifiers: `md5`, `sha1`, `sha-1`, `des`, `rc4`, `base64`, `crypt`
- Code review before production deployment involving user credentials
- Security audits of legacy systems migrating to modern standards

---

## Forbidden Algorithms

| Algorithm | Why It's Broken | CVSS Impact |
|-----------|----------------|-------------|
| **MD5** | Collision attacks demonstrated; rainbow tables widely available | Critical |
| **SHA-1** | Cryptographically broken (SHAttered attack, 2017) | High |
| **DES / 3DES** | Short key length (56-bit effective); 3DES deprecated by NIST 2023 | High |
| **RC4** | Multiple biases; prohibited by RFC 7465 | High |
| **Base64** | Encoding only — provides zero security | Critical |
| **Plain SHA-256/512 (unsalted)** | Fast hashing enables GPU brute-force; no work factor | Medium |
| **CRC32** | Checksum, not a cryptographic hash | Critical |

---

## Detection Patterns

Use these patterns when scanning codebases:

```bash
# Generic scan across languages
grep -rni \
  -e "md5\|sha1\|sha-1\|des\b\|3des\|rc4\|crc32\|base64.*password" \
  --include="*.py" --include="*.js" --include="*.ts" \
  --include="*.java" --include="*.go" --include="*.rb" \
  --include="*.php" --include="*.cs" .
```

---

## Language-Specific Examples

### Python

#### ❌ NEVER Do This

```python
import hashlib
import base64

# MD5 — broken, no salt, rainbow-table vulnerable
def store_password(password: str) -> str:
    return hashlib.md5(password.encode()).hexdigest()

# SHA-1 — cryptographically broken
def hash_password(password: str) -> str:
    return hashlib.sha1(password.encode()).hexdigest()

# Base64 — not encryption at all
def encode_password(password: str) -> str:
    return base64.b64encode(password.encode()).decode()

# Unsalted SHA-256 — fast hash, no work factor
def quick_hash(password: str) -> str:
    return hashlib.sha256(password.encode()).hexdigest()
```

#### ✅ ALWAYS Do This

```python
import bcrypt
# or: from passlib.hash import argon2, scrypt

# bcrypt — adaptive, automatically salted
def store_password(password: str) -> bytes:
    return bcrypt.hashpw(password.encode(), bcrypt.gensalt(rounds=12))

def verify_password(password: str, hashed: bytes) -> bool:
    return bcrypt.checkpw(password.encode(), hashed)

# Argon2 (argon2-cffi) — winner of Password Hashing Competition
from argon2 import PasswordHasher

ph = PasswordHasher(
    time_cost=3,       # Iterations
    memory_cost=65536, # 64 MB
    parallelism=4,
)

def store_password_argon2(password: str) -> str:
    return ph.hash(password)

def verify_password_argon2(hashed: str, password: str) -> bool:
    return ph.verify(hashed, password)

# PBKDF2 (stdlib, no extra dependency)
import hashlib, os

def store_password_pbkdf2(password: str) -> str:
    salt = os.urandom(32)
    key = hashlib.pbkdf2_hmac(
        "sha256",
        password.encode(),
        salt,
        iterations=600_000,   # NIST SP 800-132 recommendation for 2023+
    )
    return salt.hex() + ":" + key.hex()
```

---

### JavaScript / TypeScript (Node.js)

#### ❌ NEVER Do This

```typescript
import crypto from "crypto";

// MD5 — broken
const hash = crypto.createHash("md5").update(password).digest("hex");

// SHA-1 — broken
const hash = crypto.createHash("sha1").update(password).digest("hex");

// Base64 — no security
const encoded = Buffer.from(password).toString("base64");
```

#### ✅ ALWAYS Do This

```typescript
import bcrypt from "bcrypt";

const SALT_ROUNDS = 12; // Increase over time as hardware gets faster

// Store
async function hashPassword(password: string): Promise<string> {
  return bcrypt.hash(password, SALT_ROUNDS);
}

// Verify
async function verifyPassword(password: string, hash: string): Promise<boolean> {
  return bcrypt.compare(password, hash);
}

// Argon2 alternative (argon2 package)
import argon2 from "argon2";

async function hashPasswordArgon2(password: string): Promise<string> {
  return argon2.hash(password, {
    type: argon2.argon2id,
    memoryCost: 65536, // 64 MB
    timeCost: 3,
    parallelism: 4,
  });
}

async function verifyArgon2(hash: string, password: string): Promise<boolean> {
  return argon2.verify(hash, password);
}
```

---

### Java

#### ❌ NEVER Do This

```java
import java.security.MessageDigest;

// MD5 — broken
MessageDigest md = MessageDigest.getInstance("MD5");
byte[] hash = md.digest(password.getBytes(StandardCharsets.UTF_8));

// SHA-1 — broken
MessageDigest sha1 = MessageDigest.getInstance("SHA-1");
byte[] hash = sha1.digest(password.getBytes(StandardCharsets.UTF_8));

// DES — deprecated, 56-bit key
SecretKey key = KeyGenerator.getInstance("DES").generateKey();
```

#### ✅ ALWAYS Do This

```java
// BCrypt via Spring Security
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;

BCryptPasswordEncoder encoder = new BCryptPasswordEncoder(12); // strength = log2(rounds)
String hashed = encoder.encode(rawPassword);
boolean matches = encoder.matches(rawPassword, hashed);

// Argon2 via Spring Security (preferred)
import org.springframework.security.crypto.argon2.Argon2PasswordEncoder;

Argon2PasswordEncoder encoder = new Argon2PasswordEncoder(
    16,    // salt length
    32,    // hash length
    1,     // parallelism
    65536, // memory (KB)
    3      // iterations
);
String hashed = encoder.encode(rawPassword);

// PBKDF2 via Spring Security
import org.springframework.security.crypto.password.Pbkdf2PasswordEncoder;

Pbkdf2PasswordEncoder encoder = new Pbkdf2PasswordEncoder(
    "secret",   // pepper (optional)
    16,         // salt length
    600000,     // iterations
    Pbkdf2PasswordEncoder.SecretKeyFactoryAlgorithm.PBKDF2WithHmacSHA256
);
```

---

### Go

#### ❌ NEVER Do This

```go
import "crypto/md5"
import "crypto/sha1"

// MD5 — broken
hash := md5.Sum([]byte(password))

// SHA-1 — broken
sha := sha1.Sum([]byte(password))
```

#### ✅ ALWAYS Do This

```go
import "golang.org/x/crypto/bcrypt"

// bcrypt
func HashPassword(password string) (string, error) {
    bytes, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost) // cost=10, use 12+ for auth
    return string(bytes), err
}

func CheckPassword(password, hash string) bool {
    return bcrypt.CompareHashAndPassword([]byte(hash), []byte(password)) == nil
}

// Argon2id (golang.org/x/crypto/argon2)
import "golang.org/x/crypto/argon2"
import "crypto/rand"

func HashPasswordArgon2(password string) ([]byte, []byte, error) {
    salt := make([]byte, 16)
    if _, err := rand.Read(salt); err != nil {
        return nil, nil, err
    }
    hash := argon2.IDKey([]byte(password), salt, 3, 64*1024, 4, 32)
    return hash, salt, nil
}
```

---

### PHP

#### ❌ NEVER Do This

```php
// MD5 — broken
$hash = md5($password);

// SHA1 — broken
$hash = sha1($password);

// Base64 — not hashing
$encoded = base64_encode($password);
```

#### ✅ ALWAYS Do This

```php
// password_hash uses bcrypt (or Argon2 with PASSWORD_ARGON2ID)
$hash = password_hash($password, PASSWORD_ARGON2ID, [
    'memory_cost' => 65536,
    'time_cost'   => 3,
    'threads'     => 4,
]);

// Verify
$isValid = password_verify($password, $hash);

// Rehash if parameters change
if (password_needs_rehash($hash, PASSWORD_ARGON2ID)) {
    $hash = password_hash($password, PASSWORD_ARGON2ID);
}
```

---

### Ruby

#### ❌ NEVER Do This

```ruby
require 'digest'

# MD5 — broken
hash = Digest::MD5.hexdigest(password)

# SHA1 — broken
hash = Digest::SHA1.hexdigest(password)
```

#### ✅ ALWAYS Do This

```ruby
require 'bcrypt'

# Store
hashed = BCrypt::Password.create(password, cost: 12)

# Verify
is_valid = BCrypt::Password.new(hashed) == password
```

---

## Algorithm Comparison

| Algorithm | Type | Salt | Work Factor | Recommended |
|-----------|------|------|-------------|-------------|
| MD5 | Hash | No | No | ❌ Forbidden |
| SHA-1 | Hash | No | No | ❌ Forbidden |
| SHA-256 (raw) | Hash | No | No | ❌ Not for passwords |
| bcrypt | KDF | Auto | Yes (cost) | ✅ Good |
| PBKDF2-SHA256 | KDF | Yes | Yes (iterations) | ✅ Good (FIPS-compliant) |
| scrypt | KDF | Yes | Yes (N, r, p) | ✅ Good |
| **Argon2id** | KDF | Yes | Yes (t, m, p) | ✅ **Best (PHC winner)** |

> **KDF** = Key Derivation Function — designed specifically for passwords.

---

## Recommended Parameters (2024+)

### bcrypt
- `cost` / `rounds` ≥ **12** (aim for ~300ms hash time on your hardware)

### Argon2id (preferred)
- `time_cost` ≥ **3**
- `memory_cost` ≥ **64 MB** (65536 KB)
- `parallelism` = number of CPU cores available

### PBKDF2-SHA256 (FIPS environments)
- `iterations` ≥ **600,000** (NIST SP 800-132, 2023 guidance)

### scrypt
- `N` ≥ **2^17** (131072), `r` = **8**, `p` = **1**

---

## Migration Strategy for Legacy Systems

When a codebase already stores MD5/SHA-1 hashes and you cannot force all users to reset passwords:

```python
# Transparent migration on next login
def verify_and_migrate(user, plain_password: str) -> bool:
    stored_hash = user.password_hash

    # Legacy MD5 check (migration path only)
    if user.hash_algorithm == "md5":
        legacy_ok = stored_hash == hashlib.md5(plain_password.encode()).hexdigest()
        if legacy_ok:
            # Immediately upgrade to bcrypt
            user.password_hash = bcrypt.hashpw(plain_password.encode(), bcrypt.gensalt(12))
            user.hash_algorithm = "bcrypt"
            user.save()
        return legacy_ok

    # Modern path
    return bcrypt.checkpw(plain_password.encode(), stored_hash)
```

Key points:
1. **Never store the plain-text password** — only upgrade the hash during successful login.
2. Track `hash_algorithm` in the database to know which path to use.
3. Set a deadline for users who never log in to reset their password via email.

---

## Security Checklist

### Detection
- [ ] Scanned codebase for `md5`, `sha1`, `sha-1`, `des`, `rc4`, `crc32`, `base64.*password`
- [ ] Audited all authentication flows and password storage functions
- [ ] Checked third-party libraries for internally weak algorithms
- [ ] Reviewed database schema — password columns store hashes, not plaintext

### Remediation
- [ ] Replaced all MD5/SHA-1 password hashes with Argon2id, bcrypt, or PBKDF2
- [ ] Salts are unique per user and ≥ 16 bytes (auto-handled by KDF libraries)
- [ ] Work factor tuned so hashing takes 200–500ms on production hardware
- [ ] Migration strategy in place for existing legacy hashes
- [ ] Tests assert that old algorithms are rejected

### Ongoing
- [ ] CI/CD scan blocks merge if forbidden algorithm patterns appear in auth code
- [ ] Hash parameters are configurable and increment over time
- [ ] Incident response plan includes forced password reset if breach suspected

---

## Resources

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [NIST SP 800-132: Password-Based Key Derivation](https://csrc.nist.gov/publications/detail/sp/800-132/final)
- [argon2-cffi (Python)](https://argon2-cffi.readthedocs.io/)
- [bcrypt npm package](https://www.npmjs.com/package/bcrypt)
- [Password Hashing Competition](https://www.password-hashing.net/)
- [SHAttered — SHA-1 collision attack](https://shattered.io/)

---

**Remember**: Passwords must **never** be stored in recoverable form. Any algorithm that allows password recovery (encryption, encoding) is wrong. Use a one-way KDF with a unique salt and a configurable work factor. When in doubt, choose **Argon2id**.
