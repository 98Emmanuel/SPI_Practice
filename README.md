# 📡 STM32 SPI IMU Driver (LSM6DS3)

## 🚀 Overview

This project implements a **low-level SPI driver** for the **LSM6DS3 IMU sensor** using an STM32 microcontroller and HAL libraries.

It demonstrates:

* SPI communication (Mode 3)
* Multi-byte register reads using auto-increment
* Accelerometer and gyroscope data acquisition
* Sensor calibration (bias removal)
* Conversion of raw data into physical units (g, dps)

---

## 🧠 Features

* ✅ SPI communication using STM32 HAL
* ✅ Register read/write abstraction
* ✅ Multi-byte burst read (accelerometer & gyroscope)
* ✅ Accelerometer calibration (gravity-aware)
* ✅ Gyroscope bias calibration
* ✅ Real-time UART output for debugging
* ✅ Clean modular function design

---

## ⚙️ Hardware Setup

* **Microcontroller:** STM32 (SPI2 used)
* **Sensor:** LSM6DS3 IMU
* **Interface:** SPI (Mode 3)

### 🔌 Pin Connections

| STM32 | LSM6DS3 |
| ----- | ------- |
| SCK   | SCL     |
| MISO  | SDA     |
| MOSI  | SDI     |
| PB12  | CS      |

---

## 📡 SPI Configuration

```c
CLKPolarity = HIGH
CLKPhase    = 2EDGE
```

👉 This corresponds to **SPI Mode 3**, required by LSM6DS3.

---

## 🧩 Driver Structure

### 🔹 Register Access

```c
void SPI_Read_Reg(uint8_t reg, char *name);
void SPI_Write_Reg(uint8_t reg, uint8_t data);
```

---

### 🔹 Accelerometer Pipeline

```text
Raw Read → Bias Calibration → Conversion → UART Output
```

#### Key Functions:

```c
void Read_Accelerometer(int16_t *az, int16_t *ay, int16_t *ax);
void Accelerometer_Bias_Offset(void);
void Accelerometer_Conversion(void);
```

---

### 🔹 Gyroscope Pipeline

```text
Raw Read → Bias Calibration → Conversion → UART Output
```

#### Key Functions:

```c
void Read_Gyroscope(int16_t *gx, int16_t *gy, int16_t *gz);
void Gyroscope_Bias_Offset(void);
void Gyroscope_Conversion(void);
```

---

## 📊 Data Conversion

### Accelerometer

```c
accel_g = raw * 0.000061
```

### Gyroscope

```c
gyro_dps = raw * 0.004375
```

---

## 🧪 Calibration Strategy

### 🔹 Gyroscope

* Averaged over 500 samples at rest
* Expected output: **0 dps**

```c
bias = average(raw)
corrected = raw - bias
```

---

### 🔹 Accelerometer

* Gravity-aware calibration
* Expected output when flat:

  ```
  ax ≈ 0
  ay ≈ 0
  az ≈ 1g
  ```

```c
corrected_z = raw_z - bias_z + 16384
```

---

## 📈 Example Output

```text
az_conv : 1.00
ay_conv : 0.00
ax_conv : 0.00

gx_conv : 0.00
gy_conv : -0.01
gz_conv : 0.13
```

---

## 🔍 Key Learning Points

* Understanding SPI full-duplex communication
* Register-level sensor interfacing
* Handling multi-byte sensor data
* Difference between **bias vs physical signals (gravity)**
* Proper calibration techniques for IMU sensors

---

## 🛠️ Future Improvements

* [ ] Struct-based driver abstraction (IMU_t)
* [ ] Sensor fusion (Complementary / Kalman filter)
* [ ] Tilt angle computation (pitch & roll)
* [ ] Interrupt-based data acquisition
* [ ] FreeRTOS integration

---

## 📌 Notes

* Auto-increment is enabled using:

  ```c
  reg | 0xC0
  ```
* Sensor operates in **high-performance mode @ 960 Hz**
* Calibration must be done when the sensor is **stationary**

---

## 👨‍💻 Author

**Emmanuel Odongo**
Embedded Systems Enthusiast

---

## ⭐ Acknowledgment

This project was developed as part of hands-on learning in:

* Embedded Systems
* Sensor interfacing
* Real-time data acquisition

---

## 📎 Source Code

See main implementation here:


---
