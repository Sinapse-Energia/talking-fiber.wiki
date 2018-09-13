# Introduction

Here are explained the functional requirements related with Talking Fiber device

# Overview of the system behavior

## State diagram

![State diagram](https://github.com/Sinapse-Energia/talking-fiber/blob/master/Doc/Talking%20%20fiber%20state%20diagram.png)

## Timing diagram

![Timing diagram](https://github.com/Sinapse-Energia/talking-fiber/blob/master/Doc/Talking%20fiber%20timing%20diagram.png)


 
# Cross-sectional requirements

1. The device shall disconnect all the peripherals when are not needed
2. The MCU shall work in low power consumption when all the peripheral are disconnected
3. The device shall be able to work with only MCU in low power and RTC
4. The behaviour of the device shall be based in the Context variables
5. The Context shall be replicated in a non volatile memory. ie: flash
6. The device shall have two different firmware installed: Bootloader & Client
7. The Bootloader and the Client shall share variables related with the information required by the Bootloader. Variables set in the Client and used by the bootloader 

# Start 

8. The device shall be physically programmed with the Bootloader
9. After connect the device, the Bootloader shall download the Client firmware
10. The device shall have the NVM empty and start with values set in compilation time
11. The device shall be is state "Listen" until is set and restarted
12. The device shall be set by the user
13. After each configuration command, the device shall update the Context, the NVM and the Interruptions / RTC

# Normal behaviour

14. By default, the device shall be in "Idle" state
15. The device shall set all the peripheral disconnected in "Idle" state

## Sampling state

16. Each `t_sampling` the device shall be in "Sampling" state
17. In "Sampling" state, the device shall connect the SB peripheral (photo-diode)
18. In "Sampling" state, the device shall read the photo-diode
19. In "Sampling" state, the device shall save the value of the photodiode in Context and NVM
20. In "Sampling" state, the device shall generate an alert if measured power is out of `[threshold_min,threshold_max]`
21. In "Sampling" state, the device shall connect the transceiver, connect to MQTT Broker and publish a message if an alert is generated. The alert message should be always published so there are not maximun n_tries Avoid subscription if possible

## Send status state

22. Each `period`, starting at `ts_start == 00:00` the device shall be in "Send Status" state
23. In "Send Status" state, the device shall connect the transceiver and connect to MQTT Broker (n_sending tries) performing subscription to required topics
24. In "Send Status" state, the device shall composed the status message and publish it
25. In "Send Status" state, after publish the message, the device should be in "Listen" state during `ts_listen`

## Listen state

26. If "Listen" state is enabled, the device shall be in "Listen" state each day at `TL_start` during `TL_listen`
27. In "Listen" state, the device shall connect the transceiver and connect to MQTT Broker (n_listen tries) performing subscription to required topics
28. In "Listen" state, the device could receive commands to modify its configuration
29. In "Listen" state, after each configuration command, the device shall update the Context, the NVM and the Interruptions / RTC

# Update

30. In "Listen" state, the device can receive a message to trigger up the Bootloader
31. In "Listen" state, the device can receive a message to delete the NVM and use the default values
32. In "Listen" state, the device can receive a message to restart the device 
33. During each start, the Bootloader check the `update_fw` trigger, if is enabled, the device shall download the firmware available in the server and start with the new firmware but the current Context. 

  