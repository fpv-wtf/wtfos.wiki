## Get the current TX power (RO)
### 0x10C6E3CA
⚠️ Airunits only

Get the current transmit power
```bash
busybox devmem 0x10C6E3CA 8
# -> (25mW) 0x30, 0xA0, 0xC0, 0xD0, 0XD8, 0xE0 (1200mW)
```

## Check if in AV-IN mode
### 0x10E2AF14
⚠️ Goggles Only

```bash
busybox devmem 0x10E2AF14 8
# -> (false) 0x00, 0x01 (true)
```

## Disable AV-IN resizing
### 0xFFFC10FB
⚠️ Goggles Only

When using AV-IN, if the goggles lose sync in PAL, the ADV CSI output resizes. This disables the Goggles trying to Autodetect the input size.
```
busybox devmem 0xfffc10fb 8 0x00
```