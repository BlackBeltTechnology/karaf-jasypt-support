# AGENTS.md — `src/main/java/hu/blackbelt/karaf/jasypt/services`

OSGi configuration service that registers the default Jasypt `StringEncryptor` for the Karaf Jasypt support bundle. Configured through the `Default StringEncryptor configuration` metatype.

| File | Purpose |
| --- | --- |
| `DefaultStringEncryptorConfig.java` | OSGi component `DefaultStringEncryptorConfig` (`ConfigurationPolicy.REQUIRE`). `start` registers a `StringEncryptor` with `SERVICE_RANKING` `Integer.MAX_VALUE`; `stop` unregisters it. Password order: `encryption_password`, then `encryption_passwordFile`, then `encryption_passwordEnvName`. A failed file read logs and sets a `null` password. `encryption_passwordEnvName` is described as an algorithm. |
