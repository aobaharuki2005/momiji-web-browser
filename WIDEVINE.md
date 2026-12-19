# Guides on activating Widevine 

Applied for: 
- Momiji-Stable v153.0.9-2.esr-mj and later
- OS X 10.7 - macOS 10.14

## 1. For anyone having installed OpenWV with `openwv-patcher-for-momiji.zip` before.

**Step 1:** Make sure you have upgraded to Momiji-Stable v153.0.9-2.esr-mj and later. Also, Momiji needs to have been quitted.

**Step 2:** Replace OpenWV with stock Widevine plugin

First, open Momiji's **Add-on Manager** page > **Plugins** > **Widevine Content Decryption Module provided by Google Inc.**

![alt text](img/openwv-to-stock-widevine-1.png)

Then, press **Checks for updates**

![alt text](img/openwv-to-stock-widevine-2.png)

Momiji will download latest stock Widevine plug-in and replace OpenWV with it. 
After updating, it will back to the **Plugins** page. Open **Widevine Content Decryption Module provided by Google Inc.** again to check.

![alt text](img/openwv-to-stock-widevine-3.png)

If you see version 4.x like in this image, stock Widevine has been updated successfully. Now we proceed to activate it.

![alt text](img/openwv-to-stock-widevine-4.png)

## 2. Activate stock Widevine for Momiji

**Step 1:** open [Widevine VMP Lab](https://castlabs.github.io/wv-vmp-lab/)

![alt text](img/widevine-1.png)

**Step 2:** click on **Load content** button.

![alt text](img/widevine-2.png)

It will take about 20-30s or more depending on your Mac strength. If you see the following `PLATFORM_SOFTWARE_VERIFIED` respond, then you have successfully activated stock Widevine with VMP grade playability.

![alt text](img/widevine-3.png)

In case of any bugs, please report it in the Issue section of the GitHub repo.

Illustration of Spotify playing on Mavericks:

![alt text](img/widevine-4.png)