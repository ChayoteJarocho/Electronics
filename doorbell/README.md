# Doorbell

The purpose of this project is to make a siren RF receiver that notifies Home Assistant when someone presses any of my two old wireless RF doorbells that transmit in 433MHz. The old RF receiver stopped working, but the transmitters still work, so I didn't want to just throw them away.

The project involves:

- Assembling a circuit.
- Writing some ESPHOME Yaml code.
- Detecting the ESPHOME device in Home Assistant.

## The finished product

Breadboard:

![Breadboard](breadboard.png)

## The doorbell buttons

## The circuit

Modules:
- RXB12 superheterodyne 433MHz RF receiver. Note: The Fritzing sketch shows an XD-RF-5V because I couldn't find an RXB12, but the pins are essentially the same.
- ESP32 DevKit V1 30-bit pinboard, which comes with the ESP32-WROOM-32 module and CP2102 USB chip.
- 1 HW-131 power supply module. The left rail needs to have 3.3V enabled, and the right rail needs to have 5V enabled.
- 1 9V power adapter.
- 1 common cathode RGB led.
- 1 100ohm resistor.
- 2 220ohm resistors.
- 1 MuRata PKM22EPP-40 4KHz passive piezo.

![Sketch](sketch.png)

## The code

Here's the template used for the ESPHOME project: [doorbell.yaml](doorbell.yaml)

It depends on having a filled out [`secrets.yaml`](secrets.yaml) file alongside it with wifi info and necessary passwords.

The code has sections for the esphome configuration, led coloring, rf receiver configuration, and the testing web server.

## Compiling and uploading

To install the esphome compiler and uploader, create a Python virtual environment in the root folder of this repo and then load it:

```
$ cd $REPOS/Electronics/doorbell
$ python -m venv venv
$ source venv/bin/activate
```

Install esphome via pip:

```
$ pip install esphome
```

Connect via USB your esp32 device, then run the command:

```
$ esphome run doorbell.yaml
```

The program will ask you to confirm how to upload the code. Select the USB option, it should've detected your connected ESP32 device automatically.

Subsequent compilations can be sent without having the USB cable connected. Instead, if the computer is connected to the same wifi network as the esphome device, and you know its IP address, you can upload the compiled code uisng the `--device` argument with the IP address:

```
$ esphome run doorbell.yaml --device XXX.XXX.XXX.XXX
```

To view the logs, you can also connect wirelessly:

```
$ esphome logs doorbell.yaml --device XXX.XXX.XXX.XXX
```

## Home Assistant

Unplug the USB from your ESP32 device. Connect the power adapter to the power grid, wait a few seconds for the ESP32 to connect to your wifi.

Go to Settings -> Devices and Services -> Your ESPHOME device will be automatically detected by Home Assistant. Add it.