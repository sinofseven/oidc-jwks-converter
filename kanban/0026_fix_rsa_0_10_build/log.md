# rsa 0.10 更新後のビルド失敗の作業ログ

- 2026-12-15、`renovate/rsa-0.x` の `Cargo.lock` で `rsa` 0.10.0 と `crypto-bigint` 0.7.11 を確認した。`src/converter.rs` の RSA 変換は Base64URL デコード後に廃止された `BigUint` を使用していた。
- `rsa` 0.10.0 が再エクスポートする `BoxedUint` と `PublicKey` に移行する。入力は公開鍵の整数成分なので、バイト数から精度を選ぶ `from_be_slice_vartime` を使用する。
- `rsa` 0.9.10 の公開鍵コンストラクターは下限を設けず上限を 4096 ビットとしていた。`rsa` 0.10.0 の既定は 1024～8192 ビットなので、従来のサイズ制限を明示する。
- `src/converter.rs` を変更し、RSA と EC の両方で同じ `EncodePublicKey` トレイトを使用した。従来受け付けていた 512 ビットの法の変換と、4104 ビットの法の拒否を回帰テストに追加した。
- Rust 1.100.1 で `cargo check --locked --offline`、`cargo build --locked --offline`、`cargo test --locked --offline`、`cargo fmt --check`、`git diff --check` が成功した。単体テスト 15 件と統合テスト 3 件が成功した。`package.homepage` が `package.repository` と重複する既存の警告は引き続き出る。
- 完了日時は 2026-12-15T13:35:47+09:00。
