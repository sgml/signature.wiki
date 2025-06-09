The Chromium developer how-tos and Group Policy presentations outline all of these:

# USB Installer
* https://support.google.com/chromeosflex/answer/11541904
* https://support.google.com/chromebook/answer/1080595
* https://support.google.com/chromeosflex/answer/11542901

## Installer Creation

* Download ChromeOS
* Format the USB drive
* Run: `sudo dd if=/home/think/Downloads/chromeos_16002.51.0_reven_recovery_stable-channel_mp-v6.bin of=/dev/sda1 bs=4M status=progress`

# File System
* [How to Run Google Chrome OS From a USB Drive](https://www.makeuseof.com/tag/download-google-chrome-os-and-run-on-a-real-computer/)
* [Chrome Group Policy](http://www.scribd.com/doc/163766676)
* [Chrome Answers](https://support.google.com/chrome/a/answer/6350036#Policies)
* [Getting Around the Chromium Source Code Directory Structure](http://www.chromium.org/developers/how-tos/getting-around-the-chrome-source-code)
* [Chrome Windows Build](https://chromium.googlesource.com/chromium/reference_builds/chrome_win/+/master)
* [Troublesome DLLS](https://code.google.com/p/chromium/codesearch#chromium/src/content/common/sandbox_win.cc&q=ktroublesome&sq=package:chromium&type=cs&l=43)
* [Inappropriate DLL load addresses](https://code.google.com/p/chromium/issues/detail?id=321626)
* https://www.chromium.org/chromium-os/developer-guide/using-sdk-standalone
* https://developers.chrome.com/apps/migration
* https://www.chromium.org/chromium-os/developing-apps-on-your-chromium-os-device
* https://support.google.com/chromebook/answer/183101?hl=en
* https://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices
* http://kaleb.horns.by/comp/os/chrome/ssh-keys/

# Alternative OS
* https://www.makeuseof.com/tag/diy-chromebook-chromebox/
* https://www.makeuseof.com/tag/install-windows-programs-on-chromebooks/

# Firebug Lite
* https://downloads.tomsguide.com/Firebug-Lite,0301-26393.html
* https://cdnjs.cloudflare.com/ajax/libs/firebug-lite/1.4.0/firebug-lite.js

# Zoom
https://support.zoom.us/hc/en-us/articles/201974323-Using-the-Zoom-Chrome-Extension

# Print
* https://www.amplifiedit.com/google-cloud-print/

# APK Emulators
* https://chrome.google.com/webstore/search/android?_category=apps
* https://theqalead.com/tools/best-android-emulator/

# C202
* https://www.ifixit.com/Wiki/Asus_Chromebook_C202_Troubleshooting
* https://www.ifixit.com/Document/2289/.pdf
* https://www.ifixit.com/Teardown/Asus+Chromebook+C202+Teardown/57992
* https://chromium.googlesource.com/chromiumos/platform/factory/+/HEAD/setup/NETBOOT.md

# Pixel C
* https://en.wikipedia.org/wiki/Pixel_C

# Keyboard Shortcuts

https://support.google.com/docs/answer/181110

https://developers.google.com/web/updates/2019/03/devtools

https://developers.google.com/web/tools/chrome-devtools/shortcuts

https://www.dummies.com/computers/pcs/turning-chromebooks-shortcut-keys-into-function-keys/

https://support.google.com/chromebook/answer/6320705?hl=en

https://www.computerhope.com/shortcut/chromebook.htm

# DHCP
Manual IP => Reserve MAC => Remove manual IP

chrome://system => ifconfig => expand => wlan0

https://framebyframewifi.net/2016/05/10/chrome-os-wifi-diagnostics/

https://support.google.com/a/answer/2634553?hl=en

https://support.google.com/wifi/answer/6274660?hl=en

https://support.google.com/wifi/answer/6274503#when

https://www.reddit.com/r/chromeos/comments/9rv9vk/smb_shnaring_on_chrome_os_ive_been_waiting_for_this/

https://chromium.googlesource.com/chromium/src/+/HEAD/android_webview/docs/net-debugging.md

https://bugs.chromium.org/p/chromium/issues/detail?id=377990

# Preferences JS
* https://support.google.com/chrome/a/answer/187948?hl=en
* https://www.chromium.org/developers/design-documents/first-run-customizations


Here's a partial rundown:

<pre>

:: All Chrome processes.
chrome.exe      	
icudt.dll               

:: Browser processes only.
chrome.dll            

:: Renderer processes.
ffmpegsumo.dll

:: GPU process only.
libegl.dll
libglesv2.dll
d3dcompiler_43.dll  
d3dcompiler_46.dll  

:: PLugins.
ppgooglenaclpluginchrome.dll

:: Chrome frame.
chrome_frame_helper.dll
npchrome_frame.dll
</pre>


## GSuite
### Account Lockout
* https://support.google.com/accounts/answer/40695?hl=en

### GMail

* To use HTML mode, ust the following URL: https://support.google.com/mail/answer/15049?ctx=gmail

* To make an email alias:
  * Or add a plus sign before the at-sign, such as bar++@gmail.com

### Sheets
* Function Reference: https://support.google.com/docs/table/25273?hl=en&ref_topic=3105472
Use CONCAT, INDIRECT and ROW to get the value of a column in the current row and concat it with a string to create a dynamic column:

```
=CONCAT(INDIRECT(CONCAT("A", ROW())),"@example.org")
```

### Google Apps Scripts
| Module Name      | Description                                                                      | Key Dependencies                    | GitHub URL                                                  |
|------------------|----------------------------------------------------------------------------------|-------------------------------------|-------------------------------------------------------------|
| md2googledocs    | A tool for converting Markdown files into Google Docs documents via the Google Docs API. Its README explains how it leverages Google Docs, and its package.json includes both `googleapis` and `google-auth-library`. | googleapis, google-auth-library     | [github.com/rupambhatt/md2googledocs](https://github.com/rupambhatt/md2googledocs) |
| gdocs2md         | A module that retrieves Google Docs documents using the Google Docs API and converts them to Markdown. The README describes its Google Docs integration, and its package.json cites `googleapis` as a dependency along with `google-auth-library` for authentication. | googleapis, google-auth-library     | [github.com/burke-software/gdocs2md](https://github.com/burke-software/gdocs2md) |

### Docs

* If there are a lot of pages, use the table of contents function to organize your thoughts

* If there are internal links, use the bookmark function to emulate footnotes

* If there are embedded images, save as PDF to zoom in

* If ther need to be variables, use a macro or embed a sheet with the variable in a cell

https://webapps.stackexchange.com/questions/58965/is-there-a-way-to-insert-today-s-date-into-a-google-docs

https://support.google.com/docs/answer/45893?co=GENIE.Platform%3DAndroid&hl=en

https://support.google.com/docs/answer/45893

https://wordpress.com/support/google-docs/

### Admin

"g suite" "admin" reseller partner licenses

https://www.reddit.com/r/k12sysadmin/

https://www.amplifiedit.com/gfe-collaboratives/

https://support.google.com/a/table/7539891?hl=en

https://learning.getpostman.com/docs/postman-enterprise/sso/saml-gsuite/

https://community.spiceworks.com/cloud/g-suite

http://listserv.educause.edu/scripts/wa.exe?A1=ind1912&L=GOOGLEGSUITE

https://developers.google.com/chart/interactive/docs/basic_load_libs

https://gsuite.google.com/marketplace/app/data_connector_for_salesforce/857627895310

https://gsuite.google.com/marketplace/app/google_apps_script/629453589428

https://sites.google.com/site/scriptsexamples/tools-for-google-sites/responsive-youtube-video-gadget

https://ctrlq.org/dev/google-apps-script

https://www.gamasutra.com/blogs/ChristopherPfeiffer/20170418/296193/Using_Google_Action_Script_to_create_highly_collaborative_dev_tools.php

https://www.lucidchart.com/techblog/2017/12/07/6-deadly-sins-google-apps-script-add-on/

https://codelabs.developers.google.com/codelabs/apps-script-intro/#0

https://geeksperhour.com/hire/google-apps-script-developer/

https://www.benlcollins.com/apps-script/google-apps-script-beginner-guide/

https://ctrlq.org/

https://webapps.stackexchange.com/questions/33263/force-users-to-update-password-every-3-months-for-google-apps

https://webapps.stackexchange.com/questions/26795/automated-solution-to-delete-certain-gmail-messages-older-than-n-days

## CRX
https://developer.chrome.com/extensions/linux_hosting

https://developers.chrome.com/apps/migration

## Marketplace

https://developers.google.com/gsuite/add-ons/concepts/types#g_suite_add-ons
https://www.upwork.com/o/jobs/browse/skill/chrome-extension/?client_hires=0

https://www.upwork.com/freelance-jobs/google-apps-script/

https://chrome.google.com/webstore/detail/dinoactivator/jlmpofjcnelpgghfboodiebaoiidghlc

https://chrome.google.com/webstore/detail/server-details/bdjdcpoklgpglobffdadmmjcgbknmkfh

https://medium.com/@firt/google-play-store-now-open-for-progressive-web-apps-ec6f3c6ff3cc

https://chrome.google.com/webstore/detail/cloud-browser/kmomimblkpkjeilfbkinoonalgiejlcl

https://chrome.google.com/webstore/detail/google-apps-script-github/lfjcgcmkmjjlieihflfhjopckgpelofo

https://chrome.google.com/webstore/detail/passwordstate/appojfilknpkghkebigcdkmopdfcjhim

https://chrome.google.com/webstore/detail/arcgis-enterprise-search/nbaiplmiafhjcmaippbijnacfdmpnnha

## Developer Mode / Unpacked Extensions
* https://solomonvictorino.com/reloading-unpacked-chrome-extensions-on-save-from-anywhere/
* https://webkul.com/blog/how-to-install-the-unpacked-extension-in-chrome/
* https://willschenk.com/articles/2019/setting_up_chromebook/
* https://chromium.googlesource.com/chromiumos/docs/+/master/developer_mode.md
* https://dev.chromium.org/chromium-os/developer-information-for-chrome-os-devices/workaround-for-battery-discharge-in-dev-mode
* https://www.wikihow.com/Category:Chromebook
* https://www.techjunkie.com/change-mac-address-chromebook/

## Linux Mode
* https://support.google.com/chromebook/answer/9145439?hl=en
* https://www.omgubuntu.co.uk/2018/08/chrome-os-69-linux-for-chromebooks
* https://chromium.googlesource.com/chromiumos/docs/+/master/containers_and_vms.md#Overview

## Crosh
* https://alexsurkov.medium.com/hidden-gem-of-chromium-accessibility-d0c38e0210b0
* https://chromium.googlesource.com/chromiumos/platform2/+/master/crosh/README.md
* https://support.google.com/chromebook/answer/3463300?hl=en
* https://www.dell.com/support/article/en-us/sln293879/using-the-crosh-diagnostics-on-your-dell-chromebook?lang=en
* https://www.chromestory.com/2011/05/how-to-access-chromebooks-native-sounds-manager-alsamixer/
* https://www.makeuseof.com/tag/terminal-commands-chromebook/
* https://chrome.google.com/webstore/detail/crosh-window/nhbmpbdladcchdhkemlojfjdknjadhmh

## DHCP
DHCP Lookup Failed Troubleshooting:
* Is DHCP open to new connections?
* Is the MAC address reserved?
* Is the network adapter compatible with the router?

## Packet Capture/Dongle/Network Diagnostics
* https://framebyframewifi.net/2016/05/10/chrome-os-wifi-diagnostics/
* https://support.google.com/chromebook/answer/3463300?hl=en
* https://bugs.chromium.org/p/chromium/issues/detail?id=377990

## Native Client
* https://developer.chrome.com/native-client/io2014
* https://developer.chrome.com/native-client/devguide/coding/nacl_io
* http://docs.nwjs.io/en/latest/For%20Users/Advanced/Use%20NaCl%20in%20NW.js/
* https://github.com/electron/electron/issues/12712

## Animation and Coding
* http://thehelpfulartteacher.blogspot.com/2018/09/can-you-create-animations-with.html
* https://www.mrerdreich.com/resources
* ide editor chromebook -linux -beta site:google.com

## Troubleshooting
* https://support.google.com/chromebook/answer/6309225?hl=en
* https://bugs.chromium.org/p/chromium/issues/detail?id=377990
* http://www.pocketables.com/2013/03/how-to-use-change-the-dns-settings-on-your-chromebook-and-use-googles.html
* https://support.opendns.com/hc/en-us/articles/228006847-Configuration-for-Chromebook-OS

## Social Sign-On
* https://support.google.com/a/search?q=oauth2&from_promoted_search=true
* https://support.google.com/workspacemigrate/answer/9222992
* https://workspaceupdates.googleblog.com/

## FlintOS/CloudReady
* https://www.electromaker.io/blog/article/flint-os-vs-chromium-os-vs-cloudready-which-chrome-os-is-best
* https://www.chromestory.com/2019/07/eol-chromebook-install-cloudready/

## References
* https://www.google.com/search?q=offline+androidget+in-app-purchases+site:chrome.google.com&ei=IoKqW7CEI4_W5gL6iomQBw&start=150&sa=N&biw=1280&bih=588
* https://developers.google.com/appmaker/getting-started/faq#am_access
* https://developers.google.com/apps-script/guides/content
* https://developers.google.com/apps-script/api/
* https://www.chromebeat.com/search
* https://www.chromium.org/developers/telemetry/running-telemetry-on-chrome-os
* https://www.chromium.org/chromium-os/tips-and-tricks-for-chromium-os-developers
* https://www.chromium.org/chromium-os/tips-and-tricks-for-chromium-os-developers
* https://www.chromium.org/chromium-os/developer-guide/chromium-os-sandboxing
* https://www.chromium.org/chromium-os/chromiumos-design-docs/recovery-mode
* https://www.chromium.org/chromium-os/chromiumos-design-docs/network-portal-detection
* https://support.google.com/chromebook/answer/1080595
* https://support.google.com/chromebook/answer/183101?hl=en
* https://support.google.com/chromebook/answer/6250945?hl=en
* http://www.scentral.k12.in.us/technology/2096-chromebook-q-a-s/file
* https://www.technibble.com/how-to-gain-computer-repair-customers-through-volunteer-work/
* http://towncountrynews.com/2017/06/05/hands-on-learning-milaca-man-teaches-braham-students-to-repair-school-issued-devices/
* https://github.com/dnschneid/crouton/wiki/How-to-mount-network-shares-on-Chromebook-(sshfs,-cifs,-nfs-etc)
* https://qualityshepherd.com/2013/02/chromebook-advanced-shell-commands/
* https://www.quora.com/How-is-Chrome-OS-built-on-top-of-Linux
* https://www.bettercloud.com/monitor/the-academy/15-free-google-apps-training-sessions/
* https://turbofuture.com/internet/How-to-Host-a-Podcast-on-Blogger
* https://hubpages.com/business/How-to-Create-a-Strong-RSS-Feed-for-Facebook-or-Twitter
* https://gsuiteupdates.googleblog.com
* https://v8project.blogspot.com
https://trends.builtwith.com/websitelist/Google-Sites
https://stackoverflow.com/questions/46452365/how-can-i-get-system-uptime-programmatically-on-the-chrome-os-platform
https://developer.chrome.com/native-client/migration
https://code.visualstudio.com/docs/languages/csharp
https://groups.google.com/forum/#!forum/crouton-central
https://blog.lessonslearned.org/building-a-more-secure-development-chromebook/
https://www.wikihow.com/Download-Fortnite-on-Chromebook
https://www.asp.net/get-started
https://www.slant.co/topics/5207/~github-clients-for-android
http://techintranslation.com/git-python-and-node-on-a-toshiba-chromebook-without-crouton-or-linux/
https://medium.com/@dihuta/install-nodejs-on-chromebook-c17677874d81
https://www.reddit.com/r/chromeos/comments/70nv9u/whats_the_besteasiest_way_to_run_git_on_a/
https://andropenoffice.blogspot.com/search/label/HOWTO
https://datatracker.ietf.org/wg/doh/about/

## Edtech
* https://www.stancoe.org/technology-and-learning-resources/educational-technology-center-etc/events/g-suite-amplified-admin
* https://events.edtechteam.com/stanislaus2018/98848
* https://www.stancoe.org/etc
* https://www.stancoe.org/division/educational-options/valley-charter-high-school
* https://www.stancoe.org/division/scoe-cybersecurity