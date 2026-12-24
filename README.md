# Intel onboard audio in a Windows VM on Unraid

`iuwviap` stands for Intel Unraid Windows 10 VM integrated audio passthrough.

These are the working VM definitions and notes from getting a motherboard's Intel onboard sound card to work inside a Windows 10 virtual machine on Unraid, next to a passed-through NVIDIA graphics card, USB controller and Wi-Fi adapter. I worked on it from November 2022 to January 2023. The commit history is the lab notebook.

## The problem

The graphics card and its HDMI audio passed through without trouble. The onboard audio did not. Windows booted with NVIDIA sound and no Intel sound.

The reason is in the device map. The audio controller shares its group with three other chipset functions, and the VM has to be handed a set of them in a shape Windows accepts.

```
IOMMU group 13:  [8086:4385] 00:1f.0 ISA bridge
                 [8086:43c8] 00:1f.3 Audio device: Tiger Lake-H HD Audio Controller
                 [8086:43a3] 00:1f.4 SMBus: Tiger Lake-H SMBus Controller
                 [8086:43a4] 00:1f.5 Serial bus controller: Tiger Lake-H SPI Controller
```

The full map is in [`src/PCI Devices and IOMMU Groups.txt`](src/PCI%20Devices%20and%20IOMMU%20Groups.txt). Devices marked with an asterisk are bound to vfio at boot.

## The fix

Pass the audio controller and the SPI controller together, as one multifunction device in the guest:

- Both sit on the same guest bus and slot.
- The audio controller takes function 0 with `multifunction='on'`. It does not keep its host function number, 3.
- The SPI controller keeps its host function number, 5.

```xml
<hostdev mode='subsystem' type='pci' managed='yes'>
  <source><address domain='0x0000' bus='0x00' slot='0x1f' function='0x3'/></source>
  <address type='pci' domain='0x0000' bus='0x07' slot='0x01' function='0x0' multifunction='on'/>
</hostdev>
<hostdev mode='subsystem' type='pci' managed='yes'>
  <source><address domain='0x0000' bus='0x00' slot='0x1f' function='0x5'/></source>
  <address type='pci' domain='0x0000' bus='0x07' slot='0x01' function='0x5'/>
</hostdev>
```

## Host to guest map

From [`src/Empirical.xml`](src/Empirical.xml), the main VM.

| Device | Host address | Guest address |
|---|---|---|
| NVIDIA GTX 1070, video | `01:00.0` | `06:00.0`, multifunction |
| NVIDIA GTX 1070, HDMI audio | `01:00.1` | `06:00.1` |
| Intel HD Audio | `00:1f.3` | `07:01.0`, multifunction |
| Intel SPI controller | `00:1f.5` | `07:01.5` |
| Intel USB 3.2 controller | `00:14.0` | `07:02.0` |
| Intel Wi-Fi | `00:14.3` | `09:00.0` |

## Host setup

The boot line in [`src/syslinux.cfg`](src/syslinux.cfg):

```
append isolcpus=2-7,10-15 pcie_acs_override=downstream,multifunction initrd=/bzroot vfio_iommu_type1.allow_unsafe_interrupts=1 modprobe.blacklist=i2c_i801,i2c_smbus
```

- **CPU:** the VM gets 12 virtual CPUs pinned to host threads 2 to 7 and 10 to 15, which is six cores with both threads. The emulator runs on the two cores left to Unraid.
- **Device binding:** done on Unraid's System Devices page. Listing device IDs in `syslinux.cfg` is the older way and is no longer needed.
- **Machine type:** `pc-q35-7.1` with OVMF.

## Other things I learned

- **The graphics card ROM file is not required.** Tests with a headerless ROM in January 2023 showed the VM runs without one, and that a ROM file can make things worse. `Experimental.xml` has none. The three Empirical files still carry the line.
- **A second VM is worth having.** `Experimental.xml` has its own virtual disk, so a change can be tried without risking the main VM.

## Files

| File | What it is |
|---|---|
| `src/Empirical.xml` | The main Windows 10 VM |
| `src/Empirical 2.xml`, `src/Empirical Heir.xml` | Later copies of it, added January 2023 |
| `src/Experimental.xml` | The test VM |
| `src/PCI Devices and IOMMU Groups.txt` | Every device on the host and its group |
| `src/syslinux.cfg` | Unraid's boot configuration |

## Before you copy this

- The addresses are specific to this board. Read your own device map first.
- `pcie_acs_override` and `allow_unsafe_interrupts` trade away isolation between devices to make the split possible. That is acceptable on a home server and not on a shared one.
- The disk paths, network address and machine ID in the XML files are from my server and need replacing.
