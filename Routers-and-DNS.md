## Terminology
* Wireless protocol tuning (802.11 QoS, contention management) 
* Performance baseline analysis, anomaly detection 
* Latency/jitter modeling, throughput optimization 
* Configuration impact testing, regression analysis
* mtu "56k modem"

## Public IPs
```
# Simple list of well-known non-DNS public IPs
# Use only protocol-appropriate queries and respect provider rate limits

[[ip]]
address = "169.254.169.254"
service = "Cloud instance metadata (link-local)"
notes = "Metadata service on cloud instances; not routable on the public internet"

[[ip]]
address = "132.163.96.1"
service = "NIST public NTP"
notes = "NIST time server; use NTP protocol and follow NIST usage guidance"

[[ip]]
address = "132.163.97.1"
service = "NIST public NTP"
notes = "NIST time server; use NTP protocol and follow NIST usage guidance"

[[ip]]
address = "216.239.32.10"
service = "Google diagnostic / authoritative"
notes = "Vendor diagnostic/authoritative test IPs; consult vendor docs for intended use"
```

## Definitions

### Wi-Fi Configuration Overview (ASCII Only)

Beacon Interval: 200
- Time between beacon broadcasts (ms)
- Higher value reduces overhead, may delay roaming
- Best for: Stable environments

RTS Threshold: 999
- Packet size (bytes) before RTS/CTS handshake
- High value reduces overhead, increases collision risk
- Best for: Low-interference networks

DTIM Interval: 2
- Beacon intervals between DTIMs
- Lower value improves responsiveness, reduces battery life
- Best for: Real-time apps (VoIP, streaming)

MTU: 1472
- Max packet size (bytes)
- Slightly below Ethernet default (1500), avoids fragmentation with VPN/tunneling
- Best for: PPPoE, VPNs, overhead-sensitive links

WMM Enabled (Wi-Fi Multimedia)
- Prioritizes traffic: voice, video, best-effort, background
- Improves QoS for latency-sensitive apps
- Best for: Streaming, gaming, VoIP

ShortGI Enabled (Short Guard Interval)
- Reduces guard interval from 800ns to 400ns
- Increases throughput (~10 percent boost), may reduce reliability in noisy environments
- Best for: High-speed, low-interference setups

## Rock, Paper, Scissors
```
+-------------------------------------------------------------+
| NETWORK PLAYGROUND: ROCK, PAPER, SCISSORS OVERLAY           |
+-------------------------------------------------------------+

PROBLEMS TO SOLVE:
  - Latency      (the ball is slow)
  - Jitter       (the ball is bouncy)
  - Packet Loss  (the ball disappears)

SOLUTIONS (ROUTER SETTINGS THAT HELP):

  LATENCY (make the ball faster):
    * Give important balls a fast lane (QoS)
    * Use smaller balls if big ones are too slow (MTU size)
    * Clean up messy waiting lines (bufferbloat fix)
    * Draw better maps so balls take shorter paths (routing table)
    * Remember names so you don’t ask every time (DNS caching)

  JITTER (make the ball steady):
    * Take turns nicely in line (fair queuing)
    * Don’t throw too many balls at once (traffic shaping)
    * Check the playground often (polling interval)
    * Group throws so they don’t bump (interrupt tuning)
    * Keep all clocks in sync (NTP)

  PACKET LOSS (keep the ball from vanishing):
    * Use smart rules for sharing (congestion control)
    * Try again if the ball drops (retry settings)
    * Fix holes in the net (error correction)
    * Make sure both ends talk the same way (duplex match)
    * Don’t block good throws (firewall rules)

TOOLS TO USE:
  ROCK = ALGEBRA
    Role: Counts the problems

    Latency:
      [Send] ---> ---> ---> ---> ---> [Receive]
              ^    ^    ^    ^    ^
           Time  Time  Time  Time  Time
      => Count how long the ball takes

    Jitter:
      [Send] -->--->----->-->---> [Receive]
              ↑     ↑      ↑   ↑
           Fast  Slow   Faster Laggy
      => See if the throws are bumpy

    Packet Loss:
      [Send] ---> X ---> ---> ---> [Receive]
               (Oops!)
      => Count how many balls got lost

  PAPER = HEURISTICS
    Role: Learns the rules

    Tricks:
      * Try a different kid if one keeps dropping
      * Wait if it’s windy
      * Pick a smoother path

  SCISSORS = GEOMETRY
    Role: Draws the map

    Diagram:
      [Kid A]---[Kid B]
         \       /
          \     /
         [Kid C]

    => See who’s close, who’s far, and where the ball might get stuck

TRIAD SUMMARY:
  ROCK     = Count the steps
  PAPER    = Learn the patterns
  SCISSORS = Draw the map

TOGETHER:
  => Fix slow balls, bumpy throws, and missing passes
  => Like a good game of Rock, Paper, Scissors

+-------------------------------------------------------------+
| SYMBOLIC OVERLAY FOR NETWORK DIAGNOSTICS                    |
| Use in classrooms, audits, or reproducible playground maps  |
+-------------------------------------------------------------+
```

