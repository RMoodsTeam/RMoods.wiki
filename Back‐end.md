## Possible improvements

This is a long running epic for general, small backend improvements

- [ ] Remove unncessary concats in RedditData::concat
- [ ] Add associated Result type in modules that always return the same result type
- [x]  Add documentation
- [ ] `cargo fmt` the entire project
- [ ] remove assertions from RedditConnection::new, replace with Err(T)
- [ ] Remove `#[allow(dead_code)]` from `reddit/request/mod.rs`
- [ ] Add tests where applicable
- [ ] Implement conventions for struct field privacy
- [x] Update .gitignore to include JetBrains IDE files
- [x] Declare env variables as statics in `main.rs`
- [ ] Fix malformed docs for `KindContainer` in the "Recursive case" section