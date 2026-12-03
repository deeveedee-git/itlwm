# Wi-Fi settings and tips

These are the settings and lessons from testing this fork on an Intel AX201 (CNVi, QuZ) with macOS Tahoe and Sequoia. Other cards and networks may behave differently.

## macOS settings

- **System Settings > Wi-Fi > Ask to join hotspots: Never.**
  With "Ask to join", macOS runs a search for Instant Hotspot devices before auto-joining. After Wi-Fi turns on or the Mac wakes, that search held up the join by about 5 s, and once by about 10 s. With "Never", joins after wake took about 0.5 s in the driver.
- **Make sure the network service on the Wi-Fi interface is Wi-Fi, not Ethernet.**
  If you used itlwm.kext with HeliPort before, macOS may still have an Ethernet service on the Wi-Fi interface. In that state, AirportItlwm connections failed on one test install, most likely because of this. In System Settings > Network, remove the old Ethernet service for that interface and add a Wi-Fi service. You can check `/Library/Preferences/SystemConfiguration/preferences.plist`: the service for the Wi-Fi interface should have Interface Hardware = AirPort.
- **Private Wi-Fi Address.** All testing used "Fixed". Each join with a private address includes a firmware restart to apply the address, and the driver handles that. "Off" and "Rotating" were not tested.
- **Low Power Mode** on battery didn't reduce throughput in testing, so you can leave it as you like.

## Boot arguments

- **`itlwm_he=1`** enables Wi-Fi 6 (802.11ax / HE). It's off by default. With a Wi-Fi 6 router, download improved by about 50 Mbit/s in testing, and upload was unchanged.
- **`-noamsdu`** turns off TX A-MSDU (several packets per frame). Leave A-MSDU on unless you suspect it: in testing it raised upload from about 340 to 550-750 Mbit/s.

## Router and network

- **Security:** use WPA2-Personal or WPA2/WPA3 transition mode. WPA3-only and mandatory PMF are not supported: the driver has no SAE (the WPA3-Personal handshake). This follows from the code and wasn't tested. On a transition-mode network, macOS shows the connection as WPA2 Personal, which is expected.
- **One network name for 2.4 and 5 GHz:** at boot, macOS sometimes joins the 2.4 GHz band first. That's macOS's own choice: its first scan after boot covers only a few 2.4 GHz channels. If your router can give each band its own network name, you control which band the Mac uses. You may also want to turn off Auto-Join for the 2.4 GHz network.
- **Signal strength matters.** In one test, moving the laptop from another room into the router's room raised upload from 559 to 746 Mbit/s and download from 656 to 760, on the same channel and link rate.

## Measuring throughput

- **Shut down, wait about 15 s, then power on** before comparing results. Don't restart. The AX201 is a CNVi part, and a restart may not fully reset the radio, so the previous session can affect the result.
- **Turn off VPNs** while measuring. An active VPN may change test results.
- **Compare like with like:** same channel, same channel width, same room, and AC or battery noted. Routers can change channels by themselves (for example after an automatic reboot), so check the channel before comparing runs.