### DNS Cache, Routing Table, and Firewall Optimization
```
+-------------------------------------------------------------+
| KINDERGARTEN GUIDE: BUILDING YOUR OWN NETWORK FILES         |
| (DNS Cache, Routing Table, Firewall)                        |
+-------------------------------------------------------------+

WHAT WE'RE MAKING:
  - A DNS cache file: remembers names and numbers
  - A Routing table file: shows where to send things
  - A Firewall file: decides what gets in or out

HOW WE LEARN: TRY, TEST, FIX, REPEAT!

-------------------------------------------------------------
1. DNS CACHE FILE (Who’s Who on the Playground)
-------------------------------------------------------------

GOAL:
  Match names to numbers so we don’t have to ask every time.

TRY:
  Write down a few known friends:
    name: "apple.com" -> number: "17.253.144.10"
    name: "school.local" -> number: "192.168.1.5"

TEST:
  Ask your computer to visit "apple.com"
  If it uses your number, it worked!

FIX:
  If it asks someone else (like a big DNS server), add it to your file next time.

REPEAT:
  Keep adding new names and numbers as you meet them.

-------------------------------------------------------------
2. ROUTING TABLE FILE (Who’s Standing Where)
-------------------------------------------------------------

GOAL:
  Draw a map so messages know where to go.

TRY:
  Write down paths:
    destination: "192.168.1.0/24" -> next hop: "192.168.1.1"
    destination: "0.0.0.0/0" -> next hop: "10.0.0.1"

TEST:
  Send a message to a friend.
  If it goes the right way, your map works!

FIX:
  If it gets lost, check if the next hop is reachable.

REPEAT:
  Add new paths when you meet new friends.

-------------------------------------------------------------
3. FIREWALL FILE (Who’s Allowed to Play)
-------------------------------------------------------------

GOAL:
  Decide who can come in, who can go out, and who must wait.

TRY:
  Write simple rules:
    allow: "tcp port 80 from 0.0.0.0/0"
    deny: "udp port 123 from 10.0.0.0/8"
    allow: "icmp from 192.168.1.0/24"

TEST:
  Try sending a message from each type.
  If it gets through or blocked correctly, your rules work!

FIX:
  If something sneaks through or gets stuck, adjust the rule.

REPEAT:
  Add new rules when new games start.

-------------------------------------------------------------
REMEMBER:
  - Trial means trying something.
  - Error means learning from what didn’t work.
  - Aggregating means collecting all your good tries into one file.

-------------------------------------------------------------
SYMBOLIC OVERLAY:
  DNS Cache   = Memory of names
  Routing     = Map of paths
  Firewall    = Rules of the game

-------------------------------------------------------------
USE THIS GUIDE TO BUILD YOUR OWN NETWORK PLAYGROUND FILES!
+-------------------------------------------------------------+
```

## Best and Worst Practices
```
router_settings:
  RTS_threshold:
    best_practice:
      description: >
        Set just below average packet size in hidden node environments to trigger RTS/CTS only when needed.
      rationale: >
        Reduces collisions without excessive control overhead.
    worst_practice:
      description: >
        Set too low (e.g., 0–500 bytes) or too high (e.g., >2300 bytes).
      risks:
        - Excessive RTS/CTS overhead
        - Hidden node collisions
        - Reduced throughput
        - Increased latency

  DTIM_interval:
    best_practice:
      description: >
        Use interval of 1–3 for multicast-heavy environments like VoIP or IP cameras.
      rationale: >
        Balances timely delivery with battery conservation for sleeping clients.
    worst_practice:
      description: >
        Set too high (e.g., 5–10) or too low (e.g., 1 in low-traffic environments).
      risks:
        - Delayed multicast delivery
        - Jitter and packet loss
        - Wasted airtime
        - Battery drain

  beacon_interval:
    best_practice:
      description: >
        Use default 100 ms for general-purpose networks.
      rationale: >
        Keeps clients synchronized without excessive airtime usage.
    worst_practice:
      description: >
        Set too low (e.g., 20–50 ms) or too high (e.g., >1000 ms).
      risks:
        - Airtime flooding
        - Reduced data throughput
        - Missed beacons
        - Unnecessary roaming or disconnects
```

## Anecdotal Evidence Gathering
| Step | Action | Purpose |
|------|--------|---------|
| 1    | Rename SSIDs to `MyNetwork-2.4GHz` and `MyNetwork-5GHz` | Prevent band steering and ensure manual selection |
| 2    | Connect the same device to each band separately | Control for hardware and driver differences |
| 3    | Disable background traffic and other devices | Minimize interference and ensure clean observation |
| 4    | Walk away from router while connected | Observe range and signal stability differences |
| 5    | Stream video or open large files | Perceive speed, buffering, and responsiveness |
| 6    | Turn on microwave or Bluetooth nearby | Observe interference sensitivity (especially on 2.4GHz) |
| 7    | Enable WPA2/WPA3 and hide SSID broadcast | Prevent wardriving and unauthorized access |

### Interpretation

- **2.4GHz** offers longer range and better wall penetration but suffers from more interference, slower speeds, and higher latency.
- **5GHz** delivers faster speeds and lower latency in clean environments but has shorter range and weaker performance through obstacles.


