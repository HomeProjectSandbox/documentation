---
sidebar_position: 1
---

# Esp32 + matter

Hardware: esp32-c3 supermini

## Simple led example with platformio


Create project
```
[env:esp32-c3-devkitm-1]
platform = espressif32
board = esp32-c3-devkitm-1
framework = arduino
```

```
#include <Arduino.h>

#define LED_TEST 8

void setup() {
    pinMode(LED_TEST, OUTPUT);
}

void loop() {
    digitalWrite(LED_TEST, HIGH);
    delay(200);
    digitalWrite(LED_TEST, LOW);
    delay(200);
}
```


## Matter test
https://randomnerdtutorials.com/esp32-matter-on-off-light/

platformio.ini
```
[env:esp32-c3-devkitm-1]
platform = espressif32
board = esp32-c3-devkitm-1
framework = arduino
board_build.partitions = matter.csv
build_flags = -DARDUINO_USB_CDC_ON_BOOT=1
monitor_speed = 115200
```

```
#include <Arduino.h>
#include <Matter.h>
#include <Preferences.h>
#include <esp_event.h>
#include <esp_wifi.h>

// Wi-Fi credentials for this sketch. Fill these in when the board cannot commission over BLE (Arduino prebuild on ESP32 / ESP32-S2): the sketch
// joins the AP itself. When Matter commissions over BLE (CHIPoBLE), the hub sends SSID and password — leave the placeholders; they are unused.
//#define WIFI_SSID     "your-ssid"
//#define WIFI_PASSWORD "your-password"

// List of Matter Endpoints for this Node
// On/Off Light Endpoint
MatterOnOffLight OnOffLight;

// it will keep last OnOff state stored, using Preferences
Preferences matterPref;
const char *onOffPrefKey = "OnOff";

// set your board LED pin here
#ifdef LED_BUILTIN
  const uint8_t ledPin = 8;
#else
  const uint8_t ledPin = 8;  // Set your pin here if your board has not defined LED_BUILTIN
  #warning "Do not forget to set the LED pin"
#endif

// set your board USER BUTTON pin here
const uint8_t buttonPin = BOOT_PIN;  // Set your pin here. Using BOOT Button.
MatterButton button;

static void printMatterEndpoints() {
  using namespace esp_matter::endpoint;
  for (auto *endpoint = get_first(esp_matter::node::get()); endpoint; endpoint = get_next(endpoint)) {
    const uint16_t id = get_id(endpoint);
    const char *name = "other";
    if (id == 0) {
      name = "Root Node";
    } else if (id == OnOffLight.getEndPointId()) {
      name = "On/Off Light";
    }
    Serial.printf("[matter] endpoint=%u %s\r\n", id, name);
  }
}

// USB serial can reconnect after the first boot messages have already been sent.
static void reportPairingStatus() {
  static bool wasCommissioned = false;
  static uint32_t lastPrint = 0;
  static const uint32_t started = millis();
  const bool commissioned = Matter.isDeviceCommissioned();
  const uint32_t now = millis();
  if (wasCommissioned && !commissioned) {
    // Restart after the last fabric is removed so BLE commissioning starts again.
    matterRestartIfNoFabric();
  }
  if (!commissioned && now - started >= 5 * 60 * 1000) {
    // Reopen the commissioning window after the original five-minute timeout.
    matterRestartIfNoFabric();
  }

  if (lastPrint != 0 && commissioned == wasCommissioned && now - lastPrint < 30000) {
    return;
  }
  lastPrint = now;
  wasCommissioned = commissioned;
  printMatterEndpoints();
  if (commissioned) {
    const bool connected = Matter.isDeviceConnected();
    Serial.printf("[matter] commissioned=Y connected=%s controller=%s\r\n",
                  connected ? "Y" : "N", Matter.isOnline() ? "Y" : "N");
    if (!connected) {
      wifi_config_t config{};
      const esp_err_t result = esp_wifi_get_config(WIFI_IF_STA, &config);
      if (result == ESP_OK) {
        Serial.printf("[wifi] configured SSID=\"%.32s\"\r\n", reinterpret_cast<const char *>(config.sta.ssid));
      } else {
        Serial.printf("[wifi] cannot read station config: %s\r\n", esp_err_to_name(result));
      }
    }
  } else {
    Serial.println("[matter] commissioned=N");
    Serial.printf("Manual pairing code: %s\r\n", Matter.getManualPairingCode().c_str());
    Serial.printf("QR code URL: %s\r\n", Matter.getOnboardingQRCodeUrl().c_str());
  }
}

// Observe the driver's events directly so Matter stays in charge of reconnects.
static void logWiFiEvent(void *, esp_event_base_t base, int32_t eventId, void *data) {
  if (base == WIFI_EVENT && eventId == WIFI_EVENT_STA_DISCONNECTED) {
    const auto &event = *static_cast<const wifi_event_sta_disconnected_t *>(data);
    Serial.printf("[wifi] disconnected reason=%u rssi=%d dBm\n", event.reason, event.rssi);
  } else if (base == WIFI_EVENT && eventId == WIFI_EVENT_STA_CONNECTED) {
    const auto &event = *static_cast<const wifi_event_sta_connected_t *>(data);
    Serial.printf("[wifi] associated channel=%u\n", event.channel);
  } else if (base == IP_EVENT && eventId == IP_EVENT_STA_GOT_IP) {
    Serial.println("[wifi] IPv4 acquired");
  } else if (base == IP_EVENT && eventId == IP_EVENT_GOT_IP6) {
    Serial.println("[wifi] IPv6 acquired");
  }
}

// Apple Home commands and local button presses both update the Matter On/Off attribute.
bool setLightOnOff(bool state) {
  digitalWrite(ledPin, state ? HIGH : LOW);
  Serial.printf("[light] Matter state changed to %s\r\n", state ? "ON" : "OFF");
  // store last OnOff state for when the Light is restarted / power goes off
  matterPref.putBool(onOffPrefKey, state);
  // This callback must return the success state to Matter core
  return true;
}

void setup() {
  // Initialize the USER BUTTON (Boot button) GPIO that will act as a toggle switch
  button.begin(buttonPin);
  // Initialize the LED (light) GPIO and Matter End Point
  pinMode(ledPin, OUTPUT);

  Serial.begin(115200);
  Serial.println("Starting Matter On/Off Light");

// CONFIG_ENABLE_CHIPOBLE=n: sketch starts Wi-Fi here; with CHIPoBLE the hub delivers credentials.
#if !CONFIG_ENABLE_CHIPOBLE
  #warning "Do not forget to set the WIFI_SSID and WIFI_PASSWORD"
  matterConnectWiFi(WIFI_SSID, WIFI_PASSWORD);
#else
  Serial.println("CONFIG_ENABLE_CHIPOBLE is true");
#endif

  // Initialize Matter EndPoint
  matterPref.begin("MatterPrefs", false);
  bool lastOnOffState = matterPref.getBool(onOffPrefKey, true);
  if (!OnOffLight.begin(lastOnOffState)) {
    Serial.println("[light] Failed to create the Matter light endpoint");
    return;
  }
  digitalWrite(ledPin, lastOnOffState ? HIGH : LOW);
  Serial.printf("[light] Initial state: %s\r\n", lastOnOffState ? "ON" : "OFF");
  OnOffLight.onChange(setLightOnOff);

  // Matter beginning - Last step, after all EndPoints are initialized
  Matter.begin();
  if (Matter.isStackStarted()) {
    // Matter creates the default ESP-IDF event loop during startup.
    esp_err_t wifiResult = esp_event_handler_register(WIFI_EVENT, ESP_EVENT_ANY_ID, logWiFiEvent, nullptr);
    esp_err_t ipResult = esp_event_handler_register(IP_EVENT, ESP_EVENT_ANY_ID, logWiFiEvent, nullptr);
    if (wifiResult != ESP_OK || ipResult != ESP_OK) {
      Serial.printf("[wifi] event registration failed: wifi=%s ip=%s\n", esp_err_to_name(wifiResult), esp_err_to_name(ipResult));
    }
  }
}

void loop() {
  if (!Matter.isStackStarted()) {
    delay(1000);
    return;
  }
  reportPairingStatus();

  matterButtonEvent_t ev;
  while ((ev = button.poll()) != MATTER_BUTTON_NONE) {
    if (ev == MATTER_BUTTON_CLICK) {
      Serial.println("User button released. Toggling Light!");
      OnOffLight.toggle();
    } else if (ev == MATTER_BUTTON_LONG_HOLD) {
      Serial.println("Decommissioning the Light Matter Accessory. It shall be commissioned again.");
      OnOffLight.setOnOff(false);
      Matter.decommission();
    }
  }
}

```
