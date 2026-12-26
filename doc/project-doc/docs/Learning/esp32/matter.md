---
sidebar_position: 1
---

# Esp32 + matter

Hardware: esp32-c3 supermini

## Simple led example with platformio
https://randomnerdtutorials.com/esp32-matter-on-off-light/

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
