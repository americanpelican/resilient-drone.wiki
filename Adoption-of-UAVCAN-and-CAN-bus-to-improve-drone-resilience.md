### Concerns mixing 3.3V and 5V powered CAN transceivers

> CAN receivers measure differential voltage on the bus to determine the bus level. Since 3.3V
> transceivers generate the same differential voltage (≥1.5V) as 5V transceivers, all transceivers
> on the bus (regardless of supply voltage) can decipher the message. In fact, the other
> transceivers can’t even tell there is anything different about the differential voltage levels.

* [Texas Instruments - Overview of 3.3V CAN (Jan'13)](http://www.ti.com/lit/an/slla337/slla337.pdf)