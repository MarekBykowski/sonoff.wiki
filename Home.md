Welcome to the sonoff wiki!

### Sonoff RF R2 POWER v 1.3 
_Didn't really work_

```
Command: esptool.py --port COM4 --baud 115200 --after no_reset write_flash --flash_size detect --flash_mode dio 0x00000 C:\Users\xxbykowm\Downloads\sonoff\sonoff-rf-basicr2-v1.3\GUI-Generic.v7.10.12.m1M64.fCPU160.bin --erase-all

esptool.py v3.0
Serial port COM4
Connecting....
Detecting chip type... ESP8266
Chip is ESP8285
Features: WiFi, Embedded Flash
Crystal is 26MHz
MAC: 9c:9c:1f:ab:53:1d
Uploading stub...
Running stub...
Stub running...
Configuring flash size...
Auto-detected Flash size: 1MB
Erasing flash (this may take a while)...
Chip erase completed successfully in 2.0s
Flash params set to 0x0220
Compressed 589648 bytes to 409880...
Wrote 589648 bytes (409880 compressed) at 0x00000000 in 36.5 seconds (effective 129.4 kbit/s)...
Hash of data verified.

Leaving...
Staying in bootloader.
```

![image](https://github.com/MarekBykowski/sonoff/assets/7657686/d85f5da1-fc29-409d-a544-963f047423a7)

![image](https://github.com/MarekBykowski/sonoff/assets/7657686/c93aa885-0a45-4a3e-a3bd-e08cce401f32)

### References

#### Most reliable

Flahser https://github.com/marcelstoer/nodemcu-pyflasher/releases  
HOWTO greatest ever https://gui-generic-builder.supla.io/guide/  

#### Others

Wgranie firmwarewu https://www.smartnydom.pl/wgrywanie-firmware-supla-do-sonoff/  
Firmware stad https://www.supla.org/en/download  
SONOFF  block diagram https://sonoff.tech/wp-content/uploads/2021/07/SONOFF_BAISCR2_ETL_Security_CDR.pdf  
Confoguruj urzadzenie i buduj firmware https://gui-generic-builder.supla.io/  
Opis procka dla sonoff https://svitla.com/blog/esp8266-vs-esp8285-vs-esp32  
Jaki CPU? https://svitla.com/blog/esp8266-vs-esp8285-vs-esp32  
Dwie wersje sonoff, wgrywania firmware https://www.youtube.com/watch?v=Q5r09CVmq3Y  
Od energo-dom tam skad kupilem gotowego sonoff+supla https://test.energo-dom.pl/supla-konfiguracja-polaczenia-i-urzadzen  
