# vigo-releases

SD card images for the Vigo profiling winch.

## What's here

Each [release](https://github.com/HughF/vigo-releases/releases) contains a complete, ready-to-boot SD card image for the Vigo profiling winch. Flash it to a microSD card to replace or restore the system software.

## Requirements

- microSD card, 8 GB or larger
- [Balena Etcher](https://etcher.balena.io/) (Windows, Mac, or Linux)

## Accessing the SD card slot

See [Accessing the SD card (PDF)](https://github.com/HughF/vigo-releases/raw/main/accessing-the-sd-card.pdf) for instructions on opening the unit to reach the card slot.

## Flashing instructions

1. Download the `.img.gz` file from the latest [release](https://github.com/HughF/vigo-releases/releases/latest)
2. Open Balena Etcher
3. Select the downloaded image
4. Select your microSD card
5. Click Flash

The partition will automatically expand to fill your card on first boot.

## Connecting

Connect the system to your network via Ethernet and navigate to [http://vigo.local:10000](http://vigo.local:10000) in your browser.
