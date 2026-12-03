# itlwm

**An Intel Wi-Fi Adapter Kernel Extension for macOS, based on the OpenBSD Project.**

## Documentation

We highly recommend exploring our documentation before using this Kernel Extension:

- [Intro](https://OpenIntelWireless.github.io/itlwm)
- [Compatibility](https://openintelwireless.github.io/itlwm/Compat)
- [FAQ](https://openintelwireless.github.io/itlwm/FAQ)

## About this fork

[laobamac/itlwm](https://github.com/laobamac/itlwm) is archived. This fork carries its
AirportItlwm work forward so that it can be built without the archived repository.
`main` is laobamac's last `main` (7204c69, which includes the WPA2/WPA3 transition
fix from laobamac/itlwm#36) plus:

- **laobamac/itlwm#44** (AX201 on QuZ: firmware API 77, Wi-Fi power save, and
  faster rejoins after boot and wake), with its code unchanged, regrouped into 12
  commits, one change each:
  - firmware API 77 on the AX201 (QuZ-a0-hr-b0)
  - Wi-Fi power management while connected
  - a shorter ALIVE wait on the first firmware load after wake
  - the driver is reported available when the firmware starts after wake, and
    macOS scans that arrive while the firmware starts or restarts are held
    instead of rejected (the fix for laobamac/itlwm#46)
  - a join scans the network's channel first instead of waiting for a full scan
  - a macOS scan that arrives during the driver's own scan covers the channels
    macOS asked for
  - scan results are posted again when the scan completes
  - link up is posted only after the 4-way handshake completes
  - a deauth is sent to the AP when leaving a network
  - a disassoc before the association completes is ignored
  - `setWCL_ARP_MODE` and `setPM_MODE` are accepted as no-ops
- **laobamac/itlwm#58**: HT works with APs whose basic MCS set lists more spatial
  streams than the card has. Before, there was no Block Ack and no aggregation,
  and throughput was very low (laobamac/itlwm#57).
- **laobamac/itlwm#61**: TX A-MSDU on Block Ack queues. Upload on an AX201 rose
  from about 340 to 550-750 Mbit/s, depending on distance to the AP.

**Tested:** Intel AX201 (CNVi, QuZ platform) only, on macOS Tahoe 26.7.3 and
Sequoia 15.8.4, on WPA2 and WPA2/WPA3 transition networks. The power management
commit applies to every iwx card (AX201 on so-a0, AX210, AX211), but has only
been tested on the AX201.

Each commit message explains what it changes and why. Anyone is welcome to port
any of it.

For recommended macOS, boot-argument and router settings, see
[WIFI-SETTINGS.md](WIFI-SETTINGS.md).

There are no release builds: build the kexts as described in Building.

## Building

You need Xcode (it includes Python 3, which the build uses to pack the Intel
firmware into the kext) and acidanthera's MacKernelSDK. MacKernelSDK is not part
of this repository: clone it into a `MacKernelSDK` folder next to
`itlwm.xcodeproj`. Without it, the build fails with
`'libkern/libkern.h' file not found`.

```sh
git clone https://github.com/deeveedee-git/itlwm.git
cd itlwm
git clone https://github.com/acidanthera/MacKernelSDK.git
```

If you downloaded this repository as a ZIP file, put the MacKernelSDK clone in
the same place: `MacKernelSDK/Headers/libkern/libkern.h` must exist next to
`itlwm.xcodeproj`.

Then build the kext for your macOS version, in Xcode (scheme
`AirportItlwm-Tahoe` or `AirportItlwm-Sequoia`) or from Terminal:

```sh
# macOS Tahoe 26
xcodebuild -project itlwm.xcodeproj -scheme AirportItlwm-Tahoe \
  -configuration Release ARCHS=x86_64 CODE_SIGNING_ALLOWED=NO build

# macOS Sequoia 15.2 and later
xcodebuild -project itlwm.xcodeproj -scheme AirportItlwm-Sequoia \
  -configuration Release ARCHS=x86_64 CODE_SIGNING_ALLOWED=NO build
```

Xcode puts the kext in its DerivedData folder:
`~/Library/Developer/Xcode/DerivedData/itlwm-<id>/Build/Products/Release/Tahoe/AirportItlwm.kext`
(or `.../Release/Sequoia/...`). In Xcode, Product > Show Build Folder in Finder
opens it.

## AirportItlwm on macOS Sequoia

The `AirportItlwm-Sequoia` target supports macOS Sequoia 15.2 and later on x86_64
through the native Wi-Fi interface. It has been tested on macOS 15.8 (24H23).
Sequoia and Tahoe use separate ABI headers and build products.

With the same MacKernelSDK checkout described below:

```sh
xcodebuild -project itlwm.xcodeproj -scheme AirportItlwm-Sequoia \
  -configuration Release ARCHS=x86_64 CODE_SIGNING_ALLOWED=NO build
```

Use this kext only on Darwin 24.2.0–24.99.99. Keep the Tahoe kext restricted to
Darwin 25.x when both systems share an OpenCore configuration. HE remains opt-in
with `itlwm_he=1`, and the Tahoe feature limitations below also apply to Sequoia.

## AirportItlwm on macOS 26

This fork supports macOS Tahoe 26.x (x86_64) through the native Wi-Fi interface,
including scanning, connecting, network switching, and private Wi-Fi addresses.

- **Wi-Fi 6 (802.11ax / HE) is disabled by default.**
  Add `itlwm_he=1` to enable it on supported adapters.
- WPA2-Personal and WPA2/WPA3 transition networks with optional PMF are supported.
  WPA3-only, mandatory PMF, AWDL / AirDrop, and MLO are not supported.
- Device support follows the upstream hardware table; Tahoe compatibility still
  requires validation on each adapter.

To build locally, install Xcode and Python 3, and check out MacKernelSDK commit
`3f750085caa17ec3a7880f11c11bf4f48cd6a164` in `MacKernelSDK/`:

```sh
xcodebuild -project itlwm.xcodeproj -scheme AirportItlwm-Tahoe \
  -configuration Release ARCHS=x86_64 CODE_SIGNING_ALLOWED=NO build
```

## Questions and Issues

Check out our [FAQ Page](https://openintelwireless.github.io/itlwm/FAQ) for more info.

This fork has no issue tracker. Each commit message documents its change and the
logs behind it.

## Credits

- [Acidanthera](https://github.com/acidanthera) for [MacKernelSDK](https://github.com/acidanthera/MacKernelSDK)
- [Apple](https://www.apple.com) for [macOS](https://www.apple.com/macos)
- [AppleIntelWiFi](https://github.com/AppleIntelWiFi) for [Black80211-Catalina](https://github.com/AppleIntelWiFi/Black80211-Catalina)
- [ErrorErrorError](https://github.com/ErrorErrorError) for UserClient bug fixes
- [Intel](https://www.intel.com) for [Wireless Adapter Firmwares](https://www.intel.com/content/www/us/en/support/articles/000005511/network-and-io/wireless.html) and [iwlwifi](https://wireless.wiki.kernel.org/en/users/drivers/iwlwifi)
- [Linux](https://www.kernel.org) for [iwlwifi](https://wireless.wiki.kernel.org/en/users/drivers/iwlwifi)
- [laobamac](https://github.com/laobamac) for AirportItlwm on macOS Sequoia and Tahoe (native Wi-Fi interface), AppleVTD support, and HE
- The contributors to [laobamac/itlwm](https://github.com/laobamac/itlwm/graphs/contributors)
- [mercurysquad](https://github.com/mercurysquad) for [Voodoo80211](https://github.com/mercurysquad/Voodoo80211)
- [OpenBSD](https://openbsd.org) for [net80211, iwn, iwm, and iwx](https://github.com/openbsd/src)
- [pigworlds](https://github.com/OpenIntelWireless/itlwm/commits?author=pigworlds) for DVM devices support, MIRA bug fixes, and Tx aggregation for MVM Gen 1 devices
- [rpeshkov](https://github.com/rpeshkov) for [black80211](https://github.com/rpeshkov/black80211)
- [usr-sse2](https://github.com/usr-sse2) for implementing the usage of Apple RSN Supplicant and bug fixes
- [zxystd](https://github.com/zxystd) for developing [itlwm](https://github.com/OpenIntelWireless/itlwm)

## Acknowledgements

- [@penghubingzhou](https://github.com/startpenghubingzhou)
- [@Bat.bat](https://github.com/williambj1)
- [@iStarForever](https://github.com/XStar-Dev)
- [@stevezhengshiqi](https://github.com/stevezhengshiqi)
- [@DogAndPot](https://github.com/DogAndPot) for providing resources and help for system configuration
- [@Daliansky](https://github.com/Daliansky) for providing Wi-Fi cards
