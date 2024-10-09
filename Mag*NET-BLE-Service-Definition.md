# Overview

Any device can offer/advertise/implement a Mag*NET service.

## References

Follow the design approach for nRF UART service (https://developer.nordicsemi.com/nRF_Connect_SDK/doc/v1.7-branch/nrf/libraries/bluetooth_services/services/nus.html) ... how that gets specified.  We need:

- a service UUID
- some characteristics

## BLE Service Definition

TODO

This service will provide the common characteristics for *all* MAG*NET BLE services.  For devices without BLE, we will provide other approaches.

### Characteristics

TODO

- MAG*NET CATEGORIES (what kinds of things does it do)

Probably we have a way to write to it
Probably we have a way to read from it
Probably we need a way to configure certain things

### Security

TODO

### Design Notes
