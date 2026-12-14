# ObsidianOS — StarFive VisionFive 2 (8GB) Microkernel

Bare-metal **seL4 Microkit** image (`loader.img`) for the **StarFive VisionFive 2 (8GB RAM, JH7110 SoC)**, serving as the Zone 2 Render Plane bridge between the Airlock client and the FPGA Cold Vault.

## Verified Hardware & Build Spec
* **Board:** StarFive VisionFive 2 (JH7110, 8 GiB LPDDR4, PCB rev `0xb2`)
* **Onboard Flash:** 16 MiB SPI NOR (`gd25lq128`, 4 KiB erase size)
* **Kernel Stack:** seL4 Microkit SDK v2.4.0 (`star64` board target)
* **Image Format:** U-Boot Legacy `uImage` (`loader.img`, 475,062 bytes)
  * **Load Address:** `0x5fffffc0`
  * **Entry Point:** `0x60000000`

---

## 1. Build from Source

Builds are compiled inside the official seL4 Docker container (`trustworthysystems/sel4:latest`) on Ubuntu/WSL2:

```bash
# From your host workspace containing the Microkit SDK and hello_obsidian
docker run -it --rm -v $(pwd):/host trustworthysystems/sel4:latest bash

# Inside the container
cd /host/hello_obsidian
make clean && make BOARD=star64
```

* **Output:** `build/loader.img` (~464 KiB)

---

## 2. Serial Console Setup (UART)

Connect a 3.3V USB-to-TTL serial adapter to the VisionFive 2's 40-pin GPIO header (**do not** connect the 5V/3.3V power pin):

| USB-TTL Adapter | VisionFive 2 GPIO Header |
| :--- | :--- |
| **GND** | Pin 6 (GND) |
| **RX** | Pin 8 (UART0 TX) |
| **TX** | Pin 10 (UART0 RX) |

Open **PuTTY** (or any serial terminal) with:
* **Connection Type:** Serial
* **Baud Rate:** `115200` (8N1, no flow control)

---

## 3. Test Boot via microSD (U-Boot)

1. Copy `loader.img` to the root of a **FAT32-formatted** microSD card.
2. Insert the card into the VisionFive 2, power on the board, and press **Enter** or **Spacebar** at `Hit any key to stop autoboot:` to reach the `StarFive #` prompt.
3. Load the image into RAM and boot using U-Boot's built-in device tree (`$fdtcontroladdr`):

```bash
fatls mmc 1:1
fatload mmc 1:1 0x70000000 loader.img
bootm 0x70000000 - $fdtcontroladdr
```

### Expected Output
```text
Booting all finished, dropped to user space
INFO  [sel4_capdl_initializer::initialize] Starting CapDL init
INFO  [sel4_capdl_initializer::initialize] Starting threads
MON|INFO: Microkit Monitor started!

===============================================
  ObsidianOS (seL4 Microkit) ONLINE
  Zone 2 Protection Domain Initialized
===============================================
```

---

## 4. Flash to Onboard 16 MiB SPI NOR Flash

> **WARNING:** Never write to offset `0x000000`–`0x3FFFFF`. That region holds SPL, OpenSBI, and U-Boot. Always flash ObsidianOS starting at the safe **`0x800000`** (8 MiB) offset.

1. Boot to the `StarFive #` U-Boot prompt with the microSD card inserted.
2. Probe the SPI flash, load `loader.img` into RAM, erase a 1 MiB window at `0x800000`, and write 512 KiB (`0x80000`):

```bash
sf probe
fatload mmc 1:1 0x70000000 loader.img
sf erase 0x800000 0x100000
sf write 0x70000000 0x800000 0x80000
```

3. Configure U-Boot to auto-boot ObsidianOS from SPI flash on power-up and save the environment:

```bash
setenv bootcmd 'sf probe; sf read 0x70000000 0x800000 0x80000; bootm 0x70000000 - $fdtcontroladdr'
saveenv
```

4. Power off the board, **remove the microSD card**, and power back on. The VisionFive 2 will automatically boot ObsidianOS directly from onboard SPI flash.
