# Dex2C Studio

On-device Android app protector for converting Dalvik methods into native libraries directly on your phone.

## Preview

![Dex2C Studio Preview](preview.jpg)

## Features

- **Package Support**: Works with `.apk`, `.xapk`, `.apks`, and `.aab` files.
- **Class Picker & Filter Rules**: Browse packages and classes visually or write custom include/exclude rules, with live matched method counts.
- **Multi-ABI & Optimization**: Target `arm64-v8a`, `armeabi-v7a`, `x86_64`, or `x86` with `-O0`, `-O1`, or `-O2`.
- **Automatic Repackaging & Signing**: Outputs install-ready signed packages (APK v1/v2/v3 and AAB JAR signing), preserving existing `Application` classes and `AppComponentFactory` components.
- **Load-Time Dynamic Protections**:

  - **Dynamic Signature Verification**
  
  - **Encrypt Strings & Loader**: Encrypts the native string pool and JNI loader strings, decrypting them at library load time.
  - **Encrypt VM Bytecode**: Encrypts per-method VM instructions and try-catch tables on load.
  - **Encrypt Resolver Tables**: Encrypts method, field, type, and native register tables on load.
  - **Hide Native Symbols & Dynamic Registration**: Strips `.symtab` and exports only `JNI_OnLoad`, registering converted methods dynamically via `RegisterNatives`.
  - **Customizable Loader & Native Lib**: Configure the injected loader class, output `lib<name>.so` name, and ART-safe method filtering (skip `<init>` constructors and synthetic methods).
- **Signing Keystore Manager**:
  - **Built-in Default Key**: Ready-to-use bundled PKCS#12 signing identity out of the box.
  - **Create New JKS Keystores**: Generate self-signed X.509 certificates and JKS keystores on-device with custom alias, DN fields, validity (1–100 years), and passwords.
  - **Import, Inspect & Export**: Import `JKS`, `PKCS#12` (`.p12`/`.pfx`), or `BKS` keystores, inspect aliases and certificate details (SHA-256, validity, key algorithm), switch active identities, and export or convert formats with encrypted credential storage.
- **Per-ABI Release Builds**: Release builds split APKs by architecture automatically.

## Community & Updates

- Telegram: https://t.me/AndroidReverseTool

## Disclaimer

Dex2C Studio is intended for legitimate use only — protecting apps you own or are authorized to modify, against reverse engineering, tampering, and piracy. It must not be used to obfuscate, protect, or distribute malware or any other unlawful software. Users are solely responsible for how they use this tool; the developer(s) accept no liability for misuse.
