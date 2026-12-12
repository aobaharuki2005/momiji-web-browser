> [!NOTE]
> Guide to verify the authenticity of Momiji package:
> 1. Install [signify](https://ports.macports.org/port/signify/) using Macports
> 2. Download Momiji project's public verification key. You only need to download once as it is not intended to change, except for an incident which causes my secret key to be compromised or leaked.
> ```bash
> curl -LO https://raw.githubusercontent.com/aobaharuki2005/momiji-web-browser/refs/heads/master/momiji.pub
> ```
> If you get `curl: (35) error:1407742E:SSL routines:SSL23_GET_SERVER_HELLO:tlsv1 alert protocol version`, then proceed to [this link](https://github.com/aobaharuki2005/momiji-web-browser/blob/master/momiji.pub) and download it manually.
>
> 3. Download both the package and its signature file into the same `<path>`, then verify it using the following command:
> ```bash
> cd <path>
> # Replace /path/to/momiji.pub with your actual path
> signify -V -p /path/to/momiji.pub -m <file_name>.zip -x <file_name>.zip.sig
> ```
> Say, if you want to verify `Momiji-Stable-153.6.0_macOS10.07-10.11.zip`:
> ```bash
> signify -V -p ~/Desktop/momiji.pub -m Momiji-Stable-153.6.0_macOS10.07-10.11.zip -x Momiji-Stable-153.6.0_macOS10.07-10.11.zip.sig
> # Valid:
> Signature Verified
> 
> # Invalid / Tampered:
> signify: signature verification failed

---
> [!TIP]
> **EXPERIMENTAL:** For **OS X 10.7-10.11** users, if you need to restore DRM functionally (partially), following these steps:
> 1. Download the file `openwv-patched-for-momiji.zip` and unzip it. 
> 2. Run the following commands in your terminal (replace `/path/to/...` with your actual path):
> ```sh
> cd /path/to/extracted/openwv-patched-for-momiji
> ./install.sh
> ```
> This script will copy `libwidevinecdm.dylib`, `libMacportsLegacySystem.B.dylib` and `user.js` to proper locations in your profiile folder, which effective overrides proprietary, unusable Google Widevine CDM plugin with patched OpenWV CDM plugin.
> - **Working:** basic DRM media tests in https://bitmovin.com/demos/drm/ and https://www.nuevodevel.com/nuevo/showcase/drm. I am not able to test Amazon Prime and Netflix due to lack of such premium accounts. Try it yourself.
> - **NOT working:** Spotify and VMP-required (Verifiable Media Path) services. Those services require both browser and Widevine CDM to be (authentically) codesigned and (technically) untampered, which is infeasible for such a backport project like this. Not until there is an effective spoofing approach will those services work with Momiji. 
>      - In such cases, consider alternatives such as TigerTunes (premium Spotify only), Spotifast (Premium Spotify only) or install a Windows virtual machine to enjoy media contents with limited qualities.
> 
> **For 10.12-10.14 users,** you don't need these steps since stock Widevine plugin still supports your targets officially without any extra tricks. However, the execption is Spotify and VMP-required services, which still fails in this case the Widevine plugin is intact but the browser has been modified. You can install Firefox 115 ESR alongside Momiji so as to have those services work.

---

> [!TIP]
> Something you can try to optimize your Momiji experience on old platforms:
> - Betterfox: https://github.com/yokoffing/Betterfox. Optimize Momiji/Firefox by overriding some default settings values with customized `user.js`.
> - Vorapis V3: https://addons.mozilla.org/en-US/firefox/addon/v3-get-old-youtube-layout/. Get old Youtube appearances which reduces CPU and GPU load considerably.
> - Enhanced h264ify: https://addons.mozilla.org/en-US/firefox/addon/enhanced-h264ify/. Allow you to choose preferred video codes to play on Youtube. H264 is most preferrable for old devices, however this may not work for all clips, especially new high-quality one. 

# Source code
- Momiji: https://github.com/aobaharuki2005/firefox/tree/v153.8.0esr-mj
- OpenWV: https://github.com/aobaharuki2005/openwv/tree/v1.1.4-patched