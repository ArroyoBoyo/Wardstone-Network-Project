# Stage 3, part 3: Building the MDF

[← Stage 3 overview](README.md)

Similar to the takeover section of the project, I decided to start at Layer 2 and build outwards from there, starting with the MDF closet.

The order:

1. The access switches
2. The distribution switches
3. The firewall
4. Routing between the distribution switches and the firewall
5. Gateways for STAFF and SERVERS
6. Cleaning up the management routing

## 1. The access switches

### Housekeeping

Starting with asw-01, I did the general housekeeping we established earlier in the project:

- Hostname
- Login banner
- Local user creation
- Local user applied as the login method
- Privileged mode password

SSH is enabled by default on Arista switches, and doesn't need a hostname and domain name to work.

However, **On a Cisco switch,** SSH isn't enabled by default. To enable it, you would need to do the following:

1. Configure a hostname and domain name
2. Generate the RSA key via 'crypto key generate RSA'
3. Set SSH to version 2
4. In VTY config mode, apply the local login and set SSH as the only transport method, which disables Telnet (VERY IMPORTANT)

### Management SVI

Now that SSH is enabled, the switch needs an address to SSH to. This is an SVI in the management VLAN (99) that i configured:

```
interface Vlan 99
   ip address 10.10.99.10/24
```

![asw-01 VLAN 99 SVI](images/03-asw01-mgmt-svi.png)

I also added a default route to what will be the management VLAN's gateway, the firewall at 10.10.99.1.

![asw-01 default route](images/03-asw01-default-route.png)

### The UNUSED VLAN

Before configuring the ports, as good practice, I created VLAN 999 "UNUSED" to hold all inactive ports. As each VLAN gets configured, its ports are moved out of 999 and into their respective VLANs.

![Creating VLAN 999](images/03-asw01-unused-vlan.png)

### Host ports

I started with the staff. For this build, I only put in 5 staff devices for visual purposes. In a real environment there would be dozens, but the thought process doesn't change, only the number of devices.

In production, there would be a patch panel with labeling leading back to each host's wall drop. This makes identifying host ports very easy, especially with up-to-date documentation.

As you can see, when ports are assigned to their VLANs, they're removed from the UNUSED VLAN.

![Ports into VLAN 10](images/03-asw01-staff-ports.png)

![STAFF VLAN named](images/03-asw01-staff-named.png)

I then created the remaining VLANs and configured their ports.

![All VLANs on asw-01](images/03-asw01-all-vlans.png)

### Uplinks to the distribution switches

The only ports left are the uplinks to the distribution switches. I made them trunks to carry our VLANs, changed the native VLAN to 998 (an unused VLAN in our network), and allowed only the VLANs that need to cross the link.

![Uplink allowed VLANs](images/03-asw01-uplink-allowed.png)

![Uplink native VLAN 998](images/03-asw01-uplink-native.png)

### AP ports

One thing a lot of techs forget is that the ports connected to the APs also need to be trunks. The AP handles multiple VLANs through the GUEST and STAFF wireless networks, so a single access VLAN won't work.

Notice that the native VLAN on the AP port is 99, instead of 998. I did this because the AP sends its DHCP request untagged, so the switch places it in the port's native VLAN, which here is the management VLAN. This automatically gives the AP a management address, which IT uses to manage the device.

Before, with native 998, and after, with native 99:

![AP trunks before](images/03-asw01-ap-trunk-before.png)

![AP trunks with native VLAN 99](images/03-asw01-ap-trunk-native99.png)

### PortFast and BPDU guard

Since this is an access switch, PortFast is enabled on the host ports so devices aren't stuck waiting on spanning tree before they can get on the network.

These ports also have BPDU guard. If someone plugs a switch into one of these ports, the port receives a BPDU and is shut down right away, before a loop can form.

![PortFast and BPDU guard](images/03-asw01-portfast-bpduguard.png)

**On a Cisco switch,** `spanning-tree portfast` only works on access ports. To enable PortFast on a trunk, like the AP port, you'd need `spanning-tree portfast trunk`. Arista's `spanning-tree portfast` applies to trunk ports as is.

### Edge security

The access layer is also where edge security lives: DHCP snooping, ARP inspection and port security. For the sake of this section, I'm not including them here, but they'd be configured almost identically to [Stage 2, part 4](../2-locking-it-down/04-port-management.md).

With that, asw-01's base configuration is complete. The same process as above was done on asw-02, the second access switch in the MDF.

![asw-02 SVI and VLANs](images/03-asw02-svi-vlans.png)

![asw-02 trunks](images/03-asw02-trunks.png)

