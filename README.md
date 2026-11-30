# efi_signer 补丁验证

分支 [`upstream-pr`](https://github.com/huanglei0308/efi_signer/tree/upstream-pr)（上游 `master` + 5 个提交）的验证记录。

结论：改动之前 **master 无法编译**（两个独立原因）；改动之后在 stable 工具链上编译通过，上游自带的测试全部通过，签名/解析行为与改动前一致。

---

## 1. 编译

| 代码 | 工具链 | 结果 |
| --- | --- | --- |
| `master` (`d1f33f0`) | stable 1.99.0 | ❌ `E0554` + `E0271` |
| `master` (`d1f33f0`) | stable 1.99.0 + `RUSTC_BOOTSTRAP=1` | ❌ 仅剩 `E0271`（放行 nightly 特性后仍编不过） |
| `upstream-pr` | stable 1.99.0 | ✅ |
| `upstream-pr` | stable 1.100.0 | ✅ |
| `upstream-pr` | stable 1.99.0，`--all-targets`，`RUSTFLAGS=-Dwarnings` | ✅ |
| `upstream-pr` | `cargo clippy --all-targets --all-features -- -D warnings` | ✅ |
| `upstream-pr` | `cargo fmt --check` | ✅ |

### 改动之前的两个错误

```
$ git clone https://github.com/pkking/efi_signer && cd efi_signer && cargo build
error[E0554]: `#![feature]` may not be used on the stable release channel
error[E0271]: type mismatch resolving `<AlgorithmSnafu as IntoError<InnerError>>::Source == UnsupportedAlgorithmError`
note: there are multiple different versions of crate `picky_asn1_x509` in the dependency graph
error: could not compile `efi_signer` (lib) due to 2 previous errors
```

`E0554` 是 nightly 特性门（`#![feature(buf_read_has_data_left)]`），`E0271` 是依赖解析问题，两者互相独立。放行特性门之后 `E0271` 依然存在：

```
$ RUSTC_BOOTSTRAP=1 cargo build
error[E0271]: type mismatch resolving `<AlgorithmSnafu as IntoError<InnerError>>::Source == UnsupportedAlgorithmError`
note: there are multiple different versions of crate `picky_asn1_x509` in the dependency graph
error: could not compile `efi_signer` (lib) due to 1 previous error
```

原因是 `picky = "7.0.0-rc.8"` 会解析到 `7.0.0-rc.29`（要求 `picky-asn1-x509 ^0.15`），而 `picky-asn1-x509 = "0.14.1"` 与任何 picky 预发布都不重叠，依赖图里出现两份同名 crate：

```
$ cargo tree -i picky-asn1-x509
error: There are multiple `picky-asn1-x509` packages in your project
  picky-asn1-x509@0.14.6
  picky-asn1-x509@0.15.6
```

`src/error.rs` 用的是 0.14 的类型，`get_digest_algo()` 里 `ShaVariant::try_from()` 返回的是 picky 内部 0.15 的类型，两者不是同一个类型。

---

## 2. 测试

上游自带的测试套件未做修改（`tests/test_sign.rs` 仅更新了 base64 的错误文案断言）：

```
running 0 tests                                   (src/lib.rs)
test result: ok. 3 passed;  0 failed             (tests/test_p7b.rs)
test result: ok. 12 passed; 0 failed; 3 ignored  (tests/test_parse.rs)
test result: ok. 5 passed;  0 failed             (tests/test_sign.rs)
test result: ok. 1 passed;  0 failed             (doc-tests)
```

`test_parse.rs` 的 3 个 ignore 是上游自带的（`#[ignore = "reason: we should wait upstream fix the issue: .../picky-rs/issues/257"]`），与本次改动无关。

覆盖范围：PE 解析、校验和、摘要算法、证书表解析（单/双/无签名）、签名、追加签名、PEM→PKCS#7 转换、非法输入的错误路径。

---

## 3. 功能验证

测试资产直接用上游仓库里的 `tests/shimx64.efi`、`tests/key.pem`，外加一张自签代码签名证书（上游自带的测试证书已于 2024-05 过期，仅此原因另生成一张）。

### 3.1 签名，并用外部工具校验

```
$ efi_signer sign -k key.pem -c cert.p7b tests/shimx64.efi signed.efi
950891 -> 952504 字节

$ sbverify --cert cert.pem signed.efi
Signature verification OK

$ osslsigncode verify -in signed.efi
Current message digest    : BF6B6DFDB1F6435A81E4808DB7F846D86D170566E4753D4384FDAB6504BE4FB9
Calculated message digest : BF6B6DFDB1F6435A81E4808DB7F846D86D170566E4753D4384FDAB6504BE4FB9
Number of certificates: 1
```

`sbverify` 是 UEFI 固件同源校验工具，直接给出 `Signature verification OK`；`osslsigncode` 计算的 PE 摘要与签名内记录的一致。

> 注：`osslsigncode` 的证书链校验需要 CRL，自签测试 CA 不提供 CRL，因此它会额外报 `X509_verify_cert: unable to get certificate CRL`。这是工具行为，与签名值无关——摘要比对与 `sbverify` 均为通过。

### 3.2 对已签名镜像追加签名

这条路径会经过被改动的证书表扫描循环（`parse_cert_table`），即“已有签名时继续解析”。

```
$ efi_signer sign -k key.pem -c cert.p7b signed.efi signed2.efi
952504 -> 954112 字节（新增一条 WIN_CERTIFICATE）

$ sbverify --cert cert.pem signed2.efi
Signature verification OK
```

### 3.3 损坏镜像

```
$ efi_signer parse tests/invalid.efi
Error(PE { source: Malformed("cannot parse DOS signature (offset 0x0)") })
```

库返回 `Err`，未 panic（示例程序本身对 `Result` 做了 `unwrap`，因此在示例层表现为终止）。

### 3.4 被替换的那一行判据：逐偏移量等价

`src/lib.rs` 中唯一的行为相关改动是把 `rdr.has_data_left()?` 换成 `(rdr.position() as usize) < raw.len()`。`BufRead::has_data_left()` 的默认实现就是 `self.fill_buf().map(|b| !b.is_empty())`，而 `Cursor<T: AsRef<[u8]>>::fill_buf` 返回 `&buf[min(pos, len)..]`，因此两者都等价于 `pos < len`。

对真实镜像逐偏移量比对（含越界区间）：

```
tests/shimx64.efi:             len=950891, positions=0..=950907, mismatches=0
tests/shimx64.efi.signed:      len=960472, positions=0..=960488, mismatches=0
tests/shimx64.efi.dualsigned:  len=962400, positions=0..=962416, mismatches=0
signed2.efi (追加后):           len=954112, positions=0..=954128, mismatches=0
```

另外 `Cursor::fill_buf` 不会返回 `Err`，所以被去掉的 `?` 分支在该类型上不可达。

---

## 4. 改动范围

```
 .github/workflows/rust.yml |  4 ++--
 Cargo.toml                 |  4 ++--
 src/lib.rs                 | 11 +++++------
 tests/test_sign.rs         |  4 ++--
```

- `src/lib.rs`：删除 `#![feature(...)]`，替换一处判据，删除随之失效的 `BufRead`、`ReadLeftDataSnafu` 导入；
- `Cargo.toml`：`picky` 固定为 `=7.0.0-rc.8`，`picky-asn1-x509` 回到 `0.12.1`（与 0.2.7 发布时一致）；
- `tests/test_sign.rs`：两个用例的错误文案随 base64 0.21 更新（`Invalid symbol` → `Invalid byte`）；
- `.github/workflows/rust.yml`：CI 由 nightly 改为 stable。

签名/验签逻辑没有改动，`picky` 仍是 `7.0.0-rc.8`。

---

## 5. 复现

```
git clone https://github.com/huanglei0308/efi_signer && cd efi_signer
git checkout upstream-pr

cargo build --all-targets                       # RUSTFLAGS=-Dwarnings 亦可
cargo clippy --all-targets --all-features -- -D warnings
cargo test
cargo fmt --check

# 功能
cargo build --example main
openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 365 -nodes \
  -subj "/C=CN/O=openEuler/OU=infra/CN=efi-test" -addext "extendedKeyUsage=codeSigning"
openssl crl2pkcs7 -nocrl -certfile cert.pem -outform PEM -out cert.p7b
./target/debug/examples/main sign -k key.pem -c cert.p7b tests/shimx64.efi signed.efi
sbverify --cert cert.pem signed.efi
```
