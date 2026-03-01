# MT7902-Kali-Linux-Troubleshooting
Problems with MT7902
# 🛠️ MT7902 WiFi Troubleshooting on Kali Linux 6.18.9

> **TL;DR:** MediaTek MT7902 WiFi card does NOT work on Kali Linux 6.18.9 (kernel 6.13+) due to removal of legacy WEXT API. Solution: Use USB WiFi dongle or replace with Intel AX200/AX210.

---

## 📋 Table of Contents

- [Hardware & Software](#hardware--software)
- [The Problem](#the-problem)
- [Root Cause Analysis](#root-cause-analysis)
- [Troubleshooting Journey](#troubleshooting-journey)
- [Solutions](#solutions)
- [Useful Commands](#useful-commands)
- [Resources](#resources)
- [Lessons Learned](#lessons-learned)

---

## 💻 Hardware & Software

**Laptop:** ASUS (model with MediaTek MT7902 WiFi card)

**WiFi Card:** MediaTek MT7902 (PCI ID: 14c3:0616)
- Also sold as: Filogic 330

**Operating System:** Kali Linux 2024.x
- **Kernel Version:** 6.18.9-kali-amd64
- Fresh installation from live USB

---

## ⚠️ The Problem

After installing Kali Linux, **WiFi was completely non-functional**:

- No wireless interfaces visible (`iwconfig` showed no wlan0)
- `ip link` only showed loopback (lo) and ethernet
- Network Manager showed no WiFi option

### Initial Detection

```bash
lspci -nn | grep -i network
```

**Output:**
```
05:00.0 Network controller [0280]: MEDIATEK Corp. Device [14c3:0616]
```

### Firmware Error

```bash
dmesg | grep -i firmware
```

**Output:**
```
[   12.345678] mt7921e 0000:05:00.0: Direct firmware load for mediatek/mt7902_wa.bin failed with error -2
[   12.345789] mt7921e 0000:05:00.0: Direct firmware load for mediatek/mt7902_wm.bin failed with error -2
[   12.345890] mt7921e 0000:05:00.0: Direct firmware load for mediatek/mt7902_rom_patch.bin failed with error -2
```

**Diagnosis:** Missing MT7902 firmware files.

---

## 🔍 Root Cause Analysis

### 1. **No Official MT7902 Linux Support**

- MediaTek has **NOT released official drivers** for MT7902
- MT7902 is **NOT upstreamed** to the Linux kernel
- The `firmware-misc-nonfree` package contains outdated firmware (doesn't include MT7902)

### 2. **Community Driver Incompatibility**

Community drivers exist but require the **legacy WEXT (Wireless Extensions) API**:

- Repository: [hmtheboy154/gen4-mt7902](https://github.com/hmtheboy154/gen4-mt7902)
- Installation guide: [E-nkv/WIFI-Drivers-MediaTek-MT7902-Installation](https://github.com/E-nkv/WIFI-Drivers-MediaTek-MT7902-Installation)

**Problem:** Linux kernel **6.13+ removed WEXT API**

### 3. **Kali Kernel Too New**

```bash
uname -r
# Output: 6.18.9-kali-amd64
```

**Kernel 6.18.9 is above the 6.13 cutoff** → Community drivers **WILL NOT COMPILE**

### Compatibility Matrix (from community research):

| Kernel Version | WEXT Support | MT7902 Community Driver |
|:---------------|:-------------|:------------------------|
| < 6.13         | ✅ Yes       | ✅ Works                |
| 6.13+          | ❌ Removed   | ❌ Fails to compile     |

**Verdict:** MT7902 is **incompatible with modern Kali Linux kernels**.

---

## 🔧 Troubleshooting Journey

### Attempt 1: Install Firmware Package

```bash
sudo apt update
sudo apt install firmware-misc-nonfree
```

**Result:** ❌ Failed
- Package installed but didn't contain MT7902 firmware
- Firmware was added to kernel.org only 8 days ago (too new)

---

### Attempt 2: USB Tethering for Internet Access

Attempted to use phone USB tethering to download firmware:

```bash
# Interface detected
ip link
# Interface: enx228e65211ea0

# Tried to get IP via DHCP
sudo dhcpcd -4 enx228e65211ea0

# Result: Got 169.254.x.x (APIPA address)
ip addr show enx228e65211ea0
# inet 169.254.75.249/16
```

**Result:** ❌ Failed
- 169.254.x.x is a link-local fallback address
- Phone's DHCP server didn't provide IPv4
- Only got IPv6 address (inet6)
- `ping 8.8.8.8` returned "Invalid argument"
- `ping google.com` returned "Temporary failure in name resolution"

---

### Attempt 3: Download Firmware from linux-firmware

Attempted to download MT7902 firmware from official sources:

**Sources tried:**
- https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/
- https://github.com/kernel-firmware/linux-firmware

**Issues encountered:**
- Direct file links returned 404 errors
- git.kernel.org snapshot downloads not supported
- Firmware was added very recently (within last 2 weeks)

---

### Attempt 4: Research Community Solutions

Found critical repository documenting MT7902 issues:
- [E-nkv/WIFI-Drivers-MediaTek-MT7902-Installation](https://github.com/E-nkv/WIFI-Drivers-MediaTek-MT7902-Installation)

**Key findings:**

> Kernel 6.13+ removed the legacy "Wireless Extensions" (WEXT) that this driver needs to compile.

**Compatible Distributions:**
- ✅ Arch Linux (kernel < 6.13)
- ✅ Pop!_OS 22.04 (kernel < 6.13)
- ✅ Zorin OS 17.x (kernel < 6.13)

**Incompatible Distributions:**
- ❌ Kali Linux (kernel 6.18.9)
- ❌ Fedora 43+ (kernel 6.13+)
- ❌ Ubuntu latest (kernel 6.13+)
- ❌ Zorin OS 18 (kernel 6.13+)

**Conclusion:** Community driver won't work on Kali 6.18.9.

---

## ✅ Solutions

### 🥇 Option 1: USB WiFi Dongle (RECOMMENDED - Temporary)

**Best for:** Immediate fix, low cost

**Cost:** $10-$30

**Recommended dongles (Linux-compatible):**
- TP-Link TL-WN725N (~$10) - Basic, plug-and-play
- Panda PAU09 (~$15) - Good range
- Alfa AWUS036NHA (~$25) - Excellent Linux support, monitor mode

**Installation:**
1. Plug in dongle
2. Check detection:
   ```bash
   ip link
   # Look for wlan0 or wlx... interface
   ```
3. Connect to WiFi (should work immediately)

**Pros:**
- ✅ Works immediately
- ✅ Low cost
- ✅ No technical knowledge required

**Cons:**
- ❌ Uses USB port
- ❌ Less portable
- ❌ Temporary solution

---

### 🥇 Option 2: Replace WiFi Card with Intel (RECOMMENDED - Permanent)

**Best for:** Permanent fix, best Linux support

**Cost:** $18-$30

**Recommended cards:**
- **Intel AX200** (~$18-$20)
  - WiFi 6 (802.11ax)
  - Bluetooth 5.2
  - M.2 2230 form factor
  - Excellent native Linux support
  
- **Intel AX210** (~$25-$30)
  - WiFi 6E (802.11ax)
  - Bluetooth 5.3
  - M.2 2230 form factor
  - Works on ANY Linux kernel out-of-the-box

**Replacement process:**
1. Power off laptop, remove battery (if removable)
2. Open bottom panel (usually 8-12 screws)
3. Locate WiFi card (M.2 slot, usually has 2 antenna cables)
4. Disconnect antenna cables
5. Remove screw holding card
6. Slide out MT7902, slide in Intel card
7. Reconnect antenna cables (usually labeled 1 and 2)
8. Reassemble laptop

**Video guides:** Search YouTube for "replace laptop WiFi card M.2"

**Pros:**
- ✅ Permanent solution
- ✅ Native Linux support (no drivers needed)
- ✅ Works on ALL Linux distros and kernels
- ✅ Better performance
- ✅ Bluetooth works

**Cons:**
- ❌ Requires opening laptop
- ❌ Slightly higher cost

---

### ⚠️ Option 3: Downgrade Kali Kernel

**Best for:** Advanced users who must keep Kali

**Requirements:**
- Find Kali kernel package version < 6.13
- Install older kernel
- Configure GRUB to boot old kernel by default

**Process:**
```bash
# Search for older kernel packages
apt search linux-image | grep kali

# Install specific older kernel (example)
sudo apt install linux-image-6.11.0-kali3-amd64 linux-headers-6.11.0-kali3-amd64

# Update GRUB
sudo update-grub

# Reboot and select older kernel from GRUB menu
sudo reboot
```

**Then follow community driver installation:**
```bash
# Install dependencies
sudo apt update
sudo apt install -y build-essential linux-headers-$(uname -r) git

# Clone community driver
git clone https://github.com/hmtheboy154/gen4-mt7902.git
cd gen4-mt7902

# Copy firmware
sudo mkdir -p /lib/firmware/mediatek/mt7902
sudo cp firmware/* /lib/firmware/mediatek/mt7902/

# Build and install
make -f Makefile.x86 KVER=$(uname -r)
sudo mkdir -p /usr/lib/modules/$(uname -r)/kernel/drivers/net/wireless/mediatek/
sudo cp mt7902.ko /usr/lib/modules/$(uname -r)/kernel/drivers/net/wireless/mediatek/

# Load driver
sudo depmod -a
sudo modprobe mt7902
echo "mt7902" | sudo tee /etc/modules-load.d/mt7902.conf

# Check for WiFi interface
ip link
```

**Important notes:**
- ⚠️ **Secure Boot MUST be disabled** in BIOS
- ⚠️ Driver must be **reinstalled after every kernel update**
- ⚠️ **Bluetooth will NOT work** (no Linux support for MT7902 Bluetooth)
- ⚠️ You'll miss out on security updates in newer kernels

**Pros:**
- ✅ Keep using Kali Linux
- ✅ WiFi works (eventually)

**Cons:**
- ❌ Complex process
- ❌ Must disable Secure Boot
- ❌ No Bluetooth support
- ❌ Must reinstall driver after updates
- ❌ Stuck on older kernel (security risk)
- ❌ No guarantee older kernel packages are available

---

### ⚠️ Option 4: Switch Linux Distribution

**Best for:** Users flexible on distro choice

**Compatible distros (kernel < 6.13):**
- Arch Linux (rolling release, but currently < 6.13)
- Pop!_OS 22.04 LTS
- Zorin OS 17.x

**Process:**
1. Download compatible distro ISO
2. Create bootable USB
3. Install distro
4. Follow community driver installation (see Option 3)

**Pros:**
- ✅ Community driver works
- ✅ WiFi functional

**Cons:**
- ❌ Have to leave Kali Linux
- ❌ Still need community driver (not native support)
- ❌ Same Bluetooth limitation
- ❌ Must reinstall driver after kernel updates

---

## 📝 Useful Commands

### Check Hardware

```bash
# Show WiFi hardware info
lspci -nn | grep -i network

# Show detailed PCI info
lspci -vvv -s 05:00.0

# Check kernel version
uname -r

# Check for firmware errors
dmesg | grep -i firmware
dmesg | grep -i mt79
dmesg | grep -i mediatek
```

### Network Interface Management

```bash
# List all network interfaces
ip link

# Show IP addresses
ip addr

# Check wireless interfaces specifically
iwconfig

# Show routing table
ip route

# Check DNS settings
cat /etc/resolv.conf
```

### USB Tethering Troubleshooting

```bash
# Bring interface down
sudo ip link set <interface> down

# Bring interface up
sudo ip link set <interface> up

# Request IPv4 DHCP address
sudo dhcpcd -4 <interface>

# Rename interface (must be down first)
sudo ip link set <old-name> name <new-name>

# Test connectivity
ping -c 3 8.8.8.8
ping -c 3 google.com
```

### Module Management

```bash
# List loaded kernel modules
lsmod | grep mt

# Load a module
sudo modprobe mt7921e

# Unload a module
sudo modprobe -r mt7921e

# Show module info
modinfo mt7921e

# Check module dependencies
sudo depmod -a
```

### Firmware Management

```bash
# List firmware files
ls /lib/firmware/mediatek/

# Check if firmware exists
ls -la /lib/firmware/mediatek/mt7902*

# Install firmware package
sudo apt install firmware-misc-nonfree

# Update firmware index
sudo update-initramfs -u
```

### System Management

```bash
# Shutdown immediately
sudo shutdown now
sudo poweroff

# Reboot
sudo reboot

# Force poweroff (if D-Bus errors)
sudo poweroff -f

# Alternative shutdown
sudo init 0
```

---

## 📚 Resources

### Official Documentation

- **Linux Kernel Firmware Git:** https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/
- **GitHub Firmware Mirror:** https://github.com/kernel-firmware/linux-firmware
- **MediaTek Official:** https://www.mediatek.com/ (no Linux drivers available)

### Community Drivers

- **MT7902 Community Driver (hmtheboy154):** https://github.com/hmtheboy154/gen4-mt7902
- **MT7902 Installation Guide (E-nkv):** https://github.com/E-nkv/WIFI-Drivers-MediaTek-MT7902-Installation
- **MT7902 Alternative Driver Project:** https://github.com/OnlineLearningTutorials/mt7902_temp

### Hardware Alternatives

- **Intel AX200 Datasheet:** https://www.intel.com/content/www/us/en/products/sku/189347/intel-wifi-6-ax200-gig/specifications.html
- **Intel AX210 Datasheet:** https://www.intel.com/content/www/us/en/products/sku/204836/intel-wifi-6e-ax210-gig/specifications.html

### Where to Buy

- **Amazon:** Search "Intel AX200" or "Intel AX210"
- **Newegg:** Search "WiFi 6 M.2 Intel"
- **AliExpress:** Cheaper but slower shipping

### Linux WiFi Resources

- **Arch Linux WiFi Guide:** https://wiki.archlinux.org/title/Network_configuration/Wireless
- **Debian WiFi Guide:** https://wiki.debian.org/WiFi
- **Linux Wireless Wiki:** https://wireless.wiki.kernel.org/

---

## 💡 Lessons Learned

### 1. **Always Check Hardware Compatibility BEFORE Installing Linux**

MediaTek WiFi cards (especially newer models like MT7902, MT7921) have poor Linux support compared to Intel cards.

**Pre-installation checklist:**
- Search: `[your laptop model] Linux compatibility`
- Search: `[WiFi card model] Linux support`
- Check: https://linux-hardware.org/

### 2. **Intel WiFi Cards Have Superior Linux Support**

Intel actively supports Linux:
- Native kernel drivers
- No firmware hunting
- Works out-of-the-box
- Regular updates

**Always prefer Intel WiFi when buying laptops or replacement cards.**

### 3. **Kernel Version Matters**

Newer isn't always better:
- Kernel 6.13+ removed legacy WEXT API
- Some hardware requires older kernels
- Balance security updates vs. hardware support

### 4. **Community Drivers Are Temporary Solutions**

Community drivers work but have limitations:
- Must reinstall after kernel updates
- May break with kernel changes
- Not digitally signed (Secure Boot issues)
- Limited Bluetooth support

**Hardware replacement is the better long-term solution.**

### 5. **USB Tethering Can Be Unreliable**

Phone USB tethering may not provide IPv4:
- Some carriers/phones only provide IPv6
- DHCP may fail (169.254.x.x addresses)
- Better to have backup WiFi dongle or ethernet

### 6. **Documentation Is Valuable**

Creating this documentation:
- Helps others with same problem
- Provides personal reference
- Demonstrates problem-solving skills
- Contributes to open-source community

---

## 🙏 Credits

- **hmtheboy154** - For creating the MT7902 community driver: https://github.com/hmtheboy154/gen4-mt7902
- **E-nkv** - For comprehensive MT7902 compatibility documentation: https://github.com/E-nkv/WIFI-Drivers-MediaTek-MT7902-Installation
- **Linux Kernel Team** - For maintaining linux-firmware repository
- **Kali Linux Team** - For the excellent penetration testing distribution

---

## 📄 License

This documentation is released under [CC0 1.0 Universal (Public Domain)](https://creativecommons.org/publicdomain/zero/1.0/).

Feel free to use, modify, and share this documentation without attribution.

---

## 🤝 Contributing

Found a solution that worked for you? Have corrections or additions?

Feel free to:
- Open an issue
- Submit a pull request
- Share your experience

---

## ⭐ Final Thoughts

The MT7902 WiFi card is a **major pain point for Linux users**. Until MediaTek provides official Linux support or the community develops a kernel 6.13+ compatible driver, the best solutions are:

1. **Short-term:** USB WiFi dongle ($10-20)
2. **Long-term:** Replace with Intel AX200/AX210 ($20-30)

**Don't waste time fighting with incompatible hardware.** Invest $20-30 in an Intel card and enjoy native Linux WiFi support forever.

---

**If this helped you, please star this repo and share it with others struggling with MT7902 on Linux!** ⭐

---

**Last Updated:** March 2026  
**Kali Version Tested:** 6.18.9-kali-amd64  
**Status:** MT7902 still incompatible with modern kernels
