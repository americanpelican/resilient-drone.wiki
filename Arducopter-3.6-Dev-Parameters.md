# CAN

### CAN_P1_DRIVER=1       
Activates CAN 1 bus.
### CAN_D1_PROTOCOL=1     
Chooses the CANbus implementation as UAVCAN.
### CAN_P2_DRIVER=1       
Deactivates CAN 2 bus.
### CAN_D2_PROTOCOL=0     
No protocol assigned to bus.

_After activating or deactivating CAN buses, it is necessary to reset FC, and activate secondary bus parameters._

### CAN_D1_UC_ESC_BM=15    
ESC bitmap mask. Eeach position in the binary number represents an ESC to be turned on or off. In the case of a quad, 0000 1111 =15.

### CAN_D1_UC_NODE=1
Each CAN node on the bus must have a unique number assigned. The default for the Arducopter flight controller is 10, but CAN but gives priority to lower values in case of frame colitions, so prefer 1. It is an arbitrary assignment and any number scheme can be used as long as each node number is unique on the bus.

### CAN_D1_UC_SRV_BM=0
Similar the ESC bitmask, the servo bitmask enables servos on the bus. disables all servo messages.

### CAN_P1_BITRATE=1000000
The "baud rate" of CANbus, which is a serial bus.

### CAN_P1_DEBUG=1 
Sets basic debug messages on the bus.

# Fence

### FENCE_ENABLE=Enabled

### FENCE_ACTION=RTL or Land

### FENCE_TYPE=Altitude and Circle

### FENCE_ALTITUDE_MAX=100 meters
Fence maximum altitude.

### FENCE_MARGIN=2 meters

### FENCE_RADIUS=50 meters
Smaller radius for testing. 300 meters for flights, which is equivalent to telemetry radio distance.

