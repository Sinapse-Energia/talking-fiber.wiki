# Introduction

The communication API based in MQTT will be deep explained in the integrator guide but here there is an overview

| Description | Command | Response | On Demand | Periodic | Alert |
|----------------|-----|----|---- |----|----|
| CORE - ALREADY DEVELOPED IN ENGINE |||||
| Config MQTT Broker | 5 | - | X | | |
| Config Bootloader      | 207 | 607 | X | | |
| Trigger  Bootloader      | 208 | 607 | X | | |
| Erase Device Memory      | 314 | 714 | X | | |
| Change APN      | 175 |  | X | | |
| SPECIFIC - TALKING FIBER |||||
| TF Set Listen State | L3_TF_CONF_LISTEN_STATE | L3_TF_CONF_LISTEN_STATE_R | X | | |
| TF Set Send Status State | L3_TF_CONF_SEND_STATUS_STATE_OD | L3_TF_CONF_SEND_STATUS_STATE_R | X | | |
| TF Set Send Status State | L3_TF_CONF_SAMPLING_STATE_OD | L3_TF_CONF_SEND_STATUS_STATE_R | X | | |
| TF Status | - | L3_TF_STATUS_R |  | X | |
| TF Alert | - | L3_TF_ALERT_R |  | | X |