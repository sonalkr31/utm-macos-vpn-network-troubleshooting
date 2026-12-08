# Fixing Ubuntu VM Internet Connectivity in UTM on macOS with an Active VPN

### A practical troubleshooting guide for UTM, QEMU, DHCP, DNS, NAT, IPv4, IPv6 and VPN routing

![Platform](https://img.shields.io/badge/Platform-macOS-lightgrey)
![Virtualization](https://img.shields.io/badge/Virtualization-UTM%20%2F%20QEMU-blue)
![Guest OS](https://img.shields.io/badge/Guest%20OS-Ubuntu-E95420)
![Networking](https://img.shields.io/badge/Networking-Emulated%20VLAN-green)
![VPN](https://img.shields.io/badge/VPN-Red%20Shield-red)
![Status](https://img.shields.io/badge/IPv4-Working-brightgreen)

## 1. Introduction

While setting up an Ubuntu virtual machine in UTM on my Mac for cybersecurity research and laboratory projects, I encountered a frustrating networking issue.

The macOS host had a working internet connection through Red Shield VPN, but the Ubuntu guest could not access the internet.

The virtual machine had an assigned IPv4 address and an active network interface. However, external connectivity, DNS resolution and package installation were failing.

Restarting the network connection and manually configuring the default gateway and DNS server initially did not resolve the problem.

This led me to investigate the entire networking stack, from the Ubuntu guest operating system to the UTM/QEMU virtual networking backend and macOS VPN routing.

This repository documents:

- The original networking problem.
- The troubleshooting methodology.
- Linux and macOS diagnostic commands.
- NetworkManager and DHCP configuration.
- Default gateway and DNS configuration.
- UTM Emulated VLAN networking.
- VPN routing behavior on macOS.
- Successful TCP, TLS and HTTP connectivity validation.
- Public IPv4 address verification.
- IPv6 connectivity limitations.
- The final working configuration.

The purpose of this guide is not simply to provide commands to copy and paste. It is to explain why each command is used, what its output means and how to systematically troubleshoot similar problems.

## 2. Environment

| Component | Configuration |
|---|---|
| Host operating system | macOS |
| Host architecture | Apple Silicon / ARM64 |
| Virtualization software | UTM |
| Virtualization backend | QEMU |
| Guest operating system | Ubuntu ARM64 |
| VPN provider | Red Shield VPN |
| Virtual network mode | Emulated VLAN |
| Virtual network adapter | virtio-net-pci |
| Linux network interface | enp0s1 |
| Network management | NetworkManager |
| Connection profile | netplan-enp0s1 |
| DNS management | systemd-resolved |
| IPv4 configuration | DHCP |
| IPv4 guest address | 10.0.2.15/24 |
| Virtual gateway | 10.0.2.2 |
| Virtual DNS server | 10.0.2.3 |

The addresses above correspond to my QEMU virtual network configuration. Other UTM configurations may use different addresses and interface names.

## 3. Problem Description

The macOS host could access the internet while connected to the VPN, but Ubuntu could not.

The following symptoms were observed:

- The Ubuntu network interface was active.
- The VM had a private IPv4 address.
- The default IPv4 route was missing.
- No usable DNS server was configured on the interface.
- External HTTPS connections failed.
- DNS resolution failed.
- Restarting the NetworkManager connection did not initially resolve the issue.
- Manually adding a gateway and DNS server did not immediately restore connectivity.

This demonstrated an important networking principle:

**Having an IP address does not necessarily mean a system has internet connectivity.**

A functioning network connection also requires appropriate routing, working name resolution when using domain names, and a functional path through the underlying network infrastructure.

## 4. Network Architecture

The final working network architecture can be represented as follows:

```mermaid
flowchart TD
    A["Ubuntu VM<br/>10.0.2.15/24"]
    B["VirtIO Network Adapter<br/>enp0s1"]
    C["QEMU Emulated VLAN<br/>Userspace Networking"]
    D["Virtual Gateway<br/>10.0.2.2"]
    E["Virtual DNS<br/>10.0.2.3"]
    F["macOS Networking Stack"]
    G["VPN Tunnel<br/>utun4"]
    H["Internet"]

    A --> B
    B --> C
    C --> D
    C --> E
    D --> F
    E --> F
    F --> G
    G --> H
```

This is a simplified logical representation of the observed working configuration.

QEMU userspace networking allows the guest to communicate with external networks using networking facilities provided by the host.

The VPN was observed to control external IPv4 routing on macOS. Public IP tests subsequently showed that the host and guest used the same public IPv4 exit.

This does not independently prove that every guest protocol or DNS request was protected by the VPN.

## 5. Initial Network Diagnostics

### 5.1 Check the network interface

```bash
ip -br addr
```

Initial output:

```text
lo       UNKNOWN    127.0.0.1/8 ::1/128
enp0s1   UP         10.0.2.15/24
```

Explanation:

- `ip` is the Linux network configuration utility.
- `-br` requests brief output.
- `addr` displays assigned network addresses.
- `lo` is the loopback interface.
- `enp0s1` is the virtual Ethernet interface.
- `UP` indicates that the interface is operationally up.
- `10.0.2.15/24` is the assigned private IPv4 address.

The interface was active and had an IPv4 address. Therefore, the problem was not simply an absent network adapter or missing IPv4 address.

### 5.2 Inspect the routing table

```bash
ip route
```

Initial output:

```text
10.0.2.0/24 dev enp0s1 proto kernel scope link src 10.0.2.15 metric 100
```

The routing table contained only the directly connected local network.

The expected default route was missing:

```text
default via 10.0.2.2 dev enp0s1
```

Without a suitable default route, Ubuntu did not know where to send IPv4 traffic destined for external networks.

This was the first confirmed configuration problem.

### 5.3 Inspect DNS configuration

```bash
resolvectl status
```

Initial output:

```text
Global
    Protocols: -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
    resolv.conf mode: stub

Link 2 (enp0s1)
    Current Scopes: none
    Protocols: -DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
    Default Route: no
```

The interface did not have a usable DNS configuration.

This was the second confirmed configuration problem.

At this stage, Ubuntu had:

| Network component | Status |
|---|---|
| Network interface | Active |
| IPv4 address | Assigned |
| Local network route | Available |
| Default IPv4 route | Missing |
| DNS configuration | Missing |
| Internet connectivity | Failed |

## 6. Investigating NetworkManager

NetworkManager manages network interfaces, connection profiles, DHCP configuration and associated networking settings.

First, identify the available connections:

```bash
nmcli connection show
```

The relevant connection profile was:

```text
netplan-enp0s1
```

It is important to distinguish between the network interface and the connection profile:

```text
Network interface:  enp0s1
Connection profile: netplan-enp0s1
```

The connection profile is not an executable command.

Typing the profile name directly into the terminal results in:

```text
netplan-enp0s1: command not found
```

Instead, the profile must be managed using `nmcli`.

### 6.1 Restart the network connection

```bash
sudo nmcli connection down "netplan-enp0s1"
sudo nmcli connection up "netplan-enp0s1"
```

Observed output:

```text
Connection 'netplan-enp0s1' successfully deactivated
Connection successfully activated
```

Deactivating and reactivating the connection reapplies its configuration and normally initiates automatic network configuration when DHCP is enabled.

However, the default route and DNS configuration were still missing after the initial attempts.

A successful NetworkManager activation message does not guarantee working internet connectivity.

**Warning:** These commands temporarily interrupt networking. Avoid running them over SSH unless you have an alternative way to access the system.

### 6.2 Inspect IPv4 configuration

```bash
nmcli connection show "netplan-enp0s1" | \
grep -E 'ipv4\.(method|gateway|never-default|ignore-auto-routes|ignore-auto-dns|dns)'
```

Observed output:

```text
ipv4.method:                 auto
ipv4.dns:                    --
ipv4.dns-search:             --
ipv4.dns-options:            --
ipv4.dns-priority:           0
ipv4.gateway:                --
ipv4.ignore-auto-routes:     no
ipv4.ignore-auto-dns:        no
ipv4.never-default:          no
```

Explanation:

| Setting | Meaning |
|---|---|
| ipv4.method auto | Use automatic IPv4 configuration |
| ipv4.gateway -- | No manually configured gateway |
| ipv4.dns -- | No manually configured DNS server |
| ipv4.never-default no | Allow the connection to provide a default route |
| ipv4.ignore-auto-routes no | Accept automatically provided routes |
| ipv4.ignore-auto-dns no | Accept automatically provided DNS settings |

The profile was already configured to accept automatic network configuration.

The empty gateway and DNS fields did not necessarily indicate an incorrect profile because these values can be supplied dynamically through DHCP.

### 6.3 Reapply automatic IPv4 settings

To ensure the connection was configured correctly, I executed:

```bash
sudo nmcli connection modify "netplan-enp0s1" \
  ipv4.method auto \
  ipv4.never-default no \
  ipv4.ignore-auto-routes no \
  ipv4.ignore-auto-dns no
```

Then reactivated the connection:

```bash
sudo nmcli connection down "netplan-enp0s1"
sudo nmcli connection up "netplan-enp0s1"
```

Checked the routing table again:

```bash
ip route
```

The default route was still missing at this stage.

Because the original profile already contained the correct settings, this modification cannot be identified as the definitive fix.

On systems where Netplan generates the NetworkManager profile, persistent configuration changes may also need to be made in the appropriate Netplan configuration.

## 7. Temporarily Restoring the Default Gateway

To determine whether the missing route was the only problem, I manually added the expected QEMU virtual gateway.

```bash
sudo ip route replace default via 10.0.2.2 dev enp0s1
```

Verified the routing table:

```bash
ip route
```

Output:

```text
default via 10.0.2.2 dev enp0s1
10.0.2.0/24 dev enp0s1 proto kernel scope link src 10.0.2.15 metric 100
```

The default route was now present.

Next, I checked which route Linux would select for an external destination:

```bash
ip route get 1.1.1.1
```

Output:

```text
1.1.1.1 via 10.0.2.2 dev enp0s1 src 10.0.2.15 uid 1000
    cache
```

This confirmed that Linux would select:

- Gateway: 10.0.2.2
- Interface: enp0s1
- Source IPv4 address: 10.0.2.15

However, route selection alone does not prove that packets can successfully reach the destination.

The manually added route is a runtime modification and may disappear after a reboot or network reconnection.

## 8. Temporarily Configuring DNS

The next step was to restore DNS configuration.

```bash
sudo resolvectl dns enp0s1 10.0.2.3
```

Configured the interface as suitable for default DNS queries:

```bash
sudo resolvectl default-route enp0s1 yes
```

Verified the configuration:

```bash
resolvectl status
```

Output:

```text
Link 2 (enp0s1)
    Current Scopes: DNS
    Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
    DNS Servers: 10.0.2.3
    Default Route: yes
```

The DNS configuration was now present.

The DNS default-route setting is not the same as the kernel's default IP route. It determines whether the interface should be considered for default DNS resolution.

These DNS commands also modify runtime configuration rather than guaranteeing persistence across reboots.

## 9. Testing Connectivity Without DNS

At this stage, the guest had:

- An active interface.
- A private IPv4 address.
- A manually configured default gateway.
- A manually configured DNS server.

To isolate DNS from the remaining networking problem, I attempted an HTTPS connection directly to an external IP address.

```bash
curl -4 -I --connect-timeout 10 https://1.1.1.1
```

Output:

```text
curl: (7) Failed to connect to 1.1.1.1 port 443 after 0 ms:
Could not connect to server
```

DNS resolution also failed:

```bash
resolvectl query example.com
```

Output:

```text
example.com: resolve call failed:
All attempts to contact name servers or networks failed
```

This was a significant finding.

Even after restoring the guest's routing and DNS configuration, an external TCP connection could not be established.

Because the HTTPS test used an IP address directly, the failure could not be explained solely by DNS.

The investigation therefore needed to extend beyond the Ubuntu guest to the virtual networking backend and macOS host.

## 10. Investigating macOS Networking

The following commands were executed on the macOS host, not inside Ubuntu.

### 10.1 List network interfaces

```bash
ifconfig
```

To display only interface names:

```bash
ifconfig | /usr/bin/grep -E '^[a-zA-Z0-9]+:'
```

I initially encountered an error when using `grep -E` because my shell appeared to substitute ripgrep (`rg`) for grep.

Using `/usr/bin/grep` explicitly bypasses that substitution.

To investigate how the shell resolves a command:

```bash
type grep
```

### 10.2 Inspect the macOS IPv4 routing table

```bash
netstat -rn -f inet
```

Relevant output:

```text
Destination    Gateway        Flags     Netif
0/1            link#20        UScg      utun4
default        192.168.0.1    UGScg     en0
128.0/1        link#20        USc       utun4
```

This revealed that the VPN had installed two more-specific IPv4 routes:

```text
0.0.0.0/1
128.0.0.0/1
```

Together, these routes cover the entire IPv4 address space.

They are more specific than the ordinary default route:

```text
0.0.0.0/0
```

Operating systems generally select the most specific matching route through longest prefix matching.

Therefore, external IPv4 traffic could be directed through the VPN interface even though the physical network default gateway remained visible in the routing table.

More-specific exceptions can still override these VPN routes.

### 10.3 Determine the selected route

```bash
route -n get 1.1.1.1
```

Relevant output:

```text
route to: 1.1.1.1
destination: default
mask: 128.0.0.0
interface: utun4
mtu: 1280
```

This confirmed that macOS selected the VPN tunnel interface `utun4` for the tested destination.

The MTU of 1280 bytes was also observed.

MTU stands for Maximum Transmission Unit. VPN interfaces frequently use smaller MTUs to accommodate encapsulation overhead.

No evidence was collected that MTU was responsible for this particular failure.

### 10.4 Inspect registered VPN connections

```bash
scutil --nc list
```

The registered Hack The Box OpenVPN profiles appeared disconnected.

However, the routing table showed an active tunnel route associated with the host's VPN environment.

This demonstrates that `scutil --nc list` should not be treated as a complete inventory of every possible VPN implementation.

### 10.5 Inspect system proxy settings

```bash
scutil --proxy
```

The output did not indicate an enabled conventional HTTP or HTTPS system proxy.

This helped distinguish the observed tunnel-based routing behavior from conventional system proxy configuration.

### 10.6 Inspect system extensions

```bash
systemextensionsctl list
```

An activated OpenVPN network extension was present.

An installed or activated network extension does not necessarily mean that its corresponding VPN connection is currently established.

## 11. Final Working UTM Configuration

The configuration that ultimately worked was UTM's Emulated VLAN networking mode.

### Configuration procedure

1. Shut down the Ubuntu virtual machine completely.
2. Open UTM.
3. Select the Ubuntu virtual machine.
4. Open the virtual machine settings.
5. Navigate to Network.
6. Select Emulated VLAN as the network mode.
7. Select virtio-net-pci as the emulated network card.
8. Retain the existing MAC address unless there is a specific reason to change it.
9. Save the configuration.
10. Start the virtual machine.

    
    ### UTM Network Configuration Screenshot
    
<img width="1824" height="1528" alt="utm-emulated-vlan" src="https://github.com/user-attachments/assets/6b9f6442-a299-479f-8d53-b40eb543a32f" />

<img width="1126" height="621" alt="image" src="https://github.com/user-attachments/assets/afe09b6a-e7ea-43b9-affb-4296d2001f61" />


*Figure 1. Working UTM Emulated VLAN configuration using virtio-net-pci.*

Final configuration:

| Setting | Value |
|---|---|
| Network Mode | Emulated VLAN |
| Emulated Network Card | virtio-net-pci |
| MAC Address | Existing VM MAC address |
| IPv4 Configuration | Automatic / DHCP |
| Port Forwarding | Not required for outbound internet access |

QEMU Emulated VLAN uses userspace networking. In the default configuration observed here, QEMU provides the guest with a private virtual network, virtual gateway and DNS forwarding facility.

This mode is worth testing when host-managed virtual networking does not behave as expected with a macOS VPN.

However, VPN compatibility can vary between providers, protocols, operating system versions and UTM configurations.

## 12. Final Red Shield VPN Configuration

The following VPN preferences were observed in the working environment:

| VPN setting | Observed value |
|---|---|
| Protocol | Auto |
| Kill Switch | Disabled |
| VPN Only Access | Disabled |
| Local Network Access | Enabled |

    ### VPN Configuration Screenshot

<img width="316" height="543" alt="image" src="https://github.com/user-attachments/assets/d3cf44dd-bd75-4e54-887d-24cb467ff1fc" />


*Figure 2. Observed VPN network preferences in the working environment.*

Local Network Access allows communication with local network resources according to the VPN application's implementation.

VPN filtering, local-network restrictions and kill-switch policies can affect virtual networking.

### Important security warning

Disabling a VPN kill switch or VPN-only restriction can allow traffic to leave the system outside the VPN if the tunnel disconnects.

The settings above document the observed working environment. They are not a universal recommendation to disable VPN security protections.

If your security requirements prohibit non-VPN traffic, do not weaken these protections without understanding the consequences.

Test VPN compatibility in a controlled environment and restore any required protections afterward.

The exact VPN setting or event that caused connectivity to recover was not isolated during this investigation.

## 13. Verifying Automatic Network Configuration

After the network recovered, I checked the Ubuntu configuration again.

```bash
ip -br addr
```

Output:

```text
lo       UNKNOWN    127.0.0.1/8 ::1/128
enp0s1   UP         10.0.2.15/24
```

Next:

```bash
ip route
```

Output:

```text
default via 10.0.2.2 dev enp0s1 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev enp0s1 proto kernel scope link src 10.0.2.15 metric 100
```

The most important difference was:

```text
proto dhcp
```

This indicates that the default route was now associated with DHCP configuration rather than merely being the previously added manual route.

DNS configuration was also available:

```bash
resolvectl status
```

Output:

```text
Link 2 (enp0s1)
    Current Scopes: DNS
    Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
    Current DNS Server: 10.0.2.3
    DNS Servers: 10.0.2.3
    Default Route: yes
```

The guest now had the expected IPv4 address, gateway and DNS configuration.

## 14. Validating TCP and TLS Connectivity

To verify that the network path was functional, I executed:

```bash
curl -4 -v --connect-timeout 10 https://1.1.1.1
```

Relevant output:

```text
Trying 1.1.1.1:443...

TLSv1.3 (OUT), TLS handshake, Client hello (1):
TLSv1.3 (IN), TLS handshake, Server hello (2):

SSL connection using TLSv1.3 /
TLS_AES_256_GCM_SHA384 /
X25519MLKEM768 / id-ecPublicKey

SSL certificate verified via OpenSSL.

Established connection to 1.1.1.1
(1.1.1.1 port 443) from 10.0.2.15

using HTTP/2

HTTP/2 301
location: https://one.one.one.one/
server: cloudflare
```

This confirmed several important networking and security functions:

1. The operating system selected a usable route.
2. A TCP connection was established.
3. The TLS 1.3 handshake completed successfully.
4. The server certificate was successfully verified.
5. An HTTP request was transmitted.
6. A valid HTTP response was received.

HTTP status code 301 indicates a permanent redirect, not a connectivity failure.

This test provided stronger evidence of functional HTTPS connectivity than relying solely on ICMP ping.

## 15. Validating DNS Resolution

```bash
resolvectl query example.com
```

Output:

```text
example.com: 172.66.147.243
             104.20.23.154

Information acquired via protocol DNS in 73.7ms.
Data from: network
```

This confirmed successful DNS resolution.

The returned IP addresses may change over time.

The output also indicated that the response was not authenticated and was not acquired through an encrypted transport as reported by systemd-resolved.

Therefore, successful DNS resolution should not be interpreted as proof of encrypted DNS or complete VPN DNS-leak protection.

## 16. Validating Complete HTTPS Connectivity

```bash
curl -4 -I --connect-timeout 10 https://example.com
```

Output:

```text
HTTP/2 200
content-type: text/html; charset=utf-8
server: cloudflare
```

HTTP status code 200 confirmed that the requested resource was successfully reached.

Unlike the previous direct-IP test, this test also required successful domain-name resolution.

The complete IPv4 application communication path was now functional for the tested endpoint:

```text
DNS Resolution
      |
      v
IP Routing
      |
      v
TCP Connection
      |
      v
TLS Handshake
      |
      v
HTTP Request
      |
      v
HTTP Response: 200 OK
```

## 17. Verifying the VPN Public IPv4 Exit

Restoring internet connectivity was not the only objective.

I also wanted to determine whether the Ubuntu VM and macOS host were using the same public IPv4 exit while the VPN was connected.

On Ubuntu:

```bash
curl -4 --max-time 15 https://api.ipify.org
echo
```

On macOS:

```bash
curl -4 --max-time 15 https://api.ipify.org
echo
```

Both systems returned the same public IPv4 address.

The actual public address has been redacted from this public documentation.

```text
Ubuntu VM:  [REDACTED_PUBLIC_IPV4]
macOS Host: [REDACTED_PUBLIC_IPV4]

Result: MATCH
```

Combined with the observed macOS VPN routing table, this provided strong evidence that the tested guest and host IPv4 HTTPS connections used a common public exit while the VPN was active.

However, this does not prove:

- All guest applications use the VPN.
- All UDP traffic follows the same path.
- DNS requests cannot leak.
- IPv6 traffic is protected.
- Traffic will remain protected if the VPN disconnects.
- The VM is completely anonymous.

A complete VPN leak assessment requires additional testing.

## 18. Investigating IPv6 Connectivity

Although IPv4 connectivity was restored, I also investigated IPv6.

### 18.1 Inspect IPv6 routes

```bash
ip -6 route
```

Output:

```text
fe80::/64 dev enp0s1 proto kernel metric 1024 pref medium
fec0::/64 dev enp0s1 proto ra metric 100 pref medium
default via fe80::2 dev enp0s1 proto ra metric 20100 pref medium
```

The guest had IPv6 routes and a default route learned through Router Advertisement.

However, having an IPv6 default route does not guarantee functional external IPv6 connectivity.

### 18.2 Test IPv6 connectivity using a domain name

```bash
curl -6 --max-time 10 https://api64.ipify.org
echo
```

Output:

```text
curl: (6) Could not resolve host: api64.ipify.org
```

### 18.3 Query the AAAA record

```bash
resolvectl query --type=AAAA api64.ipify.org
```

Output:

```text
resolve call failed:
Name 'api64.ipify.org' does not have any RR of the requested type
```

This showed that the configured resolution path did not return the requested AAAA record during the test.

It does not establish that the domain has no AAAA record globally.

### 18.4 Test IPv6 directly without DNS

```bash
curl -6 -I --connect-timeout 10 \
'https://[2606:4700:4700::1111]/'
```

Output:

```text
curl: (7) Failed to connect to 2606:4700:4700::1111
port 443 after 4060 ms: Could not connect to server
```

The direct IPv6 test also failed.

### IPv6 conclusion

- IPv6 routes were present.
- The tested IPv6 DNS lookup failed.
- The direct external IPv6 HTTPS connection failed.
- External IPv6 connectivity was not functional for the tested endpoint.
- The precise IPv6 failure mechanism was not established.
- No successful external IPv6 connection was observed.

The cybersecurity laboratory was therefore continued using the working IPv4 configuration.

IPv6 was not disabled as part of the documented troubleshooting session.

A failed IPv6 test alone does not prove that IPv6 leaks are impossible under every network condition.

## 19. Final Results

### Successful Network Recovery
<img width="1398" height="253" alt="image" src="https://github.com/user-attachments/assets/32447768-0994-4426-9697-4cbb6e4bebbc" />

<img width="662" height="645" alt="image" src="https://github.com/user-attachments/assets/a30b4dae-62d2-4490-95ea-4bb254045967" />


*Figure 3. Successful routing, DNS and HTTPS connectivity validation.*

| Component | Before troubleshooting | Final result |
|---|---|---|
| Network interface | Active | Active |
| IPv4 address | Assigned | Assigned |
| Default gateway | Missing | Available through DHCP |
| DNS server | Missing | Available |
| External TCP connection | Failed | Successful |
| TLS handshake | Failed to reach handshake | Successful |
| Certificate verification | Not reached | Successful |
| DNS resolution | Failed | Successful |
| HTTPS connectivity | Failed | HTTP 200 OK |
| Host and guest public IPv4 | Not verified | Matching |
| External IPv6 connectivity | Not established | Tested connections failed |

## 20. Recommended Troubleshooting Procedure

If you encounter a similar problem, do not immediately start changing configuration files.

Follow a structured troubleshooting process.

```mermaid
flowchart TD
    A["Ubuntu VM has no internet"] --> B{"Interface active?"}
    B -- No --> C["Check UTM network adapter"]
    B -- Yes --> D{"IPv4 address assigned?"}
    D -- No --> E["Investigate DHCP and NetworkManager"]
    D -- Yes --> F{"Default route available?"}
    F -- No --> G["Investigate gateway and DHCP routes"]
    F -- Yes --> H{"Direct IPv4 HTTPS works?"}
    H -- No --> I["Investigate QEMU networking, host routing, VPN and firewall"]
    H -- Yes --> J{"DNS resolution works?"}
    J -- No --> K["Investigate DNS configuration"]
    J -- Yes --> L{"Domain-based HTTPS works?"}
    L -- No --> M["Investigate TLS, application or proxy"]
    L -- Yes --> N["Verify public IP and IPv6 behavior"]
    N --> O["Document working configuration"]
```

### Step 1 — Inspect interfaces

```bash
ip -br link
ip -br addr
```

### Step 2 — Inspect routing

```bash
ip route
ip route get 1.1.1.1
```

### Step 3 — Inspect NetworkManager

```bash
nmcli device status
nmcli connection show
nmcli -f GENERAL,IP4,DHCP4 device show enp0s1
```

### Step 4 — Inspect DNS

```bash
resolvectl status
resolvectl query example.com
```

### Step 5 — Test external connectivity without DNS

```bash
curl -4 -I --connect-timeout 10 https://1.1.1.1
```

### Step 6 — Test complete HTTPS connectivity

```bash
curl -4 -I --connect-timeout 10 https://example.com
```

### Step 7 — Inspect the macOS host

```bash
netstat -rn -f inet
route -n get 1.1.1.1
scutil --nc list
scutil --proxy
systemextensionsctl list
```

### Step 8 — Review UTM networking

Check whether Emulated VLAN provides working connectivity with the current VPN configuration.

### Step 9 — Compare public IPv4 addresses

Run on both host and guest:

```bash
curl -4 --max-time 15 https://api.ipify.org
echo
```

### Step 10 — Investigate IPv6 separately

```bash
ip -6 route
resolvectl query --type=AAAA api64.ipify.org
curl -6 --max-time 10 https://api64.ipify.org
```

## 21. Quick Recovery Configuration

The following is a condensed recovery procedure based on the working environment.

Use it only after confirming that your UTM network mode, interface name and connection profile correspond to this setup.

### UTM

```text
Network Mode: Emulated VLAN
Network Adapter: virtio-net-pci
```

### Ubuntu

Identify the connection profile:

```bash
nmcli connection show
```

Configure automatic IPv4 settings:

```bash
sudo nmcli connection modify "netplan-enp0s1" \
  ipv4.method auto \
  ipv4.never-default no \
  ipv4.ignore-auto-routes no \
  ipv4.ignore-auto-dns no
```

Reactivate the connection:

```bash
sudo nmcli connection down "netplan-enp0s1"
sudo nmcli connection up "netplan-enp0s1"
```

Verify:

```bash
ip -br addr
ip route
resolvectl status
```

Expected configuration for this QEMU network:

```text
IPv4 address: 10.0.2.15/24
Gateway:      10.0.2.2
DNS server:   10.0.2.3
```

If the default route and DNS configuration remain missing, the following runtime modifications can be used as diagnostic workarounds:

```bash
sudo ip route replace default via 10.0.2.2 dev enp0s1

sudo resolvectl dns enp0s1 10.0.2.3

sudo resolvectl default-route enp0s1 yes
```

Do not use these addresses blindly on a different virtual network.

These commands are not a guaranteed permanent fix and did not immediately restore connectivity during my initial investigation.

Finally:

```bash
curl -4 -I --connect-timeout 10 https://1.1.1.1

resolvectl query example.com

curl -4 -I --connect-timeout 10 https://example.com
```

If direct-IP HTTPS still fails, investigate the host networking, virtual network backend, VPN policies and firewall configuration rather than repeatedly changing DNS servers.

## 22. Additional Diagnostic Commands

The following commands are useful for deeper investigation. They are supplementary recommendations and were not all executed during the original troubleshooting session.

### Inspect DHCP and NetworkManager logs

```bash
sudo journalctl -u NetworkManager -b --no-pager
```

### Inspect effective Netplan configuration

```bash
sudo netplan get
```

### Inspect interface statistics

```bash
ip -s link show enp0s1
```

### Inspect neighbor mappings

```bash
ip neigh
```

### Inspect listening network services

```bash
sudo ss -tulnp
```

### Inspect active TCP connections

```bash
ss -tan
```

### Inspect firewall configuration

```bash
sudo ufw status verbose
sudo nft list ruleset
```

### Capture DHCP traffic

If tcpdump is installed:

```bash
sudo tcpdump -ni enp0s1 'udp port 67 or udp port 68'
```

This can help investigate whether DHCP requests and responses are being exchanged.

### Capture DNS traffic

```bash
sudo tcpdump -ni enp0s1 'port 53'
```

### Inspect traffic to the HTTPS test endpoint

```bash
sudo tcpdump -ni enp0s1 'host 1.1.1.1 and tcp port 443'
```

Packet captures can help distinguish between missing requests, unanswered requests, connection resets and successful protocol exchanges.

Press Ctrl+C to stop tcpdump.

Capture only traffic you are authorized to inspect. Packet captures may contain sensitive information.

## 23. Verify Persistence After Reboot

A working runtime configuration is not necessarily a persistent configuration.

As a recommended follow-up test, reboot the virtual machine when it is safe to do so.

```bash
sudo reboot
```

After restarting:

```bash
ip -br addr
ip route
resolvectl status
curl -4 -I --connect-timeout 10 https://example.com
```

Confirm that the default route and DNS configuration return automatically without requiring manual commands.

Repeat the host and guest public IPv4 comparison if VPN routing is important to your use case.

Reboot persistence was not independently established in the original diagnostic evidence documented here.

## 24. Common Mistakes to Avoid

### Mistake 1: Assuming an assigned IP address means internet access

An IP address alone is insufficient. Routing and the underlying network path must also function.

### Mistake 2: Assuming every networking issue is a DNS issue

If a direct-IP HTTPS connection fails, DNS cannot be the sole explanation.

### Mistake 3: Using only ping to test internet connectivity

ICMP can be filtered while TCP and HTTPS remain functional.

### Mistake 4: Confusing a connection profile with a network interface

`netplan-enp0s1` is a NetworkManager connection profile.

`enp0s1` is the network interface.

### Mistake 5: Assuming manual configuration is permanent

Commands such as `ip route replace` and `resolvectl dns` modify runtime configuration.

### Mistake 6: Ignoring the host operating system

A virtual machine depends on its virtual networking backend and the host's networking environment.

### Mistake 7: Assuming matching public IP addresses prove complete VPN protection

Matching public IPv4 addresses validate the tested IPv4 exit, not every possible traffic path.

### Mistake 8: Disabling security controls without understanding their purpose

VPN kill switches and firewall restrictions may intentionally prevent traffic from escaping a protected network path.

### Mistake 9: Claiming a root cause without sufficient evidence

A recovered system does not automatically prove which individual setting caused the original failure.

## 25. Root Cause Analysis

### Confirmed observations

The Ubuntu guest initially lacked a default IPv4 route and usable DNS configuration.

Manually restoring these settings did not immediately restore external connectivity.

The macOS host was using VPN-controlled IPv4 routing through a tunnel interface.

Connectivity subsequently recovered in the documented UTM Emulated VLAN and VPN configuration.

The guest then had a DHCP-associated default route, working DNS configuration and successful external HTTPS connectivity.

### Possible contributing factors

- Incomplete automatic network configuration.
- Temporary QEMU userspace networking state.
- Interaction between virtual networking and host VPN routing.
- VPN traffic-filtering or local-network policies.
- Network initialization or reconnection behavior.

These are hypotheses, not individually verified causes.

### Final conclusion

The issue involved both missing guest network configuration and a broader connectivity failure that persisted after temporary guest-side corrections.

The final working configuration was established and validated using multiple independent network tests.

However, because several configuration and connection changes occurred during troubleshooting, the exact initiating failure and individual corrective action were not conclusively isolated.

A controlled reproduction with DHCP packet captures, NetworkManager logs and host-side observations would be required to establish a definitive root cause.

## 26. What I Learned

This investigation provided practical experience with:

- Linux network administration.
- macOS networking.
- Virtual machine network architecture.
- QEMU userspace networking.
- NetworkManager and Netplan.
- DHCP and automatic network configuration.
- IPv4 and IPv6 routing.
- DNS resolution.
- NAT and virtual gateways.
- VPN tunnel interfaces.
- Longest prefix matching.
- TCP connectivity testing.
- TLS handshake analysis.
- Certificate verification.
- HTTP response interpretation.
- Systematic troubleshooting.
- Evidence-based technical documentation.

The most important lesson was that effective troubleshooting requires understanding how the different layers of a system interact rather than repeatedly executing commands without interpreting their results.

## 27. References

- UTM Documentation: https://docs.getutm.app/
- QEMU Documentation: https://www.qemu.org/docs/master/
- NetworkManager Documentation: https://networkmanager.dev/docs/
- Netplan Documentation: https://netplan.readthedocs.io/
- Linux IP Routing Manual: https://man7.org/linux/man-pages/man8/ip-route.8.html
- systemd-resolved Documentation: https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html
- resolvectl Documentation: https://www.freedesktop.org/software/systemd/man/latest/resolvectl.html
- curl Documentation: https://curl.se/docs/
- Everything curl: https://everything.curl.dev/
- Ubuntu Documentation: https://documentation.ubuntu.com/

## 28. Contributing

If you encounter a similar issue with another VPN provider, macOS version, UTM release or Linux distribution, feel free to open an issue or contribute your findings.

When reporting an issue, include:

- macOS version.
- UTM version.
- Guest operating system and version.
- VPN provider and protocol.
- UTM network mode.
- Sanitized interface configuration.
- Sanitized routing table.
- DNS configuration.
- Relevant error messages.
- Whether direct-IP HTTPS works.
- Whether domain-based HTTPS works.

Please remove public IP addresses, VPN credentials, authentication tokens, private keys and other sensitive information before sharing diagnostic output.

## 29. Author

**Kumar Sonal**

Information Security Engineer | Cybersecurity Researcher | Critical Information Infrastructure Protection

GitHub: https://github.com/sonalkr31

LinkedIn: https://www.linkedin.com/in/sonal-kumar-cyber/

This repository is part of my practical cybersecurity learning and research journey, with a focus on building, troubleshooting, securing and documenting real technical environments.

If this guide helped you resolve your virtual machine networking problem, consider starring the repository or sharing your findings to help others.

## 30. License


This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.
