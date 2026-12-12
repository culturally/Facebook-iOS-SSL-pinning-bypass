<div align="center">
 
# 🔐 Facebook SSL Pinning Bypass
### Researched patched application on SSL / certificate pinning behavior in mobile applications
**Security testing & education only**

---

[![Made for Security Research](https://img.shields.io/badge/for-authorized%20research-1DB954?style=for-the-badge)](https://en.wikipedia.org/wiki/Certificate_pinning)
[![Platform](https://img.shields.io/badge/platform-iOS-000000?style=for-the-badge&logo=apple&logoColor=white)](https://www.apple.com/ios/)
[![Latest Ref](https://img.shields.io/badge/latest%20ref-Facebook%20544.0-1877F2?style=for-the-badge)](https://www.facebook.com/)

</div>

> [!NOTE]
> Modified IPAs **are** included. SSL Pinning methods are properly hooked, regarding jb detection or interest in other apps or the latest builds feel free to message me up on Telegram.

> [!TIP]
> 🚫 **No jailbreak needed** · 🚫 **No Frida needed** · 📱 **iOS only** · ⚡ **Get your private API endpoints now!**

---

## 🧵 What is SSL Pinning?

**SSL pinning** - also called *certificate* or *public-key* pinning - is a security mechanism where a client validates a server certificate / public key against a known preconfigured value instead of relying only on the CA trust chain.

It significantly raises the bar for on-path attackers performing interception, because a trusted-but-wrong certificate is still rejected by the client.

---

## 🚀 What's Included

✅ **Anti-crash / SSL-pinning Bypass Hooks** 

---

## 📥 Installation

1. Download the IPA file from the table below
2. Sideload the file (recommended: [TrollStore](https://github.com/opa334/TrollStore) or [Sideloadly](https://sideloadly.io/))
3. Set up your proxy **before** launching the app (tested only with [mitmproxy](https://mitmproxy.org/))
4. Intercept

---

## 📦 Bypassed Builds

**Bundle ID:** <code>com.facebook.Facebook</code>

| Version | Status | Tested Device | File Type | Download |
| :-----: | :----- | :----- | :-------: | :------: |
| 544.0.0 | 🆕 Latest | iOS 15.4.1 | IPA | [Download](https://github.com/culturally/Facebook-iOS-SSL-pinning-bypass/releases/download/544.0.0/Facebook544.ipa)
| 514.0.0 | ✅ Stable | iOS 15.4.1 | IPA | [Download](https://github.com/culturally/Facebook-iOS-SSL-pinning-bypass/releases/download/514.0.0/Facebook514.ipa) |
| 501.0.0 | ✅ Stable | iOS 15.4.1 | IPA | [Download](https://github.com/culturally/Facebook-iOS-SSL-pinning-bypass/releases/download/501.0.0/Facebook501.ipa) |
| 483.0.0 | ⚠️ Unstable | iOS 15.4.1 | IPA | [Download](https://github.com/culturally/Facebook-iOS-SSL-pinning-bypass/releases/download/483.0.0/Facebook483.0.0.ipa) |
| 466.0.0 | ⚠️ Unstable | iOS 15.4.1 | IPA | [Download](https://github.com/culturally/Facebook-iOS-SSL-pinning-bypass/releases/download/466.0.0/Facebook466.0.0.ipa) |

---

## 🧩 Other Apps

| Icon | App | Status |
| :--: | :-- | :----- |
| <img src="https://cdn-icons-png.flaticon.com/512/174/174855.png" width="20"> | [Instagram](https://github.com/culturally/Instagram-iOS-SSL-pinning-bypass) | ✅ Available |
| <img src="https://cdn-icons-png.flaticon.com/512/3670/3670166.png" width="20"> | [Snapchat](https://github.com/culturally/Instagram-iOS-SSL-pinning-bypass) | ✅ Available |
| ➕ | _Your app here_ | 📩 Request via Telegram |

---

## 🖼️ Evidence

<p align="center">
<img src="https://github.com/culturally/Facebook-iOS-SSL-pinning-bypass/blob/main/Screenshot%202024-06-12.png" alt="Intercepted traffic proof">
</p>

---

## 🎯 Research Goals

- 📖 Document pinning behavior at a high level
- 🛡️ Improve stability and crash-handling understanding in test environments
- 📢 Support responsible vulnerability disclosure
- 🧑‍💻 Help developers and researchers understand mobile transport security

---

## 💼 Professional Services & Custom Solutions

Are you looking for the **latest patched IPAs** or require specialized services? I offer professional, reliable solutions for your needs. 

**This Includes:**

- 🔐 **SSL Pinning Bypass:** Custom bypass solutions for iOS applications.
- 🔄 **Reverse Engineering:** Comprehensive analysis and reverse engineering of any binary or API.
- 🤖 **Bot Development:** Creation of advanced, automated bots for various platforms and customized use cases.

If you have a custom project in mind feel free to message me! I am highly active and ready to discuss your requirements.

<p align="left">
<a href="https://t.me/undecryptable" target="_blank">
<img src="https://img.shields.io/badge/💬_Let's_Talk_on_Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white&labelColor=121212&color=26A5E4&logoWidth=20" alt="Telegram" style="border-radius: 8px;"/>
</a>
</p>

---

## ☕ Buy Me a Coffee

If this project helped you, consider **buying me a coffee** — it keeps these bypasses alive and updated! ❤️

| Coin | Address |
|:-----|:--------|
| ![Bitcoin](https://img.shields.io/badge/Bitcoin-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white) | `1DebianQ5wjKFQMa82rCtaZV79gF74YeiQ` |
| ![Solana](https://img.shields.io/badge/Solana-9945FF?style=for-the-badge&logo=solana&logoColor=white) | `4a91vFCz8SjnqWiJpFuLWwWFpWdT9dZq13hG4o8icv2n` |
| ![Litecoin](https://img.shields.io/badge/Litecoin-A6A9AA?style=for-the-badge&logo=litecoin&logoColor=white) | `MFi28zedB78kaNiRpi9eBkFRTtGZNoxcWv` |

---

## ⚖️ Legal & Ethical Notice

This project is for **educational and authorized research purposes only**. Use only on applications, devices, and accounts you own or have explicit written authorization to test. The maintainer is not responsible for misuse.

---

## 📝 Disclaimer

Modified IPAs and bypassed builds are provided here as-is, for research and educational use. If Meta / Facebook or another party has concerns, contact the maintainer for correction or takedown. Please do not use this repository for unauthorized interception, credential/token capture, private API abuse, or bypass of protections on accounts or systems you do not own or have explicit permission to test.

---

## 📬 Contact

For **more apps**, **latest app versions**, **custom app requests**, or **a course on bypassing SSL pinning**, message me on Telegram:

> ### 👉 [@undecryptable](https://t.me/undecryptable) 👈

---

<div align="center">
Made for the security research community · [@undecryptable](https://t.me/undecryptable)
</div>
