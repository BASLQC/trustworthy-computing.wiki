BASLQC **Trustworthy Computing** is an initiative to procure, produce, and sell completely free/libre open-source hardware, at a decent price. We recycle existing devices before they drop into the trash heap, and reprogram top-down from BIOS to OS to run FLOSS software.

Currently, our primary products are Libreboot/Coreboot laptops, but through research we create many more FLOSS hardware products.

## Categories

Our devices are divided into three classes, depending on the degree of presence of proprietary software. If you don't want any proprietary blobs, choose Class A. If you are OK with a few here and there, choose Class B. If you just want to 

### Class A: FLOSS

This class of devices is completely free/libre open source: from the low-level BIOS to the operating system. *No proprietary blobs are used in any shape or form.* Many of these devices are FSF-approved.

* **Libreboot Laptops** - Free/Libre Open Source laptops, approved by the FSF. All of them are wrapped in beautiful Carbon Vinyl.
  * ThinkPad X200 AFFS - Not only do we sell X200 systems, but they will use beautiful AFFS screens. However, this may be difficult for us to do due to the expense of AFFS screens.
    * ThinkPad X200T LED AFFS - Since X200T systems come with an AFFS screen by default, they are a cheaper bet. However, the wires have to be soldered straight on the BIOS chip to flash it (using CAT5e cables), since it is too small for a flashchip. This makes it a perfect match for us.
  * **Flexview ThinkPad T60** - Our flagship device. It is always equipped with a spacious 4:3 1400x1050 IPS Flexviw display, and 64-bit Core 2 Duo CPUs. This makes it the Ultimate Libreboot Laptop: A desirable collectible for ThinkPad fans as well.
  * **ThinkPad X60**/X60s/X60T - The run of the mill, inexpensive gateway device to the Libreboot family. 
* **Libre Raspberry Pi** - Since Broadcom has made the GPU open source, we can now replace the GPU proprietary blob with a free version.

### Class B: OSS (Some proprietary blobs)

This class of devices is primarily based on free and open source software, but may utilize some proprietary drivers out of necessity.

* **Coreboot Laptops** - An open-source BIOS for many different types of laptops. It uses some proprietary drivers for a greater range of support than Libreboot.
  * ThinkPad T430/T420
  * Chromebooks - These laptops come with Coreboot, and can be set up with SeaBIOS to run Linux or Windows.
  * ATI ThinkPad T60 - ThinkPad T60 systems with ATI GPU will need the proprietary graphics drivers extracted out of the BIOS.
  * XGA and Widescreen ThinkPad T60 - For some reason, Libreboot cannot support certain types of ThinkPad T60 screens.

### Class C: Partial OSS

This class of devices brings open source software to a primarily proprietary system. The Bootloader and many drivers (especially the GPU) could still remain proprietary. Most Android devices, embedded devices, and dev boards fall under this class.

* MultiROM
* Motorola Photon 4G LTE/Droid 4 - I have this Android device, and I'd like to run native Linux on it.
* **Motorola Droid** - Attempting to create a dirt-cheap TI OMAP compatible OpenPandora/N900 alternative. Try to port Maemo, Hildon, or LXQt. Or port the OpenPandora PND system to it.

## vs Gluglug

Our major competitor in this field are the people who built it all: Gluglug. However, we aren't competing directly, since made this effort to solve certain issues:

* In the UK, ThinkPad parts are more difficult and expensive to procure. As a result, Gluglug prices for their ThinkPads are significantly marked up, much more than anyone would want to pay for an old computer. Not to mention the cost of international shipping. **In the US, we can obtain parts for dirt cheap, so we pass the savings on to the customer.** Many thanks to Lion Surplus for providing the parts!
* Gluglug T60s ship with the aging 32-bit Core Duo CPU. We replace all our models with **64-bit Core 2 Duo CPUs, significantly increasing their usefulness and longevity.**
* **All of our ThinkPads are wrapped in beautiful 3M Carbon Vinyl**, which turns old scratched surfaces into brand-new beauties.
* We will comply with all GPL requirements, contribute upstream to Libreboot, and stay true to the ideals of FLOSS as much as possible.

## Future Projects

We could also have future exciting new projects and sales:

* **Dell Latitude D420/D620/D820** - Since we find these more often than Libreboot-compatible ThinkPads, it would be advantageous if we could run Coreboot/Libreboot on them. In fact, they have the same kind of motherboard and CPU as the ThinkPad X60, so we should be able to port it like the Macbook 2,1.
* **Libre Raspberry Pi** - The Raspberry Pi uses proprietary blobs to make the GPU work. However, Broadcom has finally open sourced this driver, and people have successfully run Quake on it: we just need to build it. After we get it working, we should try and port gNewSense to ARMHF as a Raspbian clone.
* **Motorola Droid** - This dirt cheap classic Android device has an unlocked bootloader, a full keyboard, and can possibly run Debian Linux.