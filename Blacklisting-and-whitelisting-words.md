You can blacklist/whitelist words in UI `settings->moderation`

#### Available special characters
- asterisk -> `*` - zero or more chars
- plus -> `+` - one or more chars

#### Examples
- `test*`
  - `test` - ✓
  - `test1` - ✓
  - `testa` - ✓
  - `atest` - X
- `test+`
  - `test` - X
  - `test1` - ✓
  - `testa` - ✓
  - `atest` - X
- `test`
  - `test` - ✓
  - `test1` - X
  - `testa` - X
  - `atest` - X