## 2. The distribution switches

### Base setup

Although the distribution switches do a fundamentally different job, the initial setup is mostly the same: login banner, local users, an SVI for SSH, and so on.

![dsw-01 base config](images/03-dsw01-base.png)

No host devices connect to the distribution switches. Every port goes to an access switch, the firewall or the other distribution switch, so trunking takes priority over assigning VLANs.

### Trunks to the access switches

I configured trunks to asw-01 and asw-02, allowed the relevant VLANs, and matched native VLAN 998 so both sides agree.

![dsw-01 trunks to the access switches](images/03-dsw01-access-trunks.png)

### The link between the distribution switches

Next, I set up an LACP bundle (Po1) to the other distribution switch. LACP isn't a requirement here, but it adds bandwidth between the switches and redundancy if one of the links fails. Yes, performance would suffer with all traffic on a single link if one failed, but uptime is maintained while IT fixes the issue, which is the main point.

![LACP on Et3-4](images/03-dsw01-lacp.png)

I then configured the bundle as a trunk so it can carry multiple VLANs between the switches. For now, I've only allowed VLANs 10, 20, 50, 60 and 99, with 998 as the native VLAN. The other VLANs will be added when I configure the remaining buildings.

![Po1 trunk](images/03-dsw01-po1-trunk.png)

NOTE: Po1 shows "None" here because dsw-02 wasn't configured yet.

### The trunk to the firewall

Lastly on this switch for now, I configured Eth5 as a trunk to the firewall. For this link, I only allowed VLANs 20, 50 and 99, because the data those VLANs carry is highly sensitive, compared to generic STAFF data:

- **VLAN 20 (ATM):** customer, banking and financial information.
- **VLAN 50 (GUEST):** untrusted devices.
- **VLAN 99 (MGMT):** needs hard boundaries on which devices can talk on it.

Yes, security measures could be implemented on the switch, such as ACLs, but routing these through a dedicated security device like the firewall makes more sense for the weight these VLANs carry.

VLAN 10 (STAFF) and 60 (SERVERS) are trusted, high-traffic networks, so their gateways are configured directly on the distribution switches. This allows for more efficient routing, while 20, 50 and 99 are more sensitive but carry less traffic.

dsw-02 is shown below, where Et1 is its trunk to the firewall:

![dsw-02 trunks](images/03-dsw02-po1-forwarding.png)

### Why the distribution switches are Layer 3

Making the distribution switches Layer 3 wasn't strictly required. Every gateway could have stayed on the firewall, like in Stage 2. I went with Layer 3 because of the following reasons:

- **Staff to server traffic stays local.** Staff talk to the DC, file server and print server constantly. With the gateways on the switch, that traffic is routed at full speed instead of going up to the firewall and back down.
- **The firewall isn't a bottleneck.** It only handles traffic that needs inspecting: the internet, ATM, GUEST and MGMT VLANs.
- **Gateway redundancy.** With VRRP across both switches, losing dsw-01 doesn't take down the staff gateway. (configuration comes later, but was planned)
- **It's the standard two-tier design.** The distribution layer is where routing normally lives.

The trade-off: traffic between STAFF and SERVERS never passes through the firewall, so firewall rules don't control it. If that ever needs restricting, switch ACLs would handle it.

### dsw-02

dsw-02 got near-identical configurations: hostname, login banner, local users, an SVI for SSH, the same VLANs, trunks to the firewall and the MDF access switches, and the other half of Po1. Some ports are still in the default VLAN 1, but those will be addressed later.

![dsw-02 VLANs](images/03-dsw02-vlans.png)

![dsw-02 Po1](images/03-dsw02-port-channel.png)

### Issue: the wrong root bridge

**Issue:** When configuring the trunks, I noticed Po1 on dsw-02 showed "none" under the spanning tree forwarding VLANs. After configuring Po1 on dsw-02, the connection should have automatically agreed and formed.

After some investigation, I found that spanning tree was treating the Po connection as a redundant link. 

On one hand, this showed spanning tree doing its job and blocking a redundant path. On the other, Po1 is the wrong link to block, since it's essential for traffic between the two distribution switches.

Below is what I did to fix it:

![Po1 on dsw-02 showing None](images/03-dsw02-po1-none.png)

To investigate, I ran `show spanning-tree` on all 4 switches, and there it was: asw-02 was the root bridge. All the switches were at the default priority, so the lowest MAC address won, and asw-02 had it.

![dsw-01 with asw-02 as root](images/03-dsw01-stp-before.png)

![asw-02 as root](images/03-asw02-stp-root.png)

**Fix:** Set dsw-01 as the root bridge and dsw-02 as the backup. Arista runs MSTP by default, which puts all VLANs into one instance (0), so a single priority per switch covers every VLAN:

```
spanning-tree mst 0 priority 4096     ← dsw-01
spanning-tree mst 0 priority 8192     ← dsw-02
```

![dsw-01 priority 4096](images/03-dsw01-stp-priority.png)

![dsw-02 priority 8192](images/03-dsw02-stp-priority.png)

If I were using Cisco switches, I'd more than likely use Rapid PVST+ and set the primary and secondary root for each VLAN.

**Why i did this:** All traffic should flow through dsw-01, with each access switch's uplink to dsw-02 blocked as a backup. If dsw-01 or an uplink goes down, the backup takes over.

You can see spanning tree doing its job across the access switches, with dsw-01 as root:

![asw-01 with Et2 as alternate](images/03-asw01-stp-after.png)

And Po1 on dsw-02 now forwards the correct VLANs following the changes:

![Po1 forwarding on dsw-02](images/03-dsw02-po1-forwarding.png)

## 3. The firewall

### WAN

With the main MDF switch configurations complete, I moved on to the firewall. First was the WAN interface, so our LAN devices can reach the internet. I assigned it 10.10.254.2/30, with the edge router planned at 10.10.254.1/30.

![WAN interface](images/03-fw-wan.png)

### Failover to both distribution switches

**Issue:** The firewall has one link to each distribution switch, but in OPNsense each VLAN interface can only have one parent port. A VLAN on the dsw-01 link can't also live on the dsw-02 link.

**Fix:** A LAGG with port 0 (dsw-01) and port 2 (dsw-02), in failover mode, with port 0 as the primary.

![LAGG in failover mode](images/03-fw-lagg.png)

![LAGG assigned](images/03-fw-assignments.png)

**Why:** The LAGG treats both links as one interface for the VLANs to sit on. The link to dsw-01 handles all traffic, and the link to dsw-02 stays on standby in case dsw-01 goes down.

### VLAN interfaces

Next, I created the VLAN interfaces on the LAGG for 20 (ATM), 50 (GUEST) and 99 (MANAGEMENT), since their gateways live on the firewall as I mentioned earlier.

![VLANs 20, 50 and 99](images/03-fw-vlans.png)

I also added a new VLAN, 253 (ROUTING), for a small subnet between the firewall and the distribution switches. Since the distribution switches are Layer 3 and will be routing traffic, unlike a traditional Layer 2 switch, they need a link to the firewall to send traffic to the internet and get it back.

You may be asking, if the uplink to the firewall is Layer 3, how would you route multiple VLANs? That is discussed in the next section.

I chose a /28 specifically with expansion in mind, in case we add more firewalls or switches down the line.

![VLAN 253 added](images/03-fw-vlans-253.png)

I then assigned the interfaces, enabled them, and set each one's gateway address.

## 4. Routing between the distribution switches and the firewall

### The transit SVIs

Since the distribution switches still carry Layer 2 VLANs (20, 50 and 99) to the firewall, I couldn't just `no switchport` the firewall port. That would turn it into a routed port, which can't carry multiple VLANs.

Instead, VLAN 253 rides the same trunk, and each distribution switch gets an SVI in it. The firewall already has 10.10.253.1, so dsw-01 got 10.10.253.2 and dsw-02 got 10.10.253.3. Both switches' default route points to the firewall at 10.10.253.1.

dsw-02 shown:

![dsw-02 VLAN 253 SVI](images/03-dsw02-transit-svi.png)

### VRRP on the transit VLAN

We already have failover on the firewall and spanning tree for primary and backup paths. However, for the theme of this section, I wanted to add routing redundancy for host devices across the distribution switches in the case of failure.

To accomplish this, I configured VRRP between the distribution switches, so if one fails, there's still one address to route traffic to, no matter which switch is up.

This isn't only useful for the VLANs that use the distribution switches as their gateway, like STAFF and SERVERS. It also covers VLAN 253, where the firewall uses the shared VRRP address as the next hop for its routes back into the network. That way, traffic is protected in both directions.

Since .1 to .3 are already taken by the firewall and the two distribution switches, the VRRP address is 10.10.253.4.

On dsw-01, I made 2 changes:

- **Priority 110**, higher than the default 100, so dsw-01 is always the master while it's healthy.
- **Preempt with a 60 second reload delay**, so after dsw-01 reboots, it waits 60 seconds to settle before taking the master role back to avoid rapid flapping.

![dsw-01 VRRP priority and preempt](images/03-dsw01-vrrp253.png)

### Issue: both switches thought they were master

**Issue:** When checking the configurations, I noticed that both dsw-01 and dsw-02 showed themselves as the VRRP master. That shouldn't happen, since dsw-01 has the higher priority. The switches weren't receiving each other's VRRP updates.

![dsw-02 as master](images/03-dsw02-vrrp-master.png)

![dsw-01 as master](images/03-dsw01-vrrp-master.png)

**Fix:** I had added VLAN 253 to the firewall trunks, but not to Po1 between the switches. Seeing as the VRRP address was on the .253 subnet, the 2 switches were unable to communicate their configurations to each other.

After allowing 253 on Po1, the switches agreed, and dsw-01 took over as master.

![dsw-02 back to backup](images/03-dsw02-vrrp-fixed.png)

### Routes on the firewall

The switches already have their default route out to the firewall. Now the firewall needs routes back in, with 10.10.253.4 as the next hop. 

This is a 2-step process in OPNsense:

**1. The gateway.** After some research, i found that in OPNsense, a "gateway" isn't a default gateway. It's a next hop address that static routes can use. I created DSW_ROUTING at 10.10.253.4.

![DSW_ROUTING gateway](images/03-fw-gateway.png)

**2. The static routes.** These are only needed for networks that don't have an interface on the firewall: STAFF, SERVERS, and later VOICE. Right now, VLAN 10 (main building staff) is the only staff VLAN configured, so I added routes for 10.10.10.0/24 and 10.10.60.0/24 via DSW_ROUTING.

![STAFF route](images/03-fw-route-staff.png)

![Static routes](images/03-fw-routes.png)

Ping tests across VLAN 253 confirmed the routing is working up to this point!

![Pings across VLAN 253](images/03-fw-ping-transit.png)

## 5. Gateways for STAFF and SERVERS

With routing between the switches and the firewall complete, the next step was the gateways for the networks that live on the distribution switches: STAFF, SERVERS, and later VOICE and the other staff VLANs.

### STAFF

I created an SVI on dsw-01 at 10.10.10.2 and on dsw-02 at 10.10.10.3. I purposely didn't use .1, since that's the gateway address shared between the switches through VRRP. I then followed the same VRRP steps as VLAN 253, with dsw-01 as master.

![VRRP on VLAN 10](images/03-dsw01-vrrp10.png)

![dsw-01 as master](images/03-dsw01-vrrp10-master.png)

![dsw-02 as backup](images/03-dsw02-vrrp10-backup.png)

**Small note:** I configured a DHCP relay (`ip helper-address 10.10.253.1`) on both switches to forward DHCP requests to the firewall. Even though the gateway for some VLANs is on the switches, all DHCP is handled by the firewall. This lets us monitor address distribution across the whole network in one place, despite the different gateway locations. DHCP itself will be configured and tested later.

![DHCP relay](images/03-dsw02-dhcp-relay.png)

### SERVERS

The same steps were done for SERVERS:

- Created the SERVERS SVI
- .2 on dsw-01 and .3 on dsw-02
- VRRP with .1 as the shared address, with dsw-01 as master at priority 110
- No DHCP relay, since server addresses are static

Both the firewall and the distribution switches can now reach the STAFF and SERVERS subnets, including .2 and .3 on each!

![Pings to STAFF and SERVERS](images/03-fw-ping-staff-servers.png)

## 6. Cleaning up the management routing

### Issue: two default routes

**Issue:** Looking at the routing table on both distribution switches, I noticed two default routes: one via 10.10.99.1 and one via 10.10.253.1.

![Two default routes](images/03-dsw01-two-default-routes.png)

The route via 99.1 was from the initial setup, when the switch was still Layer 2, and the management SVI needed a route to the firewall for SSH. That was correct at the time, but now that the switch is Layer 3 with a transit subnet, it causes 2 main issues:

1. **Misrouting.** Traffic gets split between the two default routes. Traffic sent out VLAN 99 hits the firewall's MGMT interface, where it can be dropped by the MGMT rules or because the return traffic comes back a different way.
2. **STAFF can reach MGMT directly.** STAFF and MGMT both have SVIs on the distribution switches, so they're in the same routing table, and the switch routes between them without the firewall ever seeing it. A switch ACL could block this, but it's best practice to remove the issue altogether rather than band-aid it with a rule.

Simply removing the default route fixes point 1, but not point 2.

### Solution: a management VRF

**Fix:** Remove the old default route, and move VLAN 99 into its own VRF to seperate the routing tables.


