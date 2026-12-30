# 2.21. `crypto::`：密码算法

`core::crypto` 以纯计算的形式提供 TLS 栈所需的算法：它们在每个目标上的行为都相同，所以放在 `core` 中（0.1）。随机性需要操作系统，属于 `std::random`（3.9）；需要随机输入的函数（密钥、nonce、封装）把随机输入作为参数接受。对机密数据的操作按 2.21.5 的定义以常数时间运行。

在 `core::crypto` 中唯一的名称（`Secret`、`constant_time_eq`、`HashAlgorithm`、`Digest`、SHA-3 和 SHAKE 状态、`Hmac`、`Sha1`、`Blake2b`、`Blake3`、`AeadAlgorithm`、`Aead`、`EcCurve`）可以通过 `core::crypto::` 使用；注释中写出了同样导出它们的子模块。密钥、HKDF、PBKDF2 和 Argon2 只能通过其算法模块访问（`crypto::ed25519::SigningKey`、`crypto::hkdf::extract`、`crypto::argon2::derive`），因为好几个模块都有 `PublicKey`。

每个字节参数都对 `AsBytes` 泛型（[2.11.13](211-conversion.md#21113-asbytes-trait字节视图)）：`str` 给出其 UTF-8 字节，`List<u8>`、`Slice<u8>` 或 `[u8; N]` 给出其字节，`Secret` 原地给出其字节，程序自己的类型给出其 `byte_slice` 返回的内容。同一个函数的多个字节参数各有自己的类型参数，因此密钥与消息不必是同一类型。

```nabi
struct Secret {                                     // crypto::secret
    fn zeroed(len: usize) -> Secret;
    fn new<B: AsBytes>(bytes: B) -> Secret;                 // a copy
    fn len(self) -> usize;
    fn as_bytes(self) -> Slice<u8>;                 // the bytes in place, not a copy
    fn wipe(self);                                  // overwrite with zeros now
}
impl Index<usize> for Secret; impl IndexSet<usize, u8> for Secret;   // s[i], s[i] = b (bounds-checked)
impl Sliceable<Range<usize>> for Secret;           // s[a:b]: a view in place
impl Drop for Secret;                               // using release wipes
impl Debug for Secret;                              // "Secret { len: n, .. }", never the bytes
impl AsBytes for Secret;                            // byte_slice: as_bytes (2.11.13)
fn constant_time_eq<A: AsBytes, B: AsBytes>(a: A, b: B) -> bool;   // time depends only on the lengths
fn hardware_paths() -> List<str>;                   // "aes", "sha256": what runs on CPU instructions here
```

在 CPU 具备相应指令时，AES（x86-64 上的 AES-NI，AArch64 上的 ARMv8 Cryptography Extension）和 SHA-256 压缩函数（SHA-NI、ARMv8 SHA2）在这些指令上运行；构建在它们之上的一切随之如此（AES-GCM、HMAC-SHA-256、HKDF、PBKDF2）。每个进程只检查一次 CPU。两条路径的结果相同。`hardware_paths()` 列出本机上在硬件中运行的原语；环境中的 `NABI_CRYPTO_SOFT=1` 关闭硬件路径，用于比较和测试。

`Secret` 是位于机密存储（[2.21.5](#2215-安全注意事项)）中的定长字节串。与 `List` 一样，副本共享字节，它不是 `Sync`。与集合一样，交接给另一个线程时，新的所有者会在机密存储中得到自己的副本；`par` 会让到达同一个 `Secret` 的元素逐个运行（[2.13.9](213-marker.md#2139-send--sync线程边界标记)）。来自 `as_bytes` 或切片的视图直接读取存储本身：它能看到之后的写入，机密被擦除后读到的是零。`Secret` 没有 `==`；用 `constant_time_eq` 比较。

## 2.21.1. 哈希、HMAC、HKDF

```nabi
#[non_exhaustive]
enum HashAlgorithm { Sha256, Sha384, Sha512, Sha3_256, Sha3_512 }   // crypto (FIPS 180-4, FIPS 202); Copy, Eq, Hash, Debug
impl HashAlgorithm {
    fn output_len(self) -> usize;                   // 32, 48, 64, 32, 64
    fn block_len(self) -> usize;                    // 64, 128, 128; SHA-3: the rate, 136 / 72
    fn digest<B: AsBytes>(self, data: B) -> List<u8>;
}
struct Digest {                                     // crypto::sha2; a running hash, a copy forks it
    fn new(alg: HashAlgorithm) -> Digest;
    fn algorithm(self) -> HashAlgorithm;
    fn update<B: AsBytes>(ref self, data: B);
    fn finish(self) -> List<u8>;
}
struct Sha3_256 / Sha3_512 {                        // crypto::sha3 (FIPS 202), the low-level form
    const OUTPUT_LEN: usize;                        // 32 / 64
    fn new() -> Self; fn update<B: AsBytes>(ref self, data: B); fn finish(self) -> List<u8>;
    fn digest<B: AsBytes>(data: B) -> List<u8>;
}
struct Shake128 / Shake256 {
    fn new() -> Self; fn update<B: AsBytes>(ref self, data: B);
    fn squeeze(ref self, n: usize) -> List<u8>;     // the next n output bytes
}
struct Hmac {                                       // crypto::hmac (RFC 2104)
    fn new<B: AsBytes>(alg: HashAlgorithm, key: B) -> Hmac;
    fn update<B: AsBytes>(ref self, data: B);
    fn finish(self) -> List<u8>;
    fn mac<K: AsBytes, D: AsBytes>(alg: HashAlgorithm, key: K, data: D) -> List<u8>;
    fn verify<K: AsBytes, D: AsBytes, T: AsBytes>(alg: HashAlgorithm, key: K, data: D, tag: T) -> bool;   // constant time
}
mod hkdf {                                          // crypto::hkdf (RFC 5869)
    fn extract<S: AsBytes, I: AsBytes>(alg: HashAlgorithm, salt: S, ikm: I) -> Secret;
    fn expand<P: AsBytes, I: AsBytes>(alg: HashAlgorithm, prk: P, info: I, len: usize) throws (ValueError) -> Secret;
}
```

`HashAlgorithm` 列出参与带密钥 API 和签名 API 的每一个哈希函数：`Digest`、`Hmac`、`hkdf`、ECDSA 和 RSA（PKCS #1 v1.5 和 PSS，包括 MGF1）都接受其中每个变体。它是 `#[non_exhaustive]`（[refs-lang 6.2.10](../../refs-lang/006-meta-system/602-built-in-attributes.md#6210-non_exhaustive-退出外部穷尽性)）：在 `core` 之外对它 `match` 需要 `_` 分支，后续版本可以增加函数。对于 SHA-3 函数，HMAC 的块长是海绵结构的速率（rate）。`Sha3_256`、`Sha3_512`、`Shake128` 和 `Shake256` 是低层形式：每个都在编译时固定为一个函数（SHAKE 没有 `HashAlgorithm` 变体，因为其输出长度由调用方决定）；`Sha3_256::digest(x)` 与 `HashAlgorithm::Sha3_256.digest(x)` 计算的是同一个函数。

`Digest`、`Hmac` 以及 SHA-3 / SHAKE 状态都是值：副本独立地继续计算（例如在中途读取的握手记录哈希）。连续的 `squeeze` 调用延续同一条输出流；在第一次 `squeeze` 之后调用 `update` 会触发 panic。`Hmac::verify` 以常数时间比较完整长度的标签。`hkdf::extract` 在盐为空时使用 `output_len` 个零字节；`hkdf::expand` 在 `len > 255 * output_len` 时抛出 `ValueError`。

## 2.21.2. AEAD

```nabi
#[non_exhaustive]
enum AeadAlgorithm { Aes128Gcm, Aes256Gcm, ChaCha20Poly1305 }   // crypto::aead; Copy, Eq, Hash, Debug
impl AeadAlgorithm { fn key_len(self) -> usize; fn nonce_len(self) -> usize; fn tag_len(self) -> usize; }
struct Aead {
    fn new<B: AsBytes>(alg: AeadAlgorithm, key: B) throws (ValueError) -> Aead;
    fn algorithm(self) -> AeadAlgorithm;
    fn seal<N: AsBytes, A: AsBytes, P: AsBytes>(self, nonce: N, aad: A, plaintext: P) throws (ValueError) -> List<u8>;   // ciphertext ‖ 16-byte tag
    fn open<N: AsBytes, A: AsBytes, C: AsBytes>(self, nonce: N, aad: A, ciphertext_and_tag: C) throws (ValueError) -> List<u8> | none;  // none: not authentic
    fn wipe(self);                                  // overwrite the key material with zeros
}
impl Drop for Aead;
```

`Aead` 把扩展后的密钥（AES 轮密钥和 GHASH 密钥，或 ChaCha20 密钥）保存在机密存储中；副本共享它，所以 `wipe` 会让所有副本失效。

AES-GCM 遵循 NIST SP 800-38D，使用 96 位 nonce；ChaCha20-Poly1305 遵循 RFC 8439。nonce 为 12 字节，标签为 16 字节；密钥或 nonce 长度错误是 `ValueError`，超过一个 nonce 所允许长度的消息也是（32 位块计数器不得回绕：AES-GCM 为 2^36 − 32 字节，ChaCha20-Poly1305 为 2^38 − 64 字节）。`open` 对短于一个标签的输入返回 `none`，并在释放任何明文之前以常数时间检查标签。同一个密钥下 nonce 绝不能重复；`Aead` 不跟踪 nonce。

## 2.21.3. 密钥交换

```nabi
mod x25519 {                                        // crypto::x25519 (RFC 7748)
    struct PrivateKey {                             // 32 bytes in secret storage
        fn from_bytes<B: AsBytes>(bytes: B) throws (ValueError) -> PrivateKey;
        fn to_secret(self) -> Secret;               // a copy of the 32 bytes
        fn public_key(self) -> PublicKey;
        fn diffie_hellman(self, peer: PublicKey) -> Secret | none;   // none: all-zero result
        fn wipe(self);
    }
    impl Drop for PrivateKey; impl Debug for PrivateKey;   // release wipes; Debug: PrivateKey { .. }
    struct PublicKey {                              // Copy, Eq, Hash, Debug
        fn from_bytes<B: AsBytes>(bytes: B) throws (ValueError) -> PublicKey;
        fn to_bytes(self) -> [u8; 32];
    }
}
mod ecdh {                                          // crypto::ecdh (SP 800-56A; P-256, P-384)
    struct PrivateKey {                             // in secret storage
        fn from_bytes<B: AsBytes>(curve: EcCurve, bytes: B) throws (ValueError) -> PrivateKey;
        fn curve(self) -> EcCurve;
        fn public_key(self) -> PublicKey;
        fn diffie_hellman(self, peer: PublicKey) throws (ValueError) -> Secret;   // the x coordinate
        fn wipe(self);
    }
    impl Drop for PrivateKey; impl Debug for PrivateKey;   // PrivateKey { curve: P256, .. }
    struct PublicKey {                              // Copy, Eq, Hash, Debug
        fn from_sec1<B: AsBytes>(curve: EcCurve, bytes: B) throws (ValueError) -> PublicKey;   // 0x04 || x || y
        fn curve(self) -> EcCurve;
        fn to_sec1(self) -> List<u8>;
    }
}
mod mlkem {                                         // crypto::mlkem (FIPS 203)
    const SHARED_KEY_LEN: usize = 32;
    struct DecapsulationKey768 {                    // in secret storage
        fn from_seed<D: AsBytes, Z: AsBytes>(d: D, z: Z) throws (ValueError) -> DecapsulationKey768;   // 32-byte seeds
        fn from_expanded_bytes<B: AsBytes>(bytes: B) throws (ValueError) -> DecapsulationKey768;   // 2400 bytes
        fn to_expanded_bytes(self) -> Secret;
        fn encapsulation_key(self) -> EncapsulationKey768;
        fn decapsulate<C: AsBytes>(self, c: C) throws (ValueError) -> Secret;   // implicit rejection
        fn wipe(self);
    }
    impl Drop for DecapsulationKey768; impl Debug for DecapsulationKey768;   // DecapsulationKey768 { .. }
    struct EncapsulationKey768 {                    // Clone, Eq, Hash, Debug
        const LEN: usize = 1184;
        const CIPHERTEXT_LEN: usize = 1088;
        fn from_bytes<B: AsBytes>(bytes: B) throws (ValueError) -> EncapsulationKey768;
        fn to_bytes(self) -> List<u8>;
        fn encapsulate<M: AsBytes>(self, m: M) throws (ValueError) -> (Secret, List<u8>);   // (key, ciphertext) from 32-byte m
    }
}
```

X25519 密钥为 32 字节（否则为 `ValueError`）；私钥在使用时进行钳制（clamp），对端的 u 坐标按 RFC 7748 第 5 节的规定读取（忽略第 255 位，≥ p 的值取模约简），因此小阶点或扭曲点不算错误：`diffie_hellman` 恰好在结果全为零时返回 `none`（RFC 7748 6.1）。ML-KEM 操作采用 FIPS 203 的确定性内部形式：调用方从随机源提供 32 字节的种子 `d`、`z` 和 `m`。解封装密钥由其种子构造（`from_seed`），或者以低层形式由其 2400 字节的扩展编码 `dk_PKE ‖ ek ‖ H(ek) ‖ z` 构造（`from_expanded_bytes`，FIPS 203 7.3），其中存储的 `H(ek)` 必须匹配（`ValueError`）。`EncapsulationKey768::from_bytes` 执行 FIPS 203 7.2 的输入检查（长度和模数，`ValueError`），`decapsulate` 执行 7.3 的密文长度检查；重新加密后与自身不一致的密文会得到隐式拒绝密钥，而不是错误。

`ecdh` 用于只支持 NIST 曲线的对端；新协议应使用 `x25519`。私钥是大端标量 `1 <= d < n`，长度不超过曲线的大小（否则为 `ValueError`）；与曲线等长的随机字节超出范围的概率小于 2^-31，此时由调用方重新抽取。`PublicKey::from_sec1` 只接受曲线上坐标小于 p 的未压缩点，拒绝其他一切输入，因此结果绝不会是单位元。`diffie_hellman` 返回 x 坐标，为与曲线等宽的大端字节（32 或 48 字节，保留前导零）；对端密钥在另一条曲线上时抛出 `ValueError`。

## 2.21.4. 签名

```nabi
mod ed25519 {                                       // crypto::ed25519 (RFC 8032)
    struct SigningKey {                             // the seed and its expansion in secret storage
        fn from_seed<B: AsBytes>(seed: B) throws (ValueError) -> SigningKey;   // 32 bytes
        fn seed(self) -> Secret;                    // a copy
        fn verifying_key(self) -> VerifyingKey;
        fn sign<B: AsBytes>(self, msg: B) -> List<u8>;   // 64 bytes, deterministic
        fn wipe(self);
    }
    impl Drop for SigningKey; impl Debug for SigningKey;   // SigningKey { verifying_key: .., .. }
    struct VerifyingKey {                           // Copy, Eq, Hash, Debug
        fn from_bytes<B: AsBytes>(bytes: B) throws (ValueError) -> VerifyingKey;   // 32 bytes, a canonical point
        fn to_bytes(self) -> [u8; 32];
        fn verify<M: AsBytes, S: AsBytes>(self, msg: M, sig: S) -> bool;
    }
}
#[non_exhaustive]
enum EcCurve { P256, P384 }                         // crypto::ecdsa (FIPS 186-5); Copy, Eq, Hash, Debug
mod ecdsa {
    struct SigningKey {                             // the scalar in secret storage
        fn from_bytes<B: AsBytes>(curve: EcCurve, bytes: B) throws (ValueError) -> SigningKey;   // big-endian scalar
        fn curve(self) -> EcCurve;
        fn verifying_key(self) -> VerifyingKey;
        fn sign<M: AsBytes>(self, hash: HashAlgorithm, msg: M) -> List<u8>;   // DER, RFC 6979 nonce
        fn wipe(self);
    }
    impl Drop for SigningKey; impl Debug for SigningKey;   // SigningKey { curve: P256, .. }
    struct VerifyingKey {                           // Copy, Eq, Hash, Debug
        fn from_sec1<B: AsBytes>(curve: EcCurve, bytes: B) throws (ValueError) -> VerifyingKey;   // SEC1 uncompressed
        fn curve(self) -> EcCurve;
        fn to_sec1(self) -> List<u8>;
        fn verify<M: AsBytes, S: AsBytes>(self, hash: HashAlgorithm, msg: M, signature: S) -> bool;   // DER signature
    }
}
mod rsa {                                           // crypto::rsa (RFC 8017), 2048..4096 bits
    struct PublicKey {                              // Clone, Eq, Hash, Debug
        fn new<N: AsBytes, E: AsBytes>(n: N, e: E) throws (ValueError) -> PublicKey;
        fn from_pkcs1_der<B: AsBytes>(der: B) throws (ValueError) -> PublicKey;
        fn bits(self) -> usize;
        fn modulus(self) -> List<u8>;               // big-endian, no leading zero bytes
        fn exponent(self) -> List<u8>;
        fn verify_pkcs1v15<M: AsBytes, S: AsBytes>(self, hash: HashAlgorithm, msg: M, signature: S) -> bool;
        fn verify_pss<M: AsBytes, S: AsBytes>(self, hash: HashAlgorithm, msg: M, signature: S, salt_len: usize | none = none) -> bool;  // MGF1(hash); none: salt length = hash length
    }
    struct PrivateKey {
        fn from_pkcs1_der<B: AsBytes>(der: B) throws (ValueError) -> PrivateKey;   // RSAPrivateKey, two primes
        fn public_key(self) -> PublicKey;
        fn bits(self) -> usize;
        fn sign_pkcs1v15<B: AsBytes>(self, hash: HashAlgorithm, msg: B) throws (ValueError) -> List<u8>;  // deterministic
        fn sign_pss<M: AsBytes, S: AsBytes>(self, hash: HashAlgorithm, msg: M, salt: S) throws (ValueError) -> List<u8>;  // salt: fresh random, hash length
        fn wipe(self);
    }
    impl Drop for PrivateKey; impl Debug for PrivateKey;   // PrivateKey { bits: 2048, .. }
}
```

私钥和签名密钥把其机密材料保存在机密存储中（[2.21.5](#2215-安全注意事项)）：副本共享这些材料，它们不是 `Sync`，`wipe` 和 `using` 释放会用零覆盖这些材料，`Debug` 不显示任何密钥字节：它以记录形式 `Type { field: .., .. }` 打印类型，只包含公开信息（长度、曲线、大小、公钥），其余部分写作 `..`（[0.5.12](../000-meta/005-notation.md#0512-trait-覆盖non_exhaustive-与-sealed)）。密钥只在创建时检查一次，所以 Ed25519 和 ECDSA 签名不会失败。密钥由字节构造；随机源由调用方提供（`SigningKey::from_seed(random::secret(32))`，3.9）。

Ed25519 验证不使用余因子（cofactorless），并拒绝 `R` 的非规范编码以及 `S ≥ L`；`ed25519::VerifyingKey::from_bytes` 拒绝非规范的 `A` 或不在曲线上的 `A`。`ecdsa::VerifyingKey::from_sec1` 拒绝不是曲线上坐标小于 p 的未压缩点的公钥，ECDSA 验证拒绝不是最小 DER 编码、或者 `r` 或 `s` 不在 `[1, n)` 中的签名。RSA 验证要求签名长度恰好等于模数长度且小于模数；PKCS #1 v1.5 比较完整重建的编码。`rsa::PublicKey::new` 接受 2048 到 4096 位的奇数模数和满足 `3 ≤ e < 2^33` 的奇数指数（忽略前导零字节）；其他任何输入都是 `ValueError`（验证时每个指数位要做一次模平方，所以不能让对端选择很长的指数）。

ECDSA 签名密钥是大端标量 `1 <= d < n`，长度不超过曲线的大小（否则为 `ValueError`）；nonce 以确定性方式派生（RFC 6979，使用 `hash` 的 HMAC-DRBG），所以签名不需要随机输入。RSA 签名使用带底数盲化（base blinding）的 CRT（盲化因子由密钥、消息以及 PSS 的 `salt` 派生，所以 PKCS #1 v1.5 签名不需要随机输入），并在返回之前用公钥检查结果；不一致的密钥是 `ValueError`。PSS 验证接受适合模数的任意盐长度（`salt_len`）；签名使用与哈希等长的盐。

## 2.21.5. 安全注意事项

**状态**。`core::crypto` 和 `net::tls`（[3.2.5](../300-std/302-net.md#325-tlsnettls)）是实验性的：它们依据已发布的标准编写，以 NIST CAVP 和 Wycheproof 测试向量进行测试，并检查了不同机密输入之间的时间差异，但尚未经过独立的安全审计。在涉及真实机密的场合，它们不能替代经过审计的库。

**常数时间**。在对机密进行的操作中，没有任何分支或内存索引依赖于机密数据：AES（加密和密钥编排）、GHASH、ChaCha20、Poly1305、标签比较、X25519、ECDH、Ed25519 签名、ECDSA 签名和密钥派生、RSA 私钥操作、ML-KEM 密钥生成和解封装、HMAC、HKDF、PBKDF2、带密钥的 BLAKE2b 和 BLAKE3，以及第一遍前半部分的 Argon2id。Argon2id 是设计上唯一的例外：从第一遍的中间起，接下来读取哪个内存块取决于口令（[2.21.6](#2216-sha-1blake2bblake3pbkdf2argon2id)）。AES 采用位切片（bitsliced）实现（不查表）或在 CPU 的 AES 指令上运行，这些指令在设计上就是常数时间的，SHA-256 指令也是如此；GHASH 用稀疏操作数的整数乘积做乘法（无表），标量乘法通过扫描每个表项来读取其预计算表，求逆通过公开指数的幂运算（ECDSA、Ed25519）或定长二进制 GCD（RSA 盲化）完成，RSA 幂运算对每个指数位都在素数的完整宽度上做平方和乘法，ML-KEM 用乘法加移位而不是除法来约简，条件选择使用编译器无法证明为 0 或全 1 的掩码，因此编译器无法把它们变回分支。运行时间只取决于公开的值：长度、算法、曲线和密钥大小，以及本来就公开的结果（无法通过验证的标签或签名，超出范围的 RFC 6979 候选 nonce）。无论密文能否重新加密成功，ML-KEM 解封装都走同一条路径；隐式拒绝密钥通过掩码选出。

这一保证有一些界限，实现会说明而不隐瞒：
- 它假设目标的 32 × 32 → 64 位整数乘法及其移位和循环移位以常数时间运行（当前的 x86-64、AArch64、ARMv7-A 和 i686 核心如此；某些微控制器和较旧的嵌入式核心并非如此），在 wasm 目标上，它的可靠程度取决于引擎的代码生成；
- 它涵盖通过控制流和内存地址可观察到的时间差异，不涵盖功耗、电磁或故障注入攻击，也不涵盖推测执行侧信道；
- 解析（DER、PEM、密钥文件）以及对公开数据的验证是可变时间的；
- 这是由随附工具链编译出的实现所具有的性质，不是语言给出的保证：以同样风格编写的用户代码不在保证范围内。

**内存中的密钥材料**。机密字节存放在*机密存储*中：这是收集器在大对象空间（[refs-lang 7.1.2](../../refs-lang/007-runtime/701-object-layout.md#712-内存空间)）中分配的缓冲区，从不移动或复制，并在释放内存之前用零覆盖。`Secret`（2.21）是它的公开形式。

- `Secret` 的字节在堆中只存在于一个位置；交接给另一个线程（2.13.9）会在机密存储中生成第二个 `Secret`，按同样的规则擦除。这些字节会在 `wipe` 时、在 `using` 绑定释放该 `Secret` 时（直接释放或通过 drop glue），以及最迟在释放该缓冲区的那次回收时被零覆盖。清零使用优化器不得删除的存储操作。
- 算法只在机密存储或局部变量中保存依赖于密钥的状态，从不放在普通堆对象中。这些状态包括 AES 轮密钥、GHASH 密钥和 ChaCha20 密钥（`Aead`），HMAC、HKDF 和 PBKDF2（填充后的密钥、链值、输出块），Argon2id 的内存，X25519 和 ECDH 的私钥以及 X25519、ECDH 和 ML-KEM 的共享密钥，ML-KEM 解封装密钥及其机密多项式、种子和消息，Ed25519 的种子、扩展密钥和 nonce 哈希，ECDSA 标量，以及 RSA 的素数、CRT 指数和 `q^-1`。结果为密钥材料的函数返回 `Secret`。机密存储中的临时值会在函数返回之前擦除，除非函数抛出错误；这时由回收来擦除。
- `net::tls`（[3.2.5](../300-std/302-net.md#325-tlsnettls)）把其流量、握手和恢复机密、记录密钥、密钥交换机密、票据 PSK 以及 Ed25519 / EC 私钥保存在机密存储中，并在 KeyUpdate 时、握手结束时和关闭时擦除它们。

这一保证有一些界限，实现会说明而不隐瞒：

- **寄存器和栈**。局部变量存放在寄存器和线程的栈上，不会被清除。这包括定长数组以及 `Digest`、`Hmac`、SHA-1、SHA-3、BLAKE2b、BLAKE3 和密码状态等结构体值，以及 X25519、ECDH、Ed25519 和 ECDSA 的域元素和标量。编译器产生的溢出（spill）也不会被清除；栈槽只在栈被复用时才被覆盖。没有清除它们的代码生成；Rust 的 `zeroize`、Go 的 `crypto/subtle` 辅助函数和 libsodium 的 `sodium_memzero` 同样只能触及交给它们的内存，触及不到编译器产生的副本。
- **普通对象**。存储在堆对象中的值存在于该对象中：收集器可能在疏散（evacuation）期间复制它，并且不清除就释放它。这包括 `List` 元素、由 GC 持有的结构体字段、闭包环境，以及跨越挂起点的 `async` / 生成器帧（[refs-lang 7.8.2](../../refs-lang/007-runtime/708-coroutine.md#782-协程帧)）。把 `Secret` 的字节复制出来（`as_bytes().to_list()`、`str`、格式化）会产生普通副本。
- **普通输入和输出**。不在保证范围内的有：以 `List<u8>` 或 `str` 传入的密钥、明文和密文、`Hmac` 和带密钥哈希的标签、`Digest` 输出，以及解码后的密钥文件（PEM / DER 解码会先生成普通列表，然后 `PrivateKey` 才复制密钥）。
- **签名**。ECDSA 和 RSA 签名不在保证范围内：RFC 6979 状态和 `bignum` 的 limb 是普通列表，RSA 操作在普通列表上计算（`rsa::PrivateKey` 把其素数、CRT 指数和 `q^-1` 保存在机密存储中，并为每次操作重建模数）。
- **未锁定在内存中**。机密存储没有锁定（`mlock` / `VirtualLock`）。它可能被写入交换区或休眠文件，并出现在核心转储和进程快照中。锁定以页为单位，受每进程限制（RLIMIT_MEMLOCK），也以页为单位解除，所以需要一个自己的页粒度分配器。
- **进程退出和 wasm**。进程退出时释放的内存不会被擦除。在 wasm 目标上，宿主可以随时读取线性内存。

**随机性**。算法把每个随机输入都作为参数接受；调用方从 `std::random`（3.9）即操作系统的 CSPRNG 获取它们。ML-KEM 种子、X25519 和 Ed25519 机密、ECDH 和 ECDSA 私钥以及 PSS 盐必须是这种随机源的新鲜输出。

## 2.21.6. SHA-1、BLAKE2b、BLAKE3、PBKDF2、Argon2id

```nabi
struct Sha1 {                                       // crypto::sha1 (FIPS 180-4, RFC 3174); 遗留算法
    const OUTPUT_LEN: usize;                        // 20
    fn new() -> Sha1; fn update<B: AsBytes>(ref self, data: B); fn finish(self) -> List<u8>;
    fn digest<B: AsBytes>(data: B) -> List<u8>;
}
struct Blake2b {                                    // crypto::blake2 (RFC 7693)
    const OUTPUT_LEN: usize;                        // 64: 最长的摘要和密钥
    fn new(out_len: usize) throws (ValueError) -> Blake2b;                                // 1..=64
    fn new_keyed<K: AsBytes>(key: K, out_len: usize) throws (ValueError) -> Blake2b;   // 密钥最多 64 字节
    fn output_len(self) -> usize;
    fn update<B: AsBytes>(ref self, data: B); fn finish(self) -> List<u8>;
    fn digest<B: AsBytes>(data: B) -> List<u8>;     // BLAKE2b-512
}
struct Blake3 {                                     // crypto::blake3
    const OUTPUT_LEN: usize;                        // 32
    fn new() -> Blake3;
    fn new_keyed<K: AsBytes>(key: K) throws (ValueError) -> Blake3;   // 32 字节密钥
    fn new_derive_key(context: str) -> Blake3;
    fn update<B: AsBytes>(ref self, data: B);
    fn finish(self) -> List<u8>;                    // 32 字节
    fn finish_xof(self, len: usize) -> List<u8>;    // 任意长度；finish 是其前 32 字节
    fn digest<B: AsBytes>(data: B) -> List<u8>;
    fn keyed_hash<K: AsBytes, D: AsBytes>(key: K, data: D) throws (ValueError) -> List<u8>;
    fn derive_key<M: AsBytes>(context: str, material: M, len: usize) -> Secret;
}
mod pbkdf2 {                                        // crypto::pbkdf2 (RFC 8018)
    fn derive<P: AsBytes, S: AsBytes>(alg: HashAlgorithm, password: P, salt: S, iterations: u32, len: usize) throws (ValueError) -> Secret;
}
mod argon2 {                                        // crypto::argon2 (RFC 9106), 仅 Argon2id
    struct Params {                                 // Copy, Eq, Hash, Debug
        fn new(memory_kib: u32, iterations: u32, parallelism: u32) throws (ValueError) -> Params;
        fn recommended() -> Params;                 // 64 MiB、3 遍、4 条通道
        fn memory_kib(self) -> u32; fn iterations(self) -> u32; fn parallelism(self) -> u32;
    }
    fn derive<P: AsBytes, S: AsBytes>(password: P, salt: S, params: Params, len: usize) throws (ValueError) -> Secret;
    fn derive_keyed<P: AsBytes, S: AsBytes, K: AsBytes, D: AsBytes>(password: P, salt: S, secret: K, data: D, params: Params, len: usize) throws (ValueError) -> Secret;
}
```

`Sha1`、`Blake2b` 和 `Blake3` 与 `Digest` 一样都是值：副本独立地继续计算。它们都不是 `HashAlgorithm`，因此在运行时选择哈希的地方（HMAC、HKDF、PBKDF2、签名）无法选到它们。

SHA-1 是遗留算法。碰撞已可实际构造，因此不得用于签名、证书、口令存储或任何新的安全用途。提供它是为了仍然要求它的协议，例如 WebSocket 握手（RFC 6455）和 git 对象 id。

BLAKE2b 给出 1 到 64 字节的摘要，长度在创建时选定。`new_keyed` 接受最多 64 字节的密钥，不借助 HMAC 即构成 MAC；空密钥与 `new` 相同。超出这些范围的长度或密钥是 `ValueError`。算法本身是 RFC 7693 的；Argon2id 建立在它之上。

BLAKE3 可以做哈希、使用 32 字节密钥的带密钥哈希（MAC，其他长度是 `ValueError`）以及密钥派生。`new_derive_key` 接受一个上下文字符串，它指明应用和用途，在程序中固定且唯一，绝不能是机密或每次调用都不同的值；之后用 `update` 输入密钥材料。输出可以是任意长度：`finish_xof(n)` 给出前 `n` 个字节，较短的输出是较长输出的前缀。实现在调用线程上不使用 SIMD 遍历树，其输出与参考实现相同。请用 `constant_time_eq` 比较标签。

`pbkdf2::derive` 是基于任意 `HashAlgorithm` 之上 HMAC 的 PBKDF2。当 `iterations` 为 0 或 `len` 超过 `(2^32 - 1) * output_len` 时抛出 `ValueError`。PBKDF2 只花费时间而不花费内存，因此专用硬件可以廉价地猜测口令；新的口令存储应使用 Argon2id，PBKDF2 用于要求它的格式和策略。

`argon2` 是 Argon2id，版本 0x13；不提供 Argon2d 和 Argon2i。`Params::new` 检查代价参数，除非 `parallelism` 为 1 到 2^24 - 1、`iterations` 至少为 1 且 `memory_kib` 至少为 `8 * parallelism`，否则抛出 `ValueError`；与 RFC 9106 一样，内存向下取整到 `4 * parallelism` KiB 的倍数。`Params::recommended` 是 RFC 9106 的第二个推荐选项，用于每次猜测 2 GiB 过多的情况。当盐短于 8 字节（推荐形式是每个口令唯一的 16 个随机字节）、输出短于 4 字节，或者输入或输出长于 2^32 - 1 字节时，`derive` 和 `derive_keyed` 抛出 `ValueError`。`derive_keyed` 加入 RFC 9106 的可选输入：机密密钥 `K`（与存储的哈希分开保存的 pepper）和关联数据 `X`。各通道在调用线程上依次填充；结果就是 RFC 9106 为并行通道定义的结果。内存位于机密存储中，并在函数返回之前擦除。

Argon2id 在第一遍的前半部分是常数时间的（[2.21.5](#2215-安全注意事项)）；此后它根据先前的块选择要读取的内存块，因此读取的地址依赖于口令。这正是 RFC 9106 为抵御时间-内存权衡而规定的数据依赖的那一半；能够观察缓存或内存访问的攻击者可以借此更快地排除口令猜测。
