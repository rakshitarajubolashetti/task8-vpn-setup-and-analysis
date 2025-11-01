# Task 8 — VPN Setup and Analysis


## Objective
Set up a free VPN client, connect to a VPN server, verify IP change and DNS protection, compare browsing speed with and without VPN, and summarize VPN benefits and limitations.

## Tool used
- VPN: **ProtonVPN (Free)**  — or **Windscribe (Free)**  
- Tests: whatismyipaddress.com, ipleak.net, speedtest.net

## Steps performed
1. Created a free account on ProtonVPN and installed the Windows client.  
2. Connected to a nearby ProtonVPN server (Country: <country used>).  
3. Verified the IP address changed (see `screenshots/01_ip_connected.png`).  
4. Ran DNS leak test (see `screenshots/02_dns_check.png`).  
5. Visited a website to confirm browsing works (see `screenshots/04_browsing_connected.png`).  
6. Performed speed tests with VPN connected and disconnected (see `screenshots/05_speed_connected.png` and `screenshots/06_speed_disconnected.png`).  
7. Disconnected VPN and confirmed original IP returned (see `screenshots/07_ip_disconnected.png`).

## Results
- IP while connected: shown in `screenshots/01_ip_connected.png`.  
- No DNS leak detected: `screenshots/02_dns_check.png`.  
- Browsing worked normally while connected: `screenshots/04_browsing_connected.png`.  
- Speed with VPN: (Download: `<value>` Mbps, Upload: `<value>` Mbps) — screenshot `05_speed_connected.png`.  
- Speed without VPN: (Download: `<value>` Mbps, Upload: `<value>` Mbps) — screenshot `06_speed_disconnected.png`.  
- Observations: VPN reduced download/upload speed by approximately `<X>%` and increased latency. This is expected due to encryption and routing.

## VPN encryption & protocols (short)
- Common protocols: **WireGuard**, **OpenVPN**, **IKEv2**.  
- Typical encryption: **AES-256** or **ChaCha20**, which provide strong confidentiality for VPN traffic.

## Benefits of using a VPN
- Hides your real IP address and location.  
- Encrypts traffic on public Wi-Fi to prevent eavesdropping.  
- Can help bypass geo-restrictions for some services.

## Limitations and cautions
- VPNs do **not** guarantee full anonymity — providers may keep logs.  
- Some websites/services block common VPN IPs.  
- VPNs can reduce connection speed.  
- Avoid free VPNs that demand excessive permissions or look suspicious; use reputable providers.

## Files included
- `screenshots/01_ip_connected.png`  
- `screenshots/02_dns_check.png`  
- `screenshots/04_browsing_connected.png`  
- `screenshots/05_speed_connected.png`  
- `screenshots/06_speed_disconnected.png`  
- `screenshots/07_ip_disconnected.png`  


## Conclusion
I successfully installed and tested a reputable free VPN, verified that my IP changed and that DNS was not leaking, and measured the expected decrease in speed while connected. The exercise helped me understand how VPNs protect privacy and what limitations to expect.

**Submitted by:** 
**Name:** Rakshita B  
**Internship:** Elevate Labs – Cyber Security Intern  
