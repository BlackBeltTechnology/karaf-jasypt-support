# AGENTS.md — `src/main/java/hu/blackbelt/karaf/jasypt/commands`

Apache Karaf shell commands (`jasypt:*` scope) and their option completers for the Jasypt support bundle. Each command is an `@Service` `Action`; completers implement `Completer`.

| File | Purpose |
| --- | --- |
| `Decrypt.java` | Karaf command `jasypt:decrypt <text>` in `Decrypt`: decrypts with `StandardPBEStringEncryptor`. Uses `--password`, else the env var `ENCRYPTION_PASSWORD` (named by constant `DEFAULT_ENCRYPTION_PASSWORD_ENV_NAME`). `--outputType` defaults to `OutputTypeCompleter.BASE64`. Prints `Decrypted value is:`. |
| `Digest.java` | Karaf command `jasypt:digest <text>` in `Digest`: prints a digest, or with `--digest` prints `Validation result:` via `matches`. Options `--algorithm` (default `SHA`), `--saltSize`, `--iterations`. The `text` argument help says "Text to encrypt". |
| `DigestAlgorithmCompleter.java` | Completer for `Digest --algorithm`: offers each name from `AlgorithmRegistry.getAllDigestAlgorithms()`, read on every `complete` call. |
| `Encrypt.java` | Karaf command `jasypt:encrypt <text>` in `Encrypt`: same options and password rules as `Decrypt`, calls `encryptor.encrypt`. Its body duplicates `Decrypt` rather than sharing code. |
| `Info.java` | Karaf command `jasypt:info` in `Info`: prints the digest and PBE algorithm lists from `AlgorithmRegistry`. Takes no options. |
| `OutputTypeCompleter.java` | Completer for `--outputType`: offers `HEXADECIMAL` and `BASE64`. `BASE64` is the typo value `bas64`, which `Encrypt` and `Decrypt` use as default. |
| `PBEAlgorithmCompleter.java` | Completer for `Encrypt` and `Decrypt --algorithm`: offers each name from `AlgorithmRegistry.getAllPBEAlgorithms()`. Suppresses `checkstyle:AbbreviationAsWordInName`. |
