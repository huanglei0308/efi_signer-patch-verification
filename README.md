# efi_signer 补丁验证

补丁分支：[`upstream-pr`](https://github.com/huanglei0308/efi_signer/tree/upstream-pr)，即上游 [`pkking/efi_signer`](https://github.com/pkking/efi_signer) 的 `master` 加 5 个提交。

验证目标两条：**补丁之后能在 stable 工具链上编译**、**原有的签名与解析功能正常**。下面按执行顺序记录每一步的目的、命令、结果与解读，截图均为实际运行的终端输出。

环境：Linux x86_64，Rust stable 工具链（具体版本见第 2 步截图）。

## 结论

- `cargo build --all-targets`、`cargo clippy --all-targets --all-features -- -D warnings`、`cargo fmt --check` 在 stable 上全部通过。
- 上游自带测试全部通过：3 + 12（另有 3 个上游标记的 ignore）+ 5 + 1 个文档测试，0 失败。
- 用上游自带的示例 CLI 对真实 EFI 镜像签名，`sbverify` 给出 `Signature verification OK`，`osslsigncode` 计算的消息摘要与签名内记录的一致；对已签名镜像再签一次同样通过，而该路径必然会走本次改动涉及的那段证书表扫描循环。

---

## 1. 取补丁分支

**目的**：确认分支内容与基线，避免把 fork 私有提交带进 PR。

```bash
git clone https://github.com/huanglei0308/efi_signer && cd efi_signer
git checkout upstream-pr
git log --oneline -6
```

![取代码与提交列表](screenshots/01-clone-and-log.png)

**结果**：5 个提交叠在上游 `d1f33f0` 之上。

**解读**：`HEAD` 与 `origin/upstream-pr` 指向同一个提交，`master` 仍停在上游，说明这条分支只有修复本身，没有夹带 fork 自己的版本号变更（那次变更在 fork 的 `stable` 分支上，用于打 tag，不进 PR）。

---

## 2. 编译

**目的**：确认在 stable 工具链上能编过，且 tests 与 examples 一并编译（`--all-targets`）。

```bash
rustc --version
cargo build --all-targets
```

![编译输出](screenshots/02-build.png)

**结果**：`Finished dev profile ... in 1m 52s`。

**解读**：

- 编译日志里出现 `Compiling picky v7.0.0-rc.8`——而不是 `rc.29`——说明版本固定生效，依赖图里只剩一份 `picky-asn1-x509`，原先的 `error[E0271]`（同名 crate 两个版本、类型不兼容）不再出现。
- 有一条 `warning: unused dependency openssl`。这是 0.2.8 就存在的问题（代码里没有直接 `use openssl::`，只用 `openssl-sys`），由新版 cargo 新增的 manifest lint 报出，不影响编译产物，也不在本次改动范围内。

---

## 3. lint 与格式

**目的**：CI 以 `RUSTFLAGS=-Dwarnings` 运行，任何告警都会让流水线失败，因此单独确认。

```bash
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --check; echo "exit=$?"
```

![clippy 与 fmt](screenshots/03-clippy-and-fmt.png)

**结果**：clippy 以 `Finished` 结束且没有 `error:`；`fmt` 无输出、`exit=0`。

**解读**：`-D warnings` 会把告警提升为错误，能通过说明新版 clippy 的 `unnecessary_sort_by`（`sort_by` 改成 `sort_by_key`）与 `useless_borrows_in_formatting`（去掉多余的 `&`）两条都已处理。这两处只是写法调整，排序仍是稳定排序、键不变，摘要结果不受影响。

---

## 4. 测试

**目的**：用上游自带的测试套件确认解析、签名、追加签名、PEM 转换等路径未被改动破坏。

```bash
cargo test
```

![测试结果](screenshots/04-tests.png)

**结果**：四个测试目标全部通过——`test_p7b` 3 passed、`test_parse` 12 passed（3 ignored）、`test_sign` 5 passed、doc test 1 passed。

**解读**：

- 3 个 ignored 是上游自己标注的（`#[ignore = "reason: we should wait upstream fix the issue: .../picky-rs/issues/257"]`），与本次改动无关。
- `test_sign` 的 5 个用例覆盖签名成功、追加签名、非法证书 PEM、非法私钥 PEM、不支持的摘要算法。其中两个 PEM 用例的错误文案随 base64 0.21 更新过（`Invalid symbol` → `Invalid byte`），因为固定 picky 同时把 base64 从 0.23 带回了 0.21。

---

## 5. 准备签名证书

**目的**：准备一张可用于 authenticode 签名的证书与私钥。

```bash
openssl req -x509 -newkey rsa:2048 -keyout /tmp/key.pem -out /tmp/cert.pem -days 365 -nodes \
  -subj "/C=CN/O=openEuler/OU=infra/CN=efi-test" -addext "extendedKeyUsage=codeSigning"
```

```bash
openssl crl2pkcs7 -nocrl -certfile /tmp/cert.pem -outform PEM -out /tmp/cert.p7b
```

![证书准备](screenshots/05-test-certificate.png)

**结果**：生成 `key.pem`、`cert.pem`，以及 PEM 包裹的 PKCS#7 `cert.p7b`。

**解读**：

- 仓库里自带的 `tests/certificate.pem` 已于 2024-05 过期，用它签名会让外部工具在校验有效期时报错，因此另生成一张。
- 第二条命令不能省：示例 CLI 的 `-c` 要求证书是 PEM 包裹的 PKCS#7，直接给 `.pem` 会得到 `ParseCertificate { source: Cert(InvalidPemLabel { label: "CERTIFICATE" }) }`。

---

## 6. 编译示例 CLI

**目的**：拿到上游自带的命令行工具（`sign` / `parse` / `p7b` 三个子命令），用于端到端验证。

```bash
cargo build --example main
```

![编译示例](screenshots/06-example-cli.png)

**结果**：`Finished dev profile ...`。

**解读**：示例程序走的是库的公开 API（`EfiImage::parse` → `sign_signature`），与测试代码覆盖的路径一致，但更接近真实使用方式。

---

## 7. 对真实 EFI 镜像签名

**目的**：验证签名功能可用，产物是合法的已签名 PE。

```bash
./target/debug/examples/main sign -k /tmp/key.pem -c /tmp/cert.p7b tests/shimx64.efi /tmp/signed.efi
```

```bash
ls -l tests/shimx64.efi /tmp/signed.efi
```

![签名](screenshots/07-sign.png)

**结果**：镜像从 950891 字节增长到 952504 字节左右。

**解读**：增长量对应新增的一条 `WIN_CERTIFICATE`（PKCS#7 签名 + 证书，按 8 字节对齐）。镜像原有内容不变，PE 校验和会被重新计算。具体字节数与证书长度有关，换一张证书会差几十字节。

---

## 8. 用 UEFI 校验工具验证

**目的**：用与固件同源的独立工具确认签名有效，而不是只信库自己的解析。

```bash
sbverify --cert /tmp/cert.pem /tmp/signed.efi
```

![sbverify 校验](screenshots/08-sbverify.png)

**结果**：`Signature verification OK`。

**解读**：前面那行 `warning: data remaining[...]: gaps between PE/COFF sections?` 是 PE 节区对齐的常规提示（未签名的原始镜像同样存在；`sbverify` 把它输出到 stderr），不是错误。关键是最后一行 OK——说明签名值、摘要、证书三者自洽。

---

## 9. 用 osslsigncode 核对消息摘要

**目的**：再换一个工具，确认签名覆盖的摘要与镜像实际摘要一致。

```bash
osslsigncode verify -in /tmp/signed.efi -CAfile /tmp/cert.pem | grep -E 'message digest|Number of certificates'
```

![osslsigncode 摘要](screenshots/09-osslsigncode-digest.png)

**结果**：`Current message digest` 与 `Calculated message digest` 两行完全相同（`BF6B6DFD…4FB9`），`Number of certificates: 1`。

**解读**：`Current` 是从签名块里读出来的、`Calculated` 是按 authenticode 规则重新算的，两者一致说明签名覆盖范围正确。注意这条命令的退出码非 0（本次实测为 1），末尾还会打印 `Failed`／`unable to get certificate CRL`：`osslsigncode` 校验证书链时要求 CRL，自签测试 CA 没有 CRL。这与签名值无关——摘要一致、且第 8 步的 `sbverify` 已给出 OK。

---

## 10. 对已签名镜像追加签名

**目的**：覆盖本次改动直接影响的那段代码——`parse_cert_table()` 中逐条扫描 `WIN_CERTIFICATE` 的循环。已签名镜像里已有证书表，签名前必须先把它解析出来。

```bash
./target/debug/examples/main sign -k /tmp/key.pem -c /tmp/cert.p7b /tmp/signed.efi /tmp/signed2.efi
```

```bash
ls -l /tmp/signed.efi /tmp/signed2.efi
```

```bash
sbverify --cert /tmp/cert.pem /tmp/signed2.efi
```

![追加签名并校验](screenshots/10-resign-and-verify.png)

**结果**：再次增长约 1.6 KB，`sbverify` 仍为 `Signature verification OK`。

**解读**：这条路径必然经过被改动的循环判据（把 `rdr.has_data_left()?` 换成 `(rdr.position() as usize) < raw.len()`）。追加成功、产物仍可通过外部校验，说明循环的终止条件与位置推进没有变化。两处判据的等价性也可以直接推出来：`has_data_left()` 的默认实现是 `fill_buf()` 非空，而 `Cursor<&[u8]>::fill_buf` 返回 `&buf[min(pos, len)..]`，两者都等价于 `pos < len`（越界时同样为假），且 `Cursor` 的 `fill_buf` 不会返回 `Err`，所以被去掉的 `?` 分支不可达。

---

## 改动范围

```text
 .github/workflows/rust.yml |  4 ++--
 Cargo.toml                 |  4 ++--
 src/lib.rs                 | 11 +++++------
 tests/test_sign.rs         |  4 ++--
```

- `src/lib.rs`：删除 `#![feature(buf_read_has_data_left)]`，把唯一一处 `has_data_left()` 换成等价的位置比较，并删除随之失效的 `BufRead`、`ReadLeftDataSnafu` 导入；
- `Cargo.toml`：`picky` 固定为 `=7.0.0-rc.8`，`picky-asn1-x509` 回到 `0.12.1`（即 0.2.7 发布时的组合）；
- `tests/test_sign.rs`：两个用例的错误文案随 base64 0.21 更新；
- `.github/workflows/rust.yml`：CI 由 nightly 改为 stable。

签名与验签逻辑本身没有改动，`picky` 仍是 `7.0.0-rc.8`。

## 复现

上面每一条命令可直接复制执行；示例用到的 `tests/shimx64.efi`、`tests/key.pem` 等素材都在上游仓库内。若系统没有 `sbverify` / `osslsigncode`，安装 `sbsigntools` 与 `osslsigncode` 即可。