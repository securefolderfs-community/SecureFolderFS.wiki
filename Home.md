## Welcome to SecureFolderFS
SecureFolderFS is a privacy-first data protection tool that allows you to create encrypted file containers — called vaults — which behave like regular folders or drives on your device. These vaults protect your sensitive data through modern cryptographic algorithms while remaining easy, transparent to access and use across platforms like Windows, macOS, Linux, Android, and iOS.

Vaults are encrypted locally, and their content is never sent or synced unless you do so yourself, giving you full control over your data.

### Creating new vaults
1. **Adding a new vault**<br/>
   The first step to using the app is to create a new vault:
   - **Desktop**: Click the "Add new vault" button from the main screen or the sidebar.
   - **Android**: Tap the "+" (plus sign) button on the main screen.
   - **iOS**: Tap the three-dot menu in the navigation bar and select "Add new vault."

2. **Choosing a location**<br/>
   Next, select where you want your vault to be stored:
   - Create a new folder in your preferred storage location.
   - Select an empty folder to prevent conflicts or unexpected behavior.

> ![TIP]
> Once a vault is created in a folder, it will populate that folder with encrypted files and configuration data.

3. **Entering your credentials**
   After selecting a location, you’ll be prompted to set your login credentials for the vault. You can also select from multiple supported authentication methods (e.g., password, biometrics, hardware tokens), which can be configured later in Vault Properties.

   At this step, you can also configure your preferred encoding, name, and data encryption ciphers from this stage. If you're unsure, we recommend keeping the default options. Once set, those settings cannot be later changed without recreating the vault.

4. **Storing the recovery key**
   Once the vault has been successfully created, you will be shown a Recovery Key. This is your last-resort method to regain access to the vault if you forget or lose your credentials. Store it in a secure place, as losing it will lock you out of your vault. For more information, refer to the "Handling of Recovery Keys" section in the Security Considerations section.

### Unlocking your vault
From the vault list, locate and select the vault you want to unlock. On the login screen, enter the credentials you previously configured. Alternatively, you can unlock the vault by clicking the "More options" button and entering the Recovery Key associated with that vault.

Once unlocked, a virtual storage directory will appear where you can securely store your files. If the directory does not open automatically, click the "View vault" button to access it.

> ![TIP]
> All files are transparently decrypted in memory as you use them. They remain fully encrypted at rest on disk at all times.

> ![NOTE]
> On Android and iOS, you can view your files in the built-in file browser or in the OS's Files app.

> ![WARNING]
> To ensure your files are encrypted, they must be placed inside the virtual storage directory. Files placed directly into the folder where the vault was created, or inside the "content" folder, will not be encrypted and potentially lead to data corruption.


## Authentication Methods

SecureFolderFS offers a range of authentication methods to suit your preferences. In addition to configuring a primary credential, you can optionally set up two-factor authentication or complement your primary login method (see *Complementing Primary Credentials* below).

### Available Login Methods
Supported authentication methods include:
- Password
- Key file
- Windows Hello
- Android Biometrics
- Apple Face ID, Touch ID
- YubiKey (coming soon)

### Complementing Primary Credentials (*coming soon*)
For added convenience, you can set up an alternative authentication method to use alongside your primary one. To enable this, choose your preferred secondary method and select the "Complementation" checkbox. You will then be able to log into your vault using either method.

### Cryptographic Keys Preservation
Be aware that disabling or modifying biometric authentication methods through your system settings may invalidate associated cryptographic keys, making vault access impossible without recovery:

- **Windows Hello** – Changing or disabling Windows Hello in your system settings will invalidate stored keys in the Trusted Platform Module (TPM), preventing vault access.


- **Apple Face ID, Touch ID** – Modifying these settings will invalidate keys stored in the Secure Enclave, locking you out of your vault.


- **Android Biometrics** – Adjusting biometric settings may invalidate keys in the Android Keystore System, resulting in loss of vault access.

> ![IMPORTANT]
> To avoid these issues, either remove the associated authentication method beforehand from 'Vault Properties' or use your Recovery Key to reset your credentials.

## Security considerations
This section outlines key security practices and features you should be aware of when using the app.

### Handling of Recovery Keys
When you create a new vault, a private, unique, and immutable Recovery Key is generated. This key is used exclusively to regain access to that specific vault and can be used at any time to recover or reset your associated credentials.

It is strongly recommended that you securely save, print, or write down the Recovery Key and store it in a safe location. Alternatively, you may store it on an external device such as a USB drive — ensuring in all cases that only you have access to it.

