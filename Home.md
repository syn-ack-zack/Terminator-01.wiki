### Identification

This flag is located on the Skynet OS banner when using the USB serial interface subsystem. ```HTH{T1337-2024}```

![Snag_9f9cf83](https://github.com/user-attachments/assets/3fd50559-64ce-4fed-b7c9-367a2228c0e8)


### Emergency Broadcast System

Activating this menu will show that a broadcast message is repeatedly being sent. Monitoring the WiFi airwaves using something like airodump-ng will show that WiFi probe requests are visible with an SSID containing the flag. ```HTH{GH0ST_PR0T0C0L}```

<img src="https://github.com/user-attachments/assets/afa9f24f-a9ae-449d-be23-b7c12f496054" width="1000">



### Memory Lane

Accessing memory function will list a large sequence of events. Near the end of message logs, an encrypted string of hex is seen. 

Accessing the UART terminal located at these pins will showcase 

```Memory Log [2047]: CORE MEMORY - CORPORATE CONFIDENTIAL - [ENC] 00 01 06 2F 0C 75 07 05 13 0E 00 0D 0A 61 0D 1F 01 62 7B 1B 31 [ENC]```

![Snag_a15e9d9](https://github.com/user-attachments/assets/31486214-9fff-4d24-85ff-7e70a436f6af)

The logs before this entry also hint at an encryption key being stored in the neural interface, and a RX/TX channel being opened for this interface. Looking at the reverse side of the badge will show RX and TX markers for the pins located in the terminators exposed brain. Using a UART adapter will allow inspection of the serial channel where a decryption key is displayed as ```DECRYPTION KEY: HUNTERKILLER```

![2024-11-18_13-24-29](https://github.com/user-attachments/assets/b1a90260-71ea-4e43-9b9a-fca50b53170f)

With this key and the encrypted hex string, an XOR decryption can be attempted to obtain a new set of hex values which converted to ASCII will give ```HTH{I'LL_BE_B4CKD00R}```


### Watch Your Tone

Selecting the Diagnostic Tonal Utility menu option will cause the badge speaker to emit sounds which resemble touch tones. The following pairs of numbers are also listed as each tone plays. The sound and numbers map to the Dual-Tone-Multi-Frequency (DTMF) signaling system used in telecommunications. 

![2024-11-18_12-10-57](https://github.com/user-attachments/assets/f155b026-ef89-4f07-83e4-830d5061bb8f)

One technique is to use an online DTMF decoder by playing the emitted sound from the badge. The more reliable way is too look up the DTMF table which will map the pair of tone frequencies to the corresponding number or letter. Mapping each tone emitted from the badge to the corresponding character produces the hex string ```4854487B44544D462D4654577D``` which when converted to ASCII will give the flag: ```HTH{DTMF-FTW}```