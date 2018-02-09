# Instructions for firmware version v008

## "OutX Mode"
* 0: the two associated pins are both disabled
* 1: Actuator PWM (not yet implemented)
* 2: ESC PWM
* 3: ESC DSHOT

## "OutXY Index" means
* -1: this specific output is disabled
* 0...20: this is the index in the esc.RawCommand to which this output listens.

Thus, to enable a pin both Mode and Index must be valid (this can be quite handy in testing).

Thus, more than one output could have the same index, but that's probably not useful. For ArduPilot the indices should start from 0 to number of motors-1.

## "OutX PwmPeriod" means
* Sets the time in us between two PWM pulses, only relevant for OutX Mode = 1 or 2

## "EscStatus Rate" means
* 0: disabled
* Greater than 0: sets the time in us in which the escStatus messages are emitted. Since each escStatus messages covers just one motor, they are send with gaps of ca 5 ms.

## "Motor Pole Pairs"
* 0: disabled
* Greater than 0: DSHOT telemetry provides the electrical RPM, in order to convert to mechanical RPM the number of motor poles need to be set

## DShot Support
As regards the highest DSHOT, the node doesn't offer any options. This is because the F1 processor which it (currently) uses is limited in that respect. The rules are this:
* if only one output is enabled, then DSHOT600 is used
* if two or more outputs are enabled, then DSHOT300 is used

the limitation of the F1 makes that the more outputs are enabled the less precise the DSHOT low/high times are. With e.g. 4 outputs enabled, there is already quite some variation, and one is relying on the ESC.

## Latency concerns
With DSHOT300 an additional latency of < 60 us is introduced which you should compare with the latency due to the CAN bus, of 150-250us. With DSHOT600 it's just a ca. 10% increase of latency. I think this can be considered irrelevant (if you think you need significantly lower latencies, you shouldn't use CAN). With only one output and the right pin one could go to DSHOT1200, but as said I think that's pointless, and hence I played it safe and chose DSHOT600. To improve that, someone would have to identify a small and cheap STM32 which is (known to be) much better than the F1.

## Test procedures
* First ensure that with the ESCs are driven as usual per PWM before switching to DShot