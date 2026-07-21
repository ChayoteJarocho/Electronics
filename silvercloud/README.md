# SilverCloud

This project shows how to add device entities to the Home Assistant map using the location of a SilverCloud GPS device.

This project involves:

- Writing yaml and python files.
- Owning a Home Assistant device.
- Owning at least one SilverCloud GPS tracker.

## The finished product

![Map](map.png)

## The code

### configuration.yaml

In configuration.yaml you need to add code to define the new device tracker entity:

- The shell_command section indicates the script that will retrieve the SilverCloud data in json format.
- The command_line section adds a sensor entity for each one of your SilverCloud GPS trackers. The data is retrieved from the returned json that comes from shell_command, and is retrieved every x seconds.
- The template section adds the final device tracker that will appear in map, using the sensor's data.

```yaml
# Shell command to run the tracker script
shell_command:
  update_silvercloud: "timeout 25 python3 /config/scripts/silvercloud_tracker.py"

command_line:
  - sensor:
      name: "NewDeviceTracker" # This is where the "N" in the map screenshot comes from.
      command: "cat /config/scripts/silvercloud_state.json"
      value_template: "{{ value_json['NewDeviceTracker'].lat }},{{ value_json['NewDeviceTracker'].lon }}"
      json_attributes_path: "$.NewDeviceTracker"
      json_attributes:
        - name
        - lat
        - lon
        - speed
        - heading
        - battery
        - address
        - timestamp
      scan_interval: 60

template:
  - device_tracker:
      - name: "NewDeviceTracker"
        latitude: "{{ state_attr('sensor.newdevicetracker', 'lat') }}"
        longitude: "{{ state_attr('sensor.newdevicetracker', 'lon') }}"
        availability: "{{ has_value('sensor.newdevicetracker') and state_attr('sensor.newdevicetracker', 'lat') is not none }}"
```

### silvercloud_tracker.py

This is the file that retrieves the SilverCloud GPS data from each of your devices. This was reverse engineered from the non-public SilverCloud API, so it might break without notice. Use it at your own risk.

Note that you need to change the username and password for this file.

Place the file under `/config/scripts/silvercloud_tracker.py`.

You can test the file by using your preferred Home Assistant SSH app and executing:

`python3 /config/scripts/silvercloud_tracker.py`

It should return json code that looks like this (one json object per device tracked):

```json
{
  "NewDeviceTracker": {
    "id": "123456",
    "name": "NewDeviceTracker",
    "lat": 11.22334455667788,
    "lon": -11.22334455667788,
    "speed": 0,
    "speed_kmh": 0,
    "heading": 138,
    "elevation": -36,
    "battery": 70,
    "address": "First Street #2, Third City, Timbuktu",
    "timestamp": "7/21/2026 9:34:58 AM",
    "group": "Tracking"
  }
}
```

The script:

```python
import urllib.request
import urllib.parse
import json
import os
import time
import http.cookiejar

BASE_URL = "https://portal.gps-tracking.com"
USERNAME = "YOUR_USERNAME"  # Change this
PASSWORD = "YOUR_PASSWORD"  # Change this
STATE_FILE = "/config/scripts/silvercloud_state.json"

def create_opener():
    cj = http.cookiejar.CookieJar()
    return urllib.request.build_opener(urllib.request.HTTPCookieProcessor(cj))

def login(opener):
    data = urllib.parse.urlencode({
        "action": "login",
        "username": USERNAME,
        "password": PASSWORD
    }).encode("utf-8")
    resp = opener.open(f"{BASE_URL}/default.aspx", data, timeout=10)
    return resp.status == 200

def poll_data(opener):
    url = f"{BASE_URL}/livedatajson.aspx?_={int(time.time() * 1000)}"
    resp = opener.open(url, timeout=10)
    text = resp.read().decode("utf-8").strip()
    if text:
        return json.loads(text)
    return []

def load_state():
    if os.path.exists(STATE_FILE):
        with open(STATE_FILE, "r") as f:
            return json.load(f)
    return {}

def save_state(state):
    with open(STATE_FILE, "w") as f:
        json.dump(state, f)

def main():
    state = load_state()
    # Remove any previously saved invalid entries
    state = {k: v for k, v in state.items() if k.strip() and not (v.get("lat") in (0, 0.0, None) and v.get("lon") in (0, 0.0, None))}
    opener = create_opener()

    if not login(opener):
        print("Login failed")
        return

    devices = poll_data(opener)
    for dev in devices:
        # Key by device name rather than SilverCloud's internal id, since
        # SilverCloud reassigns a new id whenever a tracker is re-paired
        name = str(dev.get("name", "")).strip()
        lat = dev.get("lat", 0)
        lon = dev.get("lon", 0)
        # Skip invalid entries: no name, or null island (0,0) coordinates
        if not name or (lat in (0, 0.0, None) and lon in (0, 0.0, None)):
            continue
        state[name] = {
            "id": str(dev.get("id", "")).strip(),
            "name": name,
            "lat": lat,
            "lon": lon,
            "speed": dev.get("spd", 0),
            "speed_kmh": dev.get("kmh", 0),
            "heading": dev.get("hdg", 0),
            "elevation": dev.get("elev", 0),
            "battery": dev.get("batt", 0),
            "address": dev.get("addy", ""),
            "timestamp": dev.get("tstamp", ""),
            "group": dev.get("grp", "")
        }

    save_state(state)
    print(json.dumps(state))

if __name__ == "__main__":
    main()
```

## Put everything together

Once all files were created, username and password replaced in the python script, and the python script was tested manually via SSH, restart Home Assistant, then go to Map, and confirm your SilverCloud device(s) show up there.