## Network Adapter Settings
* https://smallvoid.com/article/windows-tcpip-settings.html
* https://www.speedguide.net/glossary.php?seek=^M
* https://www.ibm.com/docs/en/aix/7.1.0?topic=n-no-command
* https://www.usenix.org/legacy/publications/library/proceedings/usenix02/tech/freenix/full_papers/sarolahti/sarolahti_html/index.html
* https://www.reddit.com/r/wireshark/comments/11h0a5r/need_help_diagnosing_source_of_packet_storm/
* https://www.exfo.com/contentassets/60bc0a1240974877a808174c7635a4bc/exfo_anote240_packet-capture-decode-capabilities_en.pdf
 
## MAC Address Reverse Lookup
| Step | Command(s) | Purpose | Expected Outcome |
|------|------------|---------|------------------|
| 1 | `ip neigh` or `arp -a` | List active IP-MAC pairs | Initial snapshot of devices on the network |
| 2 | `ping -c 1 <IP>`<br>`arp -n <IP>` | Refresh ARP entry for a specific IP | Forces MAC resolution for that IP |
| 3 | Physically disconnect one device | Isolate a suspected device | Its IP/MAC pair should disappear from ARP |
| 4 | Re-run `ip neigh` or `arp -a` | Confirm disappearance | Verifies which MAC/IP belonged to the disconnected device |
| 5 | Reconnect the device | Restore its network presence | MAC/IP pair reappears in ARP table |
| 6 | Repeat for each device | Build full MAC-IP map | Trial-and-error verification of all devices |

## MTU
* ping the IP address of your current DNS with an explicit MTU
* test with a packet size of 50 less than the MTU
* repeat with a lower MTU if there is packet loss
* keep repeating, lowering the MTU by 50 each time until there is no packet loss
* save the MTU on the router and/or modem
* ping example.com with the new MTU
* repeat as before until there is no packet loss
* trace the route to each DNS server based on these lists:
  * https://dnschecker.org/dns/United-States-of-America/Comcast
  * https://dnsmap.io/articles/most-popular-dns-servers
  * https://dnschecker.org/public-dns/us
* Set the DNS servers to the ones with the lowest number of hops
* Manually set the DNS server on the client to fail fast
* Reset TCP/IP
* Use Multiples of 576: 576, 864, 1152, 1326, 1500

### Historical MTU Evidence
#### Legacy & Modern Protocols Requiring MTU < 1286

##### **Legacy Protocols**
| Protocol / Service | Typical MTU | Reason for Lower MTU |
|--------------------|------------|----------------------|
| **X.25** | **576-1024** | Early packet-switched networks with strict MTU limits. |
| **DECnet Phase IV** | **576** | Legacy Digital Equipment Corporation networking protocol. |
| **IPX/SPX (Novell NetWare)** | **576-1500** | Older LAN protocol with variable MTU settings. |
| **Appletalk** | **600-1500** | Apple’s legacy networking protocol with MTU constraints. |

##### **Modern Protocols**
| Protocol / Service | Typical MTU | Reason for Lower MTU |
|--------------------|------------|----------------------|
| **IPv6 Minimum MTU** | **1280** | IPv6 mandates a minimum MTU of 1280 bytes for all links. |
| **Mobile Networks (LTE, 5G)** | **≤1286** | Some cellular providers enforce strict MTU limits. |

##### **Game Console & Title-Specific MTU Consensus**
| Console / Game | Typical MTU | Anecdotal Evidence |
|---------------|------------|--------------------|
| **Xbox Series X / S** | **1384-1500** | Some users report **packet loss** at 1500 MTU and recommend **1480** for stability. |
| **PlayStation 5** | **1400-1480** | Community testing suggests **1400-1480** provides the best balance of latency and reliability. |
| **Nintendo Switch** | **1400-1500** | Reports indicate **1400 MTU** improves online multiplayer consistency. |
| **Call of Duty (Warzone, MW2)** | **≤1480** | Competitive players adjust MTU to **1480** for lower latency. |
| **Fortnite** | **≤1472** | Some users claim **1472 MTU** reduces lag spikes. |

##### **2D Consoles with Online Games Never Released in the U.S.**
| Console | Game | Typical MTU | Online Features |
|---------|------|------------|----------------|
| **Super Famicom (Satellaview)** | **Excitebike: Vroom! Vroom! Mario Battle Stadium** | **576-1000** | Online downloads via Satellaview service. |
| **PC Engine (TurboGrafx-16 Japan)** | **Bomberman Online** | **600-1024** | Multiplayer battles via dial-up modem. |
| **Sega Mega Drive (Japan)** | **Mega Anser** | **512-576** | Online banking and stock trading via Sega Meganet. |
| **Nintendo 64DD** | **Mario Artist** | **1024-1280** | Online sharing of custom artwork and animations. |
| **Dreamcast (Japan-Only Titles)** | **Sakura Wars Online** | **1280-1400** | Online tactical RPG battles. |

## Screen Sharing Network Protocols

