# Overview

Any device can offer/advertise/implement a Mag*NET service.  The purpose of specifying BLE services in a standard way is to give the Mag*NET client a way to dynamically create UIs and connect to a variety of services, regardless of the platform, or even the existence of a formal application.  The device should be able to provide enough details to generate a reasonably good UI experience, and an easier way to consume services of unknown devices.

## References

Follow the design approach for nRF UART service (https://developer.nordicsemi.com/nRF_Connect_SDK/doc/v1.7-branch/nrf/libraries/bluetooth_services/services/nus.html) ... how that gets specified.  We need:

- a service UUID
- some characteristics

## BLE Service Definition

Technically the adverts
## Specification

### Advertisement

- 48bits : advertisement address

### Manufactuerer data

- 22 bytes Manufacturer data.  Unspecified by this specification.  It is up to the device maker to choose what goes into this section.

### Services

- MagNET Accelerometer Service
- MagNET Barometer Service
- MagNET Thermometer SErvice
- MagNET Camera Service
- MagNET Config Service
- MagNET GenUI Service
- MagNET Datasheet Service
- MagNET Specs Service
- MagNET DFU Service

## TODO

This service will provide the common characteristics for *all* MAG*NET BLE services.  For devices without BLE, we will provide other approaches.

### Characteristics

TODO

- MAG*NET CLASSES (what kinds of things does it do)

Probably we have a way to write to it
Probably we have a way to read from it
Probably we need a way to configure certain things

### Security

TODO

### Design Notes
