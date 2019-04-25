```
romano@arch  ~/github/electrs   master ●  cargo run --release -- -vvv --timestamp --db-dir ./db
    Finished release [optimized] target(s) in 0.11s
     Running `target/release/electrs -vvv --timestamp --db-dir ./db`
Config { log: StdErrLog { verbosity: Debug, quiet: false, timestamp: Millisecond, modules: [], writer: "stderr", color_choice: Auto }, network_type: bitcoin, db_path: "./db/mainnet", daemon_dir: "/home/romano/.viacoin", daemon_rpc_addr: V6([::1]:5222), cookie: None, electrum_rpc_addr: V6([::1]:50001), monitoring_addr: V6([::1]:4224), jsonrpc_import: false, index_batch_size: 100, bulk_index_threads: 8, tx_cache_size: 10000, txid_limit: 100, server_banner: "Welcome to electrs (Electrum Rust Server)!" }
2019-04-25T23:46:32.822+02:00 - DEBUG - Server listening on [::1]:4224
2019-04-25T23:46:32.822+02:00 - DEBUG - Running accept thread
2019-04-25T23:46:32.822+02:00 - INFO - NetworkInfo { version: 150200, subversion: "/ViacoinCore:0.15.2/" }
2019-04-25T23:46:32.824+02:00 - INFO - BlockchainInfo { chain: "main", blocks: 6237330, headers: 6237330, bestblockhash: "9d1a0311e247f4ea36774117b2304d17671f06fda5247306fb041d260978c93f", pruned: false }
2019-04-25T23:46:32.824+02:00 - DEBUG - opening DB at "./db/mainnet"
2019-04-25T23:46:32.850+02:00 - INFO - listing block files at "/home/romano/.viacoin/blocks/blk*.dat"
2019-04-25T23:46:32.850+02:00 - INFO - indexing 43 blk*.dat files
2019-04-25T23:46:32.850+02:00 - DEBUG - found 0 indexed blocks
2019-04-25T23:46:34.785+02:00 - ERROR - server failed: Error: failed to parse header 01000000000000000000000000000000000000000000000000000000000000000000000000522753002939c78659b4fdc6ed56c6b6aacdc7586facf2f6ada2012ed31703e61cc153ffff011ea1473d00
Caused by: failed to fill whole buffer
Caused by: failed to fill whole buffer
```