> ![NOTE]
> If a Recovery Key is ever compromised, you must create a new vault, which will generate a new Recovery Key.

> ![WARNING]
> If you lose your Recovery Key, you will not be able to regain access to your vault in case you lose or forget your credentials. Data recovery is impossible without the recovery credentials.

### Protecting Access Credentials
In addition to Recovery Keys, the security of your access credentials is critical. Use strong, unique passwords for each vault and avoid reusing passwords across different services. Where supported, enable biometric authentication or hardware keys to enhance security.

Never share your login credentials with anyone. The application does not store plaintext passwords, and even developers cannot retrieve your vault contents without your attestation.

## Migrating Vaults
Before a vault is unlocked, its configuration files are read — including the version it was created with. If the vault uses outdated features, a migration prompt will appear. You can then choose to migrate the vault to the next major version by entering your credentials within the app.

> ![WARNING]
> Migrating a vault will modify its configuration files and, in some cases, the encrypted data itself. Always create a backup before starting the migration process.

### Proceeding with Migration
To access your vault, its configuration version must match the format supported by SecureFolderFS. If migration is available, you must complete it to continue. Alternatively, you can downgrade to an older version of SecureFolderFS that supports your current vault format.

If the app cannot read the vault configuration and does not offer a migration option, you may be using an outdated version of SecureFolderFS. In that case, please update to the latest version.

### New features in Vault V3
Added support for Base4K name encoding to combat long file names
Added support for the Recycle Bin feature
Added support for Android Biometrics authentication
Added support for Face ID and Touch ID authentication
Added support for complementing the configured first-stage authentication method
Dramatically improved unlocking performance thanks to adjusted Argon2id KDF parameters

### New features in Vault V2
Added support for Key File authentication
Added support for Windows Hello authentication
Added support for the second-stage login method

## File System Providers
SecureFolderFS supports a variety of file system providers, enabling flexible integration across platforms. By default, the application automatically selects the most suitable provider when unlocking a vault based on the current platform. However, you can override this behavior by choosing a preferred file system provider in the application settings.

### Windows
- WebDAV Server
- Dokany - Requires Dokany v2.3.0 or later to be installed manually
- Windows Projected File System - coming soon

### Linux
- WebDAV Server
- FUSE

### macOS
- WebDAV Server
- FUSE for macOS - coming soon

### Android
- Built-in file browser
- Android Storage Access Framework (SAF) via `DocumentsProvider`

### iOS
- Built-in file browser
- iOS File Provider via `NSFileProviderExtension`

> ![NOTE]
> On Android and iOS, users can browse their files using both available methods. However, choosing a different preferred file system provider is not supported on these platforms.

### Comparing File System Features
| Platform | File System Provider           | Performance | Integration | Setup Effort | Recommended Use Case                            |
|----------|-------------------------------|-------------|-------------|---------------|--------------------------------------------------|
| **Windows**  | WebDAV                        | ★★☆☆☆       | ★★★☆☆       | ★☆☆☆☆         | Quick access with minimal setup                 |
|          | Dokany                        | ★★★★☆       | ★★★★★       | ★★★☆☆         | Full-featured access with higher performance    |
|          | Projected File System (soon)  | ★★★★★       | ★★★★★       | ★★☆☆☆         | Future default for performance and integration  |
| **Linux**    | WebDAV                        | ★★☆☆☆       | ★★★☆☆       | ★☆☆☆☆         | Lightweight, simple environments                |
|          | FUSE                          | ★★★★☆       | ★★★★★       | ★★★☆☆         | Advanced setups with heavy usage                |
| **macOS**    | WebDAV                        | ★★☆☆☆       | ★★★☆☆       | ★☆☆☆☆         | Basic file operations                           |
|          | FUSE for macOS (soon)         | ★★★★☆       | ★★★★☆       | ★★☆☆☆         | Improved experience once available              |
| **Android**  | Built-in File Browser         | ★★★☆☆       | ★★★★☆       | ★☆☆☆☆         | Best for most users; seamless in-app experience |
|          | SAF via DocumentsProvider     | ★★☆☆☆       | ★★★★★       | ★☆☆☆☆         | When system-wide access is required             |
| **iOS**      | Built-in File Browser         | ★★★☆☆       | ★★★★☆       | ★☆☆☆☆         | Default for typical in-app usage                |
|          | iOS File Provider             | ★★★★☆       | ★★★★★       | ★☆☆☆☆         | When system-wide access is required   |


