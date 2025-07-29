## Video Sharing
* https://support.google.com/a/answer/13383716
* https://support.google.com/meet/answer/10621292
* https://support.google.com/meet/answer/10620583
* https://support.google.com/meet/answer/9308856
* https://support.google.com/meet/answer/13665919
* https://support.google.com/a/answer/7304109
* https://support.google.com/a/answer/1279090

### Troubleshooting
```
google_meet_router_optimization:
  qos:
    enabled: true
    prioritize_udp_ports:
      - 19302
      - 19303
      - 3478
      - 443
    dscp_tagging:
      expedited_forwarding: 0xb8
    application_priority:
      domains:
        - meet.google.com
        - googlevideo.com

  firewall:
    outbound_ports:
      udp:
        - 19302
        - 19303
        - 3478
        - 443
      tcp:
        - 443
        - 80

  nat:
    sip_alg_disabled: true
    hardware_nat_enabled: true

  packet_inspection:
    deep_packet_inspection: disabled
    proxy_traffic: disabled

  wireless:
    band_preference: "5GHz"
    wmm_enabled: true
    cell_size_management:
      transmit_power: reduced

  network_management:
    vpn_usage: discouraged_for_meet
    static_ip_reservation: true
    max_device_connections: limited
    browser_acceleration:
      chrome_hardware_acceleration: enabled
      gpu_binding:
        preferred_device: "discrete GPU"

  notes:
    - Avoid sharing protected DRM content to prevent screen blanking.
    - Use diagnostic tools (e.g., chrome://gpu or iperf3) to verify GPU and bandwidth health.
    - Dual-GPU setups may require manual routing of browser processes to discrete hardware.
```

## Backup and Sync
setup both SMS sync and a recovery email which forwards to a third recovery email

* https://news.ycombinator.com/item?id=44606671
* [183723](https://support.google.com/accounts/answer/183723)

## Slides

### Embedding Videos in Google Slides  

Google Slides allows users to embed videos from **YouTube** and **Google Drive**, supporting full-screen playback during presentations.  

### Step-by-Step Process  

| Step | Action | Docs Reference |
|------|--------|---------------|
| **1** | Open Google Slides and navigate to the slide where you want to embed the video. | [Google Slides Help](https://support.google.com/slides/answer/9048511) |
| **2** | Click on **Insert → Video** from the toolbar. | [Insert Media Guide](https://support.google.com/slides/answer/6324664) |
| **3** | Choose your video source: **YouTube**, **Google Drive**, or enter a URL manually. | [Embedding Options](https://support.google.com/slides/answer/6324664) |
| **4** | Select the desired video and click **Insert** to place it into the slide. | [Google Drive Video Embed](https://support.google.com/drive/answer/6283888) |
| **5** | Resize and position the video as needed within the slide. | [Resizing Objects](https://support.google.com/slides/answer/6324681) |
| **6** | Click on the **Format options** panel (right-click on the video), then enable **"Play full screen"** during presentation mode. | [Format Options](https://support.google.com/slides/answer/6395850) |
| **7** | Test the video by entering **Slideshow Mode** (Press **Present** or F5). | [Presentation Mode Guide](https://support.google.com/slides/answer/6370499) |

### Footnotes  

1. **Video Size Limits**  
   - Videos uploaded to **Google Drive** for embedding must be **≤5TB**, though practical playback limits depend on device performance.  
   - YouTube embeds have no specific size limit, as playback occurs directly from YouTube servers.  

2. **Supported File Formats**  
   - Google Slides supports embedding videos in the following formats via **Google Drive**:  
     - `.MP4`  
     - `.MOV`  
     - `.AVI`  
     - `.WMV`  
     - `.FLV`  
     - `.MKV`  
   - YouTube videos must be in a compatible streaming format (typically `.MP4`, `.WEBM`, or `.FLV`).  

3. **Number of Slides Limits**  
   - A single Google Slides presentation can contain **up to 200 slides**.  
   - Multiple embedded videos may slow performance, especially on low-power devices.  


## Workspace Console
* https://www.samsung.com/hk_en/support/mobile-devices/how-can-i-detect-text-in-capture-mode/
* https://console.cloud.google.com/apis/credentials
* https://developers.google.com/workspace/guides/configure-oauth-consent
* https://support.google.com/cloud/answer/15548748
* newsletter templates "chrome extension"
* https://developers.google.com/adwords/api/docs/reference/archived-release-notes
* https://support.google.com/meet/answer/9302964?hl=en&co=GENIE.Platform%3DDesktop
* https://support.google.com/adsense/answer/2369326?hl=en
* https://www.sitepoint.com/sending-emails-gmail-javascript-api/
* https://support.google.com/a/answer/178723
* https://support.google.com/a/answer/2956491
* https://support.google.com/mail/answer/10957
* https://support.google.com/accounts/answer/1066447