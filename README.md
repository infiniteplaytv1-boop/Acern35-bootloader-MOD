# Acern35-bootloader-MOD
N35Boot

An experimental multi-OS boot manager for the Acer n35 handheld.

N35Boot is an open-source hardware and software development project aiming to bring flexible operating-system booting to the Acer n35 GPS handheld.

The goal is to explore a boot menu that allows users to select between internal flash, an SD card, and the currently installed Windows CE system.

«Status: Experimental — not yet a working bootloader.»

Project goals

The planned boot menu has three options:

1. Boot from Flash — start the operating system stored in internal flash.
2. Boot from SD — load a compatible operating system from an SD/MMC card.
3. Boot Windows CE — start the currently installed operating system.

Additional goals:

- Investigate SD/MMC boot support.
- Explore SDHC cards up to 32 GB and FAT32 support.
- Develop a lightweight bootloader.
- Create a Windows CE installer to prepare SD cards.
- Preserve the original Windows CE installation.
- Explore Linux and other compatible operating systems.
- Provide recovery and diagnostic tools.

Target hardware

Component| Information
Device| Acer n35
Processor| Samsung S3C2410
CPU architecture| ARM920T / ARMv4T
Original OS| Windows CE 4.21
Display| 240 × 320
Memory| Approximately 64 MB physical RAM
Storage| Internal flash and SD/MMC

Planned SD card layout

SD-MMC Card/
├── N35BOOT/
│   ├── BOOT.BIN
│   └── CONFIG.TXT
├── OS/
│   ├── WINDOWSCE/
│   ├── LINUX/
│   └── OTHER/
└── BACKUP/

This is a proposed layout, not a finalized bootloader format.

Development roadmap

- [x] Identify the target device and processor.
- [x] Locate existing Acer n30/n35 Linux development sources.
- [x] Build an experimental Linux kernel for the device.
- [x] Confirm Windows CE SD card read/write access.
- [ ] Develop the Windows CE SD card installer.
- [ ] Investigate the original bootloader and NAND layout.
- [ ] Develop the N35Boot bootloader.
- [ ] Implement SD/MMC block access.
- [ ] Implement FAT16 and FAT32 filesystem support.
- [ ] Investigate SDHC block addressing.
- [ ] Implement the three-option boot menu.
- [ ] Test recovery and safe boot procedures.

Important safety notice

N35Boot is experimental.

- No working replacement bootloader is currently provided.
- Do not flash experimental images to internal NAND.
- Do not overwrite EBOOT or the original firmware without a verified backup and recovery procedure.
- SDHC and 32 GB card compatibility are development goals, not confirmed features.
- Keep the original Windows CE installation intact during early testing.

Contributing

Contributions are welcome!

Useful contributions include:

- Acer n35 hardware documentation.
- S3C2410 bootloader research.
- ARMv4T development.
- SD/MMC and SDHC driver development.
- Windows CE 4.21 development.
- Linux kernel support and testing.

Please open an issue before submitting major changes.

License

A license has not yet been selected. Until one is added, all rights remain with their respective authors. Do not assume this project is licensed for redistribution or modification.

Project

N35Boot — Exploring new possibilities for the Acer n35.
