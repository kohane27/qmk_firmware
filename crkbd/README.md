# README

## Left side

```sh
# BUG: make sure the USB cable is on the LEFT side
# BUG: make sure the TRRS cable is disconnected!
cd qmk_firmware
# 1. left side (make sure `#define MASTER_LEFT`):
vim qmk_firmware/keyboards/crkbd/keymaps/default/config.h
# 2. compile
make crkbd:default:uf2 CONVERT_TO=rp2040_ce
```

## Into bootloader mode

Press two left-most thumb keys (activate LOWER layer then left-most thumb key; sequence matters)

## Flashing

1. Open `thunar` and click `PRI-RP1` to mount it
2. Drag `.build/crkbd_rev1_default_rp2040_ce.uf2` to it and wait for it to disconnect

## Right side

```sh
# BUG: make sure the USB cable is on the RIGHT side
cd qmk_firmware
# 1. right side (make sure `#define MASTER_RIGHT`):
v qmk_firmware/keyboards/crkbd/keymaps/default/config.h
# compile
make crkbd:default:uf2 CONVERT_TO=rp2040_ce
```

## Into bootloader mode

Press two right-most thumb keys (activate RAISE layer then right-most thumb key; sequence matters)

## Flashing

1. Open `thunar` and click `PRI-RP1` to mount it
2. Drag `.build/crkbd_rev1_default_rp2040_ce.uf2` to it and wait for it to disconnect

Done!
