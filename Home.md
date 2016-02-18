## Mission

The mqttdevice project wants to offer simple to use and frustration fee MQTT based service for any IoT device to allow the developers to focus directly on their customers value and delightment.

## Description

The mqttdevice is a configurable communication layer over the MQTT protocol. It offers a simple API for definition of the device attributes, publishing of their status and receiving commands on the device itself as well as subscribing for the remote status monitoring and sending the commands of other devices.

The mqttdevice for Python is using the paho.mqtt.client internally and this clients needs to be installed prior the usage of the mqttdevice.

## Key principles

* **the mqttdevice** encapsulates the MQTT client so that all the edge real life cases some startup without the internet connection, disconnections, duplicated messages, etc are handled internally for you.
* **the mqttdevice** allows a dynamic definition of the device attributes, which can be simply distributed across all the components in your solution to make sure that they are all aware of the capabilities of their peers.
* **the mqttdevice** converts the date to and from the json format used in the MQTT protocol so that you can use a simple and clear interface and callbacks to avoid any conversion mistakes.
* **the mqttdevice** supports **Amazon Web Services (AWS) IoT Cloud** communication protocol.

## Installation

TODO

## Usage/Samples

TODO