| Platform           | Transport Protocols     | Media Streaming Layer     | Upload Bandwidth (Screen Share) | OS-Specific Leaky Abstractions                                  |
|--------------------|-------------------------|----------------------------|----------------------------------|------------------------------------------------------------------|
| **Slack**          | TCP (WebSockets, HTTPS) | Browser-native WebRTC (via Chromium) | ~150–300 kbps (static), ~500 kbps (dynamic) | - Hardware acceleration varies by GPU vendor<br>- macOS requires explicit screen recording permission<br>- Linux (Wayland) breaks capture APIs; X11 fallback needed |
| **Google Meet**    | UDP (SRTP), TCP fallback | WebRTC SFU (Selective Forwarding Unit) | ~1 Mbps (SD), ~3.2 Mbps (HD motion) | - Chrome tab capture uses `getDisplayMedia`; fails on sandboxed tabs<br>- macOS requires screen recording permission<br>- Android throttles frame rate under battery saver |
| **Zoom**           | UDP (Zoom proprietary), TCP fallback | RTMP-like proprietary layer | ~150–300 kbps (static), ~1.2 Mbps (HD motion) | - Windows: GDI vs DirectX capture mode affects CPU load<br>- macOS: Metal acceleration leaks GPU usage into Zoom stats<br>- Linux: VDI clients offload rendering, but leak latency via X11 |
| **Microsoft Teams**| UDP (SRTP), TCP fallback | WebRTC + Graph Media APIs | ~1.5 Mbps (HD), ~3–4 Mbps (motion) | - Windows: DirectX 9+ required for full fidelity<br>- macOS: screen capture permission leaks into Teams logs<br>- Linux: Electron sandboxing breaks high-motion sharing |
| **FaceTime**       | UDP (SRTP), TCP fallback | AVFoundation + SharePlay | ~384 kbps (SD), ~1.5 Mbps (HD), ~5 Mbps (optimal motion) | - iOS/macOS: GPU-level capture via Metal leaks frame timing<br>- No API access to stream; only UI-level triggers<br>- Background apps throttle encoding under low battery |


## Packet Loss Troubleshooting
### Mismatch
```
+----------------+        +----------------+
|   CAMERA       |        |    ROUTER      |
|                |        |                |
|  "I talk fast!"|<------>|"I talk slow..."|
|  (Full Duplex) |        | (Half Duplex)  |
+----------------+        +----------------+
        |                        |
        |                        |
        v                        v
   [Collisions!]         [Dropped Packets!]


+----------------+        +----------------+
|   CAMERA       |        |    ROUTER      |
|                |        |                |
| "I shout to ALL!"|----->| "Who asked for this?" |
| (Multicast)     |        | (No IGMP Snooping)   |
+----------------+        +----------------+
        |                        |
        v                        v
[Too many listeners!]     [Confused devices!]
```

```
{
  "ToyBox": [
    {
      "name": "Messy Settings",
      "tag": {
        "makesTrouble": ["Things stop working", "Devices don’t agree"],
        "happensBecause": ["Fast talker vs slow talker", "Everyone hears everything"]
      }
    },
    {
      "name": "No Watchdog",
      "tag": {
        "makesTrouble": ["No one sees the problem", "No clues left behind"],
        "happensBecause": ["Fast talker vs slow talker"]
      }
    },
    {
      "name": "Too Many Listeners",
      "tag": {
        "makesTrouble": ["People hear secrets they shouldn’t", "No one takes turns"],
        "happensBecause": ["Everyone hears everything"]
      }
    },
    {
      "name": "Secret Leaks",
      "tag": {
        "makesTrouble": ["Secrets go to the wrong place", "Too much shouting"],
        "happensBecause": ["Everyone hears everything"]
      }
    }
  ]
}
```

### Linux Command-Line Tools for WIFI interference and network jitter

Check Wi-Fi signal strength and interference using iwconfig or similar tools. For example, to set the RTS and Fragmentation thresholds to 900:

    sudo iwconfig wlp1s0 rts 900
    sudo iwconfig wlp1s0 frag 900

Monitor CPU usage and thermal state on the phone during a call.

Run iperf3 between devices to test raw network throughput and jitter.

    iperf3 -c 142.250.82.1 -u -b 3m -t 60 -l 1200 -i 5 -S 0xb8

```
google_meet_network:
  ip_blocks:
    ipv4:
      - 142.250.0.0/15
      - 172.217.0.0/16
      - 108.177.0.0/17
      - 209.85.128.0/17
      - 64.233.160.0/19
      - 66.102.0.0/20
      - 66.249.80.0/20
      - 72.14.192.0/18
      - 74.125.0.0/16
      - 173.194.0.0/16
      - 207.126.144.0/20
      - 216.58.192.0/19
      - 216.239.32.0/19
    ipv6:
      - 2001:4860:4000::/36

  ports:
    udp:
      - 19302
      - 19303
      - 443
    tcp:
      - 443
      - 80

  qos:
    dscp_values:
      expedited_forwarding: 0xb8
      default: 0x00

  notes:
    - All media traffic is encrypted and uses TLS/DTLS.
    - UDP preferred for low-latency video communication.
    - Traffic may traverse different Google infrastructure regions.

  reference: https://support.google.com/a/answer/1279090
```

### Linux Command-Line Tools for Packet Filtering & Deduplication

#### **Packet Capture & Analysis**
| Tool      | Description |
|-----------|-------------|
| **`tcpdump`**   | Real-time packet capture and filtering. |
| **`capinfos`**  | Displays packet statistics, including duplicate counts. |
| **`ngrep`**     | Searches packet payloads for specific patterns. |

#### **Packet Deduplication & Processing**
| Tool      | Description |
|-----------|-------------|
| **`editcap -D`**  | Removes duplicate packets from `.pcap` files. |
| **`mergecap`**    | Merges multiple `.pcap` files while filtering duplicates. |
| **`text2pcap`**   | Converts text-based packet logs into `.pcap`. |
| **`pcapfix`**     | Repairs malformed `.pcap` files. |

#### **Packet Capture (PCAP File Creation)**
| Tool      | Description |
|-----------|-------------|
| **`tcpdump -w`**  | Captures live traffic and writes it to a `.pcap` file. |

#### **MTU & Network Configuration**
| Tool      | Description |
|-----------|-------------|
| **`ping -M do -s <size>`** | Tests MTU fragmentation issues. |
| **`traceroute --mtu`** | Identifies MTU mismatches along network routes. |
| **`ip link show`** | Displays interface MTU values. |

#### **Example: Creating Text-Based Packet Logs Using Pipes & Filters**

    tcpdump -i eth0 -l | awk '{print strftime("[%Y-%m-%d %H:%M:%S]"), $0}' | grep -v "ARP" > packet_log.txt


## DNS Optimization
* Set the primary and secondary to the closest DNS server based on geolocation
* Reverse the primary and secondary order on the DHCP server settings versus the main router settings


### DNS Troubleshooting
* Check the client device itself; if it is using manual DNS IP address entries, delete them; switch to manual to avoid intermittent DNS hopping
* Check the DNS IP addresses via ping; change them at least once every few years

## Router Config
* Export all settings
* Do a factory reset periodically, then import the old settings
* Use traceroute and ping regularly, and never expect one setting to rule them all

### Range Extender Config
* Use 5Ghz to extend 2.4Ghz since 5Ghz has more range
* Use an older router as an access point hub for all wired connections
* DO NOT override DHCP servers on a device by device basis
* Fix DHCP issues by doing a factory reset, rather than turning DHCP off


## Terminology

| **Category**        | **Term**                     | **Definition**                                        |
|-------------------|---------------------------|--------------------------------------------------|
| **Latency**        | Mean Latency               | The average time taken for a system to respond.  |
|                   | Optimal Response Time      | The best achievable latency under normal conditions. |
|                   | Ideal Jitter               | The lowest possible variation in latency for consistent performance. |
|                   | Steady-State Latency       | The latency level maintained under stable conditions. |
|                   | Baseline Latency           | The expected latency in an unloaded system.      |
| **Value**         | Nominal Value              | The standard or expected value in a system.     |
|                   | Optimal Throughput        | The best achievable data transfer rate without degradation. |
|                   | Ideal Processing Time      | The fastest time a system can process data efficiently. |
|                   | Balanced Load              | The distribution of resources for optimal performance. |
|                   | Stable Performance Metrics | Values that remain consistent under normal operation. |

## WebRTC
* Find the endpoint URL
  * Google: lens.meet.l.google.com
* Run ping and traceroute
* Update DNS to reduce the number of hops to 12 or less
### Google
* https://support.google.com/a/answer/7582554?
* https://support.google.com/a/answer/1279090?
### Zoom
* https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0060548
* https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0063568

## Static Routes
### Definitions

### Example
```
static_routes:
  - name: throttle_example_com
    description: Route traffic for example.com through shaping gateway
    resolved_from: example.com
    destination_ip: 93.184.216.34     # IP address resolved from DNS
    subnet_mask: 255.255.255.255      # /32 to target only this host
    gateway_ip: 192.168.1.100         # IP of the throttling machine (not the router itself)
    interface: LAN                    # Interface through which the route applies
    metric: 1                         # Route priority; lower = higher preference
    notes:
      - "Requires the throttling gateway to be reachable on LAN"
      - "Must re-resolve domain periodically due to DNS TTL"
```

## RTS, Beacon and DTIM
### RTS
* Cut RTS in half 2346 / 2 = 1173, then retest
* Cut RTS in a third 2346 / 3 = 782, then retest
* If download speed is unaffected, reset to 2346
### Beacon
* Set Beacon to the min, then retest
* Set Beacon to the max, then retest
* If download speed is unaffected, then reset to the default
### DTIM
* Set DTIM to double 1 * 2 = 2, then retest
* Set DTIM to quadruple 1 * 4 = 4, then retest
* If download speed is unaffected, reset to 1

### Linux
<pre>
ping -c 4 -M do -s 1500 208.201.224.33

ping -c 4 -M do -s 1400 208.201.224.33

ping -c 4 -M do -s 1300 208.201.224.33

sudo ip link set dev wlp1s0 mtu 1200
</pre>

### Windows
<pre>
ipconfig /flushdns

ipconfig /registerdns

ipconfig /release

ipconfig /renew

netsh int ip reset

netsh winsock reset c:\winsocklog.txt
</pre>

## Security Hardening
* https://www.fortinet.com/resources/cyberglossary/wardriving
* https://github.blog/security/application-security/localhost-dangers-cors-and-dns-rebinding/
* https://www.darkreading.com/cyberattacks-data-breaches/wardrivers-can-still-crack-70-of-wifi-passwords



## Testing
* [Network Time Protocol](https://tf.nist.gov/tf-cgi/servers.cgi)
* https://www.speedguide.net/speedtest/results.php?test=1724247115
* https://www.speedguide.net/speedtest/results.php?test=1712982927
* https://wiki.dd-wrt.com/wiki/index.php/Advanced_wireless_settings
* https://www.ibm.com/blog/using-dig-trace/
* https://docs.oracle.com/en-us/iaas/Content/DNS/Tasks/testingdnsusingdig.htm
* https://www.baeldung.com/linux/dns-speed-test
* https://netbeez.net/blog/testing-packet-loss/
* https://www.xfinity.com/support/repair/internet
* https://speedtest.xfinity.com/
* https://webrtc.github.io/samples/
* https://webrtc.github.io/test-pages/

## Administration
* https://www.tp-link.com/us/support/faq/2584/
* https://www.tp-link.com/us/support/faq/1482/
* https://www.tp-link.com/us/support/download/archer-ax50/#FAQs

## MTU
* https://www.baeldung.com/linux/maximum-transmission-unit-change-size
* https://netbeez.net/blog/network-performance-analysis/
* https://netbeez.net/blog/linux-network-path-analysis-mtr/

## DNS
* https://humanwhocodes.com/blog/2024/05/someone-temporarily-took-over-subdomain/
* https://www.ibm.com/topics/primary-dns
* https://www.catchpoint.com/dns-monitoring/slow-dns
* https://public-dns.info/

## MAC Binding
* https://www.makeuseof.com/what-is-mac-binding-how-does-it-work/
* https://www.tp-link.com/us/support/faq/170/

## DHCP
* https://blog.apnic.net/tag/dhcp/

## Router

* https://www.tp-link.com/us/home-networking/wifi-router/archer-ax50/

## References


https://www.xfinity.com/support/status

https://www.xfinity.com/support/statusmap

https://documentation.extremenetworks.com/wireless/UG/Wireless/User_Guide/r_radio-properties-advanced.shtml

http://ftp.hp.com/pub/networking/software/06-C03-RadioPortConfig.pdf

https://techcommunity.microsoft.com/t5/windows-insider-program/system-reports-no-internet-despite-having-active-connection/m-p/687560/page/2

https://www.guidetotcpip.com/wp-content/uploads/files/Appendices/tcpip5e_CommandLineIPUtils.pdf

https://techwiser.com/how-to-reset-tcp/

https://www.dslreports.com/forum/r32534903-DSL-I-solved-my-high-latency-problem-created-by-frontier

http://www.linux-magazine.com/Issues/2014/161/Security-and-SOHO-Routers

http://screenshots.portforward.com/

https://en.wikipedia.org/wiki/Uniregistry

https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Mobility/emob41dg/emob41dg-wrapper/ch3_WLAN.pdf

http://ptgmedia.pearsoncmg.com/images/9780789753342/samplepages/9780789753342.pdf

http://www.gadgetvictims.com/2016/10/who-else-is-watching-your-ip-cameras.html

https://blog.cloudflare.com/understanding-the-prevalence-of-web-traffic-interception/

https://blog.cloudflare.com/introducing-strict-ssl-protecting-against-a-man-in-the-middle-attack-on-origin-traffic/

https://www.sunsetlearning.com/wp-content/uploads/2014/01/The-Next-Generation-of-Cisco-SSL-VPN-Solution-from-Sunset-Learning.pdf

https://docs.microsoft.com/en-us/previous-versions/tn-archive/dd261764(v=technet.10)

https://www.cisco.com/c/en/us/td/docs/security/vpn_client/anyconnect/anyconnect40/administration/guide/b_AnyConnect_Administrator_Guide_4-0/configure-vpn.html

https://blog.webernetz.net/cisco-anyconnect-ipv6-access-through-ipv4-vpn-tunnel/

https://thebestvpn.com/chrome-extension-vpn-dns-leaks/

https://www.linksys.com/sg/support-article?articleNum=142456

https://superuser.com/questions/936062/expanding-wireless-coverage-what-are-the-differences-between-lan-to-lan-and-lan

http://www.tcpipguide.com/content.htm

http://www.l-com.com/content/Article.aspx?Type=L&ID=467

https://www.mathworks.com/help/wlan/gs/what-is-wlan.html

http://www.dtic.mil/dtic/tr/fulltext/u2/a420632.pdf

http://www.dtic.mil/dtic/tr/fulltext/u2/a497761.pdf

http://www.au.af.mil/au/awc/awcgate/cst/bh_peacock.pdf

https://ws680.nist.gov/publication/get_pdf.cfm?pub_id=33178

http://www.dtic.mil/dtic/tr/fulltext/u2/a480069.pdf

https://share-ng.sandia.gov/news/resources/releases/2006/images/wireless-fingerprinting.pdf

https://www.cisco.com/c/en/us/support/docs/ip/dynamic-address-allocation-resolution/22920-dhcp-ser.html

https://www.debian.org/doc/manuals/debian-reference/ch05

http://www.ni.com/white-paper/12558/en/

https://superuser.com/questions/876301/cascading-routers-lan-to-wan-and-dns

https://superuser.com/questions/978667/static-dns-when-connected-to-vpn-loses-internet-connection 

https://superuser.com/questions/1288878/dns-server-unreachable-from-one-client

https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/dn800669(v=ws.11)

https://technet.microsoft.com/pt-pt/library/cc772774(v=ws.10).aspx

https://tools.ietf.org/html/rfc1034

https://tools.ietf.org/html/rfc2136

http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.479.9416&rep=rep1&type=pdf

https://support.apple.com/en-us/HT202944

https://openconnect.netflix.com/en/network-configuration/

https://docs.aws.amazon.com/workspaces/latest/adminguide/workspaces-port-requirements.html

https://corporate.comcast.com/images/Comcast_Innovation_Fund_-_2016_Annual_Report_PKlPHJY.pdf

https://business.comcast.com/help-and-support/internet/comcast-business-ip-gateway-static-firewall/

https://www.xfinity.com/support/articles/run-traceroute-command

https://support.xbox.com/en-US/xbox-360/networking/network-ports-used-xbox-live

https://partnerhelp.netflixstudios.com/hc/en-us/articles/115000257627-What-are-Netflix-s-Aspera-IP-Addresses-and-Port-Ranges-

https://frontier.com/helpcenter/categories/categories/internet/get-rid-of-problems#/collapse3

http://shouldiblockicmp.com/
33001

## Bridging
https://www.getcujo.com/wp-content/uploads/2016/04/CUJO_Manual_Instructions.pdf

http://www.aptivate.org/uploads/filer_public/e6/91/e69134af-8c33-4d0c-8b80-aa5674fe38cb/bwmo-print.pdf

https://www.tp-link.com/us/support/faq/

https://community.spiceworks.com/how_to/1014-how-to-convert-a-wireless-router-into-an-access-point

https://support.google.com/wifi/answer/6277579

## Principles

https://support.apple.com/en-au/HT202068

https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/network-wireless.html

https://www.cisco.com/c/en/us/support/docs/wireless-mobility/80211/200527-Fundamentals-of-802-11-Wireless-Sniffing.html

https://tools.ietf.org/id/draft-perkins-intarea-multicast-ieee802-03.html

https://tools.ietf.org/id/draft-ietf-mboned-ieee802-mcast-problems-01.html

https://dri.es/files/wlan-faq.html

https://link.springer.com/content/pdf/bbm%3A978-1-4020-5397-9%2F1.pdf

http://ftp1.digi.com/support/documentation/0190170_b.pdf

https://mentor.ieee.org/802.15/dcn/12/15-12-0600-00-0l2r-l2r-november-2012-tutorial.pdf

https://arxiv.org/pdf/1601.00028.pdf

http://www.nyu.edu/classes/jcf/CSCI-GA.2262-001_fa13/slides/session5/WirelessAndMobileNetworks.pdf

https://web.stanford.edu/dept/its/support/techtraining/techbriefing-media/Building-Home-Network-72409.pdf

https://www.methodist.edu/sites/default/files/ctools/CompTIA_Network_N10-005.pdf

http://ridl.cfd.rit.edu/products/manuals/IPCam/IP%20CAM%20%20UM.pdf

https://www.redbooks.ibm.com/redbooks/pdfs/gg243376.pdf

https://docs.oracle.com/cd/E52521_01/doc.420/910-5411-001_rev_c.pdf

https://ruckus-www.s3.amazonaws.com/pdf/wp/wp-how-interworking-works.pdf

http://www.sanog.org/resources/sanog17/sanog17-wifi-wimax-tanim.pdf

https://www.silabs.com/documents/login/presentations/WiFi-technology.pdf

https://www.gsma.com/newsroom/wp-content/uploads/TS.22_v5.0.pdf

https://www.arris.com/globalassets/resources/white-papers/arris_quest_4k_video_over_wi-fi_wp.pdf

https://www.savvius.com/networking-glossary/wireless_lan_overview/wlan_packets/

http://www.practicallynetworked.com/networking/fixing_double_nat.htm

## Subnet / DHCP Scopes

https://devblogs.microsoft.com/scripting/use-powershell-for-network-host-and-port-discovery-sweeps/

https://superuser.com/questions/45687/how-can-i-ping-a-range-of-ip-addresses-simultaneously

https://serverfault.com/questions/153776/nmap-find-all-alive-hostnames-and-ips-in-lan

https://superuser.com/questions/805621/test-network-ports-faster-with-powershell

https://davidhamann.de/2017/09/27/vpn-connect-to-server-same-subnet/

https://searchnetworking.techtarget.com/tip/Prevent-IP-address-conflicts-on-your-wireless-network-by-managing-DHCP-scopes

## Gateways and NATs
* https://portforward.com/nat-types/
* https://www.mbreviews.com/how-to-change-nat-type/
* https://support.xbox.com/en-US/help/hardware-network/connect-network/xbox-360-nat-error
* https://support.xbox.com/en-US/help/hardware-network/connect-network/xbox-one-nat-error
* https://openwrt.org/docs/guide-user/network/wan/dmz-based-bridge-mode
* https://openwrt.org/docs/guide-user/network/switch_router_gateway_and_nat

### Bridges, Access Points, and DMZ
* https://www.dslreports.com/forum/r31600056-Vantage-Help-with-Arris-nvg443b-bridge-mode?search=%22Cascaded%20Router%22%20443b
* https://www.cisco.com/c/en/us/support/docs/voice-unified-communications/spa8000-8-port-ip-telephony-gateway/108670-pqa-108670.html
* https://nerdbacon.com/router-to-wireless-bridge/
* https://nerdbacon.com/convert-router-to-bridge-v4/
* https://www.tp-link.com/us/support/faq/717/
* https://www.cnet.com/home/internet/how-to-turn-an-old-wi-fi-router-into-an-access-point/
* https://lifehacker.com/how-to-extend-your-wi-fi-network-with-an-old-router-915783308

## Positions and Titles
| **Stage**             | **Role**                              | **Primary Focus**                                                         | **Key Skills**                                                                                         | **What You Learn**                                                                               | **Non-Vendor Certifications**                         | **Non-Profit Associations**                                                                                          | **LLM Helpers (Non-LLM Specific)**                                                                                                                                                          |
|-----------------------|---------------------------------------|---------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Entry-Level**       | Network Technician/Administrator      | Day-to-day router configuration and troubleshooting                      | Command-line management, routing protocols, network monitoring                                         | Real-world network setups, equipment behavior, hands-on troubleshooting techniques                | CompTIA A+, CompTIA Network+                           | IEEE (Institute of Electrical and Electronics Engineers), Internet Society (ISOC)                                  | Open-source documentation summarizers; community forums with automated Q&A (e.g., self-hosted NLP assistants for log analysis)                                                              |
| **Mid-Level**         | Network Engineer/Network Specialist   | Designing & implementing complex network architectures                   | Advanced network design, device integration, performance optimization                                   | Evaluating vendor solutions, scalability challenges, and optimizing network performance           | CompTIA Security+, vendor-neutral NPA courses          | IEEE Communications Society, Internet Society (ISOC)                                                               | Research assistants built on open-source NLP frameworks; generic configuration analyzers and aggregators for technical best practices review                                                  |
| **Advanced**          | Network Architect/Technical Manager   | Overseeing network design strategy and ensuring long-term infrastructure resilience | Strategic planning, cross-vendor integration, technical specification analysis                        | Standardizing equipment; reconciling technical limitations with business requirements            | TOGAF, vendor-neutral courses, SANS GIAC               | IEEE Computer Society, ACM (Association for Computing Machinery), Internet Society (ISOC)                             | Design summarizers and simulation report generators using open-source language model frameworks; tools for synthesizing vendor product comparisons and network analytics                      |
| **Senior/Managerial** | IT/Infrastructure Manager or Procurement Manager | Managing budgets, vendor contracts, and making purchasing decisions        | Vendor negotiations, contract management, strategic budgeting, investment analysis                       | Balancing technical requirements with cost-effectiveness; making large-scale equipment purchasing decisions | ITIL, PMP, CGEIT                                      | ISACA (Information Systems Audit and Control Association), PMI (Project Management Institute)                       | Decision support systems for market analysis and trend forecasting via non-proprietary analytics tools; open frameworks for summarizing procurement research and vendor evaluations |


## Reviews
* https://www.smallnetbuilder.com/

## Terminology
* https://homenetworkadmin.com/
* https://www.asus.com/us/support/faq/1011438/
https://www.infosecinstitute.com/resources/network-security-101/rts-threshold-configuration-improved-wireless-network-performance/
* https://trainingcamp.com/articles/optimizing-wireless-network-performance-with-rts-cts-and-fragmentation-thresholds/
* https://superuser.com/questions/176219/in-wireless-networks-what-does-dtim-do-and-can-it-increase-wireless-network-per
* https://infosecacademy.com/optimizing-wireless-network-performance-with-rts-cts-and-fragmentation-thresholds/
* https://homenetworkadmin.com/what-is-beacon-interval/
* https://www.7signal.com/news/blog/controlling-beacons-boosts-wi-fi-performance
* https://forum.openwrt.org/t/dtim-period-and-beacon-interval-relationship/145269

## IP Addresses
* https://ipinstructor.com/working-ip-addresses-for-popular-websites/

## VOIP + VPN

https://support.ooma.com/home/advanced-connections-and-service-ports/

https://help.webex.com/en-us/b2exve/Port-Reference-for-Cisco-Webex-Calling-Value-Added-Resellers

https://help.webex.com/en-us/WBX264/How-Do-I-Allow-Webex-Meetings-Traffic-on-My-Network

https://d1nmyq4gcgsfi5.cloudfront.net/fileMedia/4588769e-3624-4778-9aa6-9456e8336a2f/URL%20API%20WBS%2027%20Ref%20Guide.pdf

https://www.dslreports.com/forum/r32629626-Price-I-just-don-t-get-it~start=30

http://www.dslreports.com/faq/15643

https://www.xfinity.com/networkmanagement

* https://gilks.github.io/post/cisco-hostscan-bypass/

## WAP GSM 
* https://help.salesforce.com/s/articleView?id=mktg.mc_moc_media_response.htm&type=5

* https://www.smsglobal.com/blog/mms-explained/

## Podcasts
* https://weworkremotely.com/the-remote-show-podcast/
* https://tunein.com/podcasts/Technology-Podcasts/Codeish-p1214694/
* https://sharkbytes.transistor.fm/

## Glossary
* https://www.computerhope.com/jargon/acronyms.htm
* https://wiki.dd-wrt.com/wiki/index.php/Glossary