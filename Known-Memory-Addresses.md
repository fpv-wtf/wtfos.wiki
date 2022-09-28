## Get the current TX power (RO)
### 0x10C6E3CA
⚠️ Airunits only

Get the current transmit power
```bash
busybox devmem 0x10C6E3CA 8
# -> (25mW) 0x30, 0xA0, 0xC0, 0xD0, 0XD8, 0xE0 (1200mW)
```