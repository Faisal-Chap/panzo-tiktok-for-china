# Panzo TikTok for China

Panzo TikTok for China is an unofficial Android project designed to help you use the international TikTok app in mainland China without swapping to an international SIM card. It adds a country picker and feed controls to TikTok. Panzo VPN handles the Android download and installation process.

## Why doesn't TikTok work in China?

The international TikTok app is unavailable in mainland China. ByteDance offers Douyin as a separate service there. [TikTok's response to the U.S. House Energy and Commerce Committee](https://docs.house.gov/meetings/IF/IF00/20230323/115519/HHRG-118-IF00-Wstate-ChewS-20230323-SD030.pdf#page=14), [Associated Press coverage](https://apnews.com/article/376f32d78861e14e65ec4bc78e808a0d).

A regular VPN may be insufficient. It can change the IP address TikTok sees, while your SIM still reports its home region. TikTok says it uses signals such as SIM card region, IP address, and device settings to estimate location. Panzo TikTok adds a country picker that changes the SIM region reported inside the patched app. You still need a network connection that can reach TikTok. [TikTok Privacy Policy](https://t.tiktok.com/legal/page/us/privacy-policy/en).

## How to download Panzo TikTok on Android

1. Open [panzovpn.com](https://panzovpn.com/) on your Android phone and install **Panzo VPN**.
2. In Panzo VPN, open **Me** and tap **TikTok** when the download is available.
3. Panzo VPN starts the download automatically and opens Android's installer. Tap **Install** if Android asks you to confirm.
4. Open **Panzo TikTok**. To choose a country, go to **Settings and privacy → Panzo TikTok** and open the region picker.

## What you can do with Panzo TikTok

- **Choose a country.** Pick the region the patched app reports for your SIM. TikTok manages your account country through its own account settings.
- **Customize your feed.** Use the quick controls for everyday changes, or open **More features** for the full set of feed and playback settings.
- **Keep both apps on your phone.** The Panzo Android build can install alongside the official TikTok app.

## What we tested

The Panzo team installed the preview on a OnePlus phone alongside official TikTok. An early device test confirmed that the region picker applied an in-app SIM-region override with a Chinese SIM active. A later signed preview update preserved the existing session and loaded the **For You** feed.

## Credits and license

[Panzo VPN](https://panzovpn.com/) contributed to Panzo TikTok's development and provides the Android download through its app. Panzo TikTok builds on [HushFeed](https://github.com/SysAdminDoc/HushFeed) by SysAdminDoc and contributors, using the Morphe patching toolchain.

The Panzo patch source is licensed under [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html). This repository contains project documentation. Panzo TikTok is an independent project unaffiliated with TikTok or ByteDance.

## Optional TLS patch

The Panzo TikTok source fork includes an optional patch that weakens TLS protections. Applying the patch increases the risk that app traffic can be intercepted.
