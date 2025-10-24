# ESP32 DevKit V1 Terminal Cheat Sheet

A complete reference for programming your ESP32 DevKit V1 entirely via terminal using Arduino CLI and esptool.py.

---

## 1️⃣ Setup

### Install Arduino CLI
```bash
brew install arduino-cli  # macOS
```

### Initialize Arduino CLI
```bash
arduino-cli config init
```

### Update index and install ESP32 core
```bash
arduino-cli core update-index --additional-urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli core install esp32:esp32 --additional-urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

### Optional: Remove extra cores
```bash
arduino-cli core uninstall arduino:esp32
```

---

## 2️⃣ Create a new sketch
```bash
arduino-cli sketch new ~/Desktop/esp32_blink
```

### Edit `esp32_blink.ino`
```cpp
void setup() {
  pinMode(2, OUTPUT);
}

void loop() {
  digitalWrite(2, HIGH);
  delay(500);
  digitalWrite(2, LOW);
  delay(500);
}
```

---

## 3️⃣ Compile
```bash
arduino-cli compile --fqbn esp32:esp32:esp32 ~/Desktop/esp32_blink
```

---

## 4️⃣ Upload to ESP32
```bash
arduino-cli upload -p /dev/cu.usbserial-0001 --fqbn esp32:esp32:esp32 ~/Desktop/esp32_blink
```
> ⚠️ Press and hold BOOT button if upload fails.

---

## 5️⃣ Serial Monitor
```bash
arduino-cli monitor -p /dev/cu.usbserial-0001 -c baudrate=115200
```

---

## 6️⃣ List boards and ports
```bash
arduino-cli board list
arduino-cli board list --verbose
```

---

## 7️⃣ Set default FQBN
```bash
arduino-cli config set board_manager.default_fqbn esp32:esp32:esp32
```

---

## 8️⃣ Get board details using esptool.py

### Flash info
```bash
python3 -m esptool --port /dev/cu.usbserial-0001 flash-id
```

### Chip ID
```bash
python3 -m esptool --port /dev/cu.usbserial-0001 chip_id
```

### MAC address
```bash
python3 -m esptool --port /dev/cu.usbserial-0001 read_mac
```

---

## 9️⃣ Optional: Manual installation of ESP32 core
```bash
mkdir -p ~/Library/Arduino15/packages/esp32/hardware/esp32/
curl -L -o esp32.zip https://github.com/espressif/arduino-esp32/archive/refs/tags/2.0.17.zip
unzip esp32.zip -d ~/Library/Arduino15/packages/esp32/hardware/esp32/
mv ~/Library/Arduino15/packages/esp32/hardware/esp32/arduino-esp32-2.0.17 ~/Library/Arduino15/packages/esp32/hardware/esp32/2.0.17

cd ~/Library/Arduino15/packages/esp32/hardware/esp32/2.0.17/tools
python3 get.py
```

---

Fully manage your ESP32 DevKit from the terminal: compile, upload, monitor, and inspect hardware info.
