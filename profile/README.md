ZOMD, known as Zircon On Mobile Devices, is a project/initiative planning to port the Zircon kernel to devices other than the generic IoT stuff, like Google Homes and such, but instead morphing it into:

- An OS USING the Zircon kernel (ZOMD Ceramic, for phones)
- The kernel itself, so people can create their own OSes based on the ZOMD Zircon-modified kernel for phones, watches, TVs, and so on.

Why? Because Linux, NT, and XNU are too prevalent. So I, BytinIsDead, had the idea one day due to autistic wonders, and got this idea upon remembering Google Fuchsia, because I don't need a deep story for making this.

Devices are tiered FOR ZOMD Ceramic:

- **Native** (aka runs ZOMD Ceramic well with all the drivers)
- **Ports** (Runs ZOMD Ceramic kinda like LineageOS; you maintain it)
- **Barebones** (Runs ZOMD Ceramic but using generic drivers; can escalate into the Ports tier)

Planned **Native** devices:

- **Samsung Galaxy Fold (aka Z Fold 1)** – Codename: **FLEX**
- **OnePlus 6 & 6T** – Codename: **Bufé**
- **Samsung Galaxy S6, S6 Edge, S6 Edge+** – Codename: **TRIPLETROUBLE**

### Trivia about low-end devices
ZOMD Ceramic will have something similar to Android Go for devices with:
- <6 cores (**CPU-Low**)
- 2GB RAM (**Low-Memory**)
- and/or eMMC storage (**UFSNOT**)

Devices above these requirements will run near full-fledged ZOMD Ceramic if they fall under one of these categories, **UNLESS** they are **Low-Memory**. Devices above all low-end consideration specs will run full-fledged ZOMD Ceramic.
