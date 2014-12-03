## Introduction
This document fully captures and explains all the security matters that **Appverse** takes into account when building and executing a **secure mobile application**.

All Appverse Security features could be configured separately per application.

* [Encryption Algorithms](#tag-encrypt)
* [Application Resources Protection](#tag-zip)
* [Hash Calculation](#tag-hash)
* [Jailbreak / Rooted Device Detection](#tag-break)
* [Certificates Validation](#tag-cert)

## Encryption Algorithms <a name="tag-encrypt"/>
Appverse supports [AES-256](http://es.wikipedia.org/wiki/Advanced_Encryption_Standard) ( _Rijndael_ subset) encryption and [SHA1](http://en.wikipedia.org/wiki/SHA-1) hash functions on both iOS and Android platforms. 

### iOS
On iOS, these are provided by the [CommonCrypto API](https://developer.apple.com/library/mac/#documentation/Darwin/Reference/ManPages/man3/Common%20Crypto.3cc.html#//apple_ref/doc/man/3cc/CommonCrypto) (hardware accelerated on ARMv7 and above and unaccelerated on ARM6 based devices).

Appverse wraps around existing iOS standard CommonCrypto APIs to provide the best level of performance during encryption/decryption processes on devices that support hardware acceleration. 

These security features are provided in addition to **Data Protection** features of iOS application **provisioning** (entitlements, available only for public apps on the AppStore) as we support both **Public Enterprise App Distribution** – we want to provide the strongest levels of security irrespective of the distribution target. 

See further information at [Encrypting and hashing data in iOS](https://developer.apple.com/library/mac/#documentation/security/Conceptual/cryptoservices/GeneralPurposeCrypto/GeneralPurposeCrypto.html)

### Android

On Android, encryption is provided by the [Javax Crypto](http://developer.android.com/reference/javax/crypto/package-summary.html) APIs already present in the Android SDK.

## Application Resources Protection <a name="tag-zip"/>
**ZIP files** are used to store the payload of the application – the application resources; html, css, javascripts, graphical resources, data resources, etc. – basically everything that comprises the HTML5 application and it’s logic. This means that the application has only 1 payload file within the binary instead of various resources scattered in its contents.

The contents of this ZIP are **password protected** and **encrypted** using [AES-256](http://es.wikipedia.org/wiki/Advanced_Encryption_Standard) (part of the standard ZIP algorithms and encrypted with the strongest cypher supported).

If we just embedded HTML resources to our binary, a malicious user could extract these files from the IPA file (a straightforward process using only iTunes) and inspect the contents of the HTML file and JavaScript – thus exposing potentially sensitive information and interfaces to data to a malicious users.

We wanted to add security to the payload itself, that’s why we chose to use standard ZIP files (the app does not give away that the payload is in ZIP format) and have the content password protected and encrypted using AES-256 - a malicious user would have extreme difficulty in accessing the payload and inspect the contents of files. This obviously adds an important **layer of security** that is generally not available on other multiplatform tools.

The native **UIWebView** component is used for HTML rendering and JavaScript execution. It does nothing else in terms of security. The UIWebView is provided with the content to be rendered by the platform – it is the platform that unencrypts the data when the content is requested.

### Example

For example, UIWebView is coded to request a URL, appverse://index.html [^] (or whatever) and the platform retrieves the content from the ZIP, unencrypts on-the-fly and provides the resource to the view for rendering. Pretty much the same as you would have on any http server paradigm only that this process occurs within the application itself locally. It is also worth noting that we use the standard UIWebView implementation and, as such, viewing of source from the UIWebView itself is impossible during runtime. This ensures that the source content is never exposed to the user. 

## Hash Calculation <a name="tag-hash"/>
After the binary portions of the application are compiled a **[SHA1](http://en.wikipedia.org/wiki/SHA-1) hash** is sourced from the binaries – thus a fingerprint of the binary. It is this password hash that is used to ZIP, password protect and encrypt the HTML application and resources.

This hash is evidently different each time the application is build, thus, the hash is always different and **only known during build time**. When the app is executing, this hash is once again sourced from the binaries of the app in order to access the payload.

Therefore, if the binary contents are tampered, the hash will no longer match and the application will be unable to access the ZIP files.

Decompilation and recompilation of the binary (extremely difficult) will always yield a binary that is different – therefore, again, the hash would not match.

The exercise is to make it extremely difficult for a malicious user to tamper with the application and, even if this is achieved, they would still be faced with authentication mechanisms that are server based and out of the reach of any reverse engineering.

## Jailbreak / Rooted Device Detection <a name="tag-break"/>

> Update: more information here: **[Appverse Mobile Security](../../blob/master/SECURITY.md)**

Appverse jailbreak/rooted detection is implemented by performing some checks at system level. There is no native function that could check this information, so custom checks needed to be implemented. 

Appverse custom checks cover all the known practices used in detecting jailbreak devices and the usual workarounds hackers used to bypass those checks. In addition, those checks are different depending on the mobile platform in evaluation.

As soon as new "break practices" come up we will incorporate the corresponding detection checking to our **Security API**.

### iOS
Appverse performs 2 checks on the iOS platform:

1. The existence of a Cydia application and the existence of an specific path location that jailbroken devices use to perform initial dumps.
2. The access privileges the application has over restricted folders.

### Android
Appverse performs 3 checks on the Android platform:

1. The existence of some specific build tags on the ROM (Vendor ROMs do not have those on them) 
2. The existence the Superuser application.
3. The execution of a process with super user privileges.

## Certificates Validation  <a name="tag-cert"/>
The Appverse platform is providing certificates validation as part of its core development.

Each time an application performs an external connection, through the **I/O Services API**, the server certificate is validated. The external request is aborted for non validated certificates.

The validation includes the following steps, and reports an error if any of these checks fail:

* Validates certificate's dates and/or **expiration**.
* Checks that the certificate is not **self signed**.
* Validates that it is **issued** to the requested URL.; checking certificate's common name or issuer (preventing "man-in-the-middle" attacks).
* Checks that certificate is issued by a **trusted CA root**.
* Checks that this certificate is not revoked via [OCSP](http://es.wikipedia.org/wiki/Online_Certificate_Status_Protocol) (revocation list [CRL](http://es.wikipedia.org/wiki/Lista_de_revocaci%C3%B3n_de_certificados) is not used in Appverse due to its deficiencies and the more time spent in its validation).
* Checks that certificate **chain** does not have any contradition (end certificate, intermediate certificates and root certificate are all aligned).

The validation process adds a connection time overhead that is mitigated by the usage of an internal **cache**. Certificates successfully validated, are stored in this memory cache for **10 minutes** keyed by a hashcode. Subsequent requests with the same server certificate (certificate hashcode is checked) won't perform again the validation during cached certificate expiration.

### iOS
On iOS, these validations are provided by the [ Bouncy Castle Crypto APIs ](http://www.bouncycastle.org/) (C# subset).

### Android
On Android, certificates validations are provided by the [Spongy Castle](http://rtyley.github.com/spongycastle/).

BouncyCastle has both C# libraries and Java libraries; but Android ships with a cut-down version of BouncyCastle called SpongyCastle. It is unadvised to use BouncyCastle for Android, instead we used SpongyCastle since the use of BouncyCastle could come in conflict with the SpongyCastle loader.