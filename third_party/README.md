# third_party

## rxing 0.9.4(Apache-2.0)

crates.io の [rxing](https://crates.io/crates/rxing) 0.9.4(ZXing の Rust への移植)の写し。`src/`・`Cargo.toml`・`LICENSE`・`README.md` だけを置いた(テスト / ベンチの資料は外し、`Cargo.toml` からも `[[test]]` / `[[bench]]` を消した)。

**変えた所は 1 つ**: `src/rxing_result.rs` の `RXingResult::new` が結果の時刻を `chrono::Utc::now()` で付けていて、`wasm32-unknown-unknown` では「time not implemented on this platform」で panic する(RASQ のプラグインの実行環境は JS も WASI も無いので、rxing の `wasm_support`〔JS の時計〕も使えない)。wasm32 では 0 にした(`now_millis()`)。時刻はこのプラグインでは使わない。

rxing を上げるときは、新しい版を同じように写し、この 1 か所を当て直す。上流で直ったら、写しをやめて crates.io の版に戻す。

**ワークスペースの外に置く**: root の `Cargo.toml` の `exclude = ["third_party"]` で一員から外している(一員だと `cargo build` が rxing を既定の機能でも作り、機能が合わさって wasm-bindgen の import がプラグインの wasm に入る)。root の `Cargo.toml` は `rasq new` で作り直されるので、そのときは `exclude` を足し直す。あわせて写しの `chrono` は `clock`(iana-time-zone → wasm-bindgen)を外し、`std` + `now` だけにした。
