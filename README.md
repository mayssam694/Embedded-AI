# 🔌 Embedded AI on STM32 – On-device Neural Network Inference

## 📌 Overview
This project runs a **neural network directly on a microcontroller**, with no cloud and no PC: the model is converted with **ST X-CUBE-AI** and deployed on an **STM32U585** board, using motion-sensor data read through **X-CUBE-MEMS1**.

It shows the full path from a trained AI model to **real-time inference on low-power embedded hardware** (TinyML / Edge AI).

## 🛠️ Tech stack
- **Language:** C
- **MCU:** STM32U585AI (Arm Cortex-M33)
- **Tools:** STM32CubeIDE, STM32CubeMX (`CubeAI.ioc`)
- **AI:** X-CUBE-AI (neural network → optimised C code)
- **Sensors:** X-CUBE-MEMS1 (motion sensors / IMU)

## 📁 Project structure
```
CubeAI/
├── Core/             # application code (main.c…)
├── X-CUBE-AI/App/    # generated network + inference code
├── X-CUBE-MEMS1/     # sensor drivers
├── Middlewares/ST/AI # ST AI runtime
├── Drivers/          # HAL / CMSIS
└── CubeAI.ioc        # CubeMX configuration
```

## 🔄 Workflow
1. Train a model in Python (Keras / TensorFlow)
2. Import it into **X-CUBE-AI** → analyse memory footprint and generate C code
3. Read sensor data with **X-CUBE-MEMS1**
4. Run inference on the STM32 and output the predicted class

## ▶️ How to run
1. Clone the repo and open `CubeAI/` in **STM32CubeIDE**
2. Build the project
3. Flash it to an STM32U585-based board (e.g. B-U585I-IOT02A)
4. Watch predictions on the serial terminal

## 👩‍💻 Author
**Mayssam Mabrouki** – ICT Engineer, SUP'COM · [LinkedIn](https://www.linkedin.com/in/mayssam-mabrouki)
