# Personal Assistant Robot — Engineering Build Log

## Dec 28, 2026 — Project Kickoff, Hardware Audit & Phase 1 BOM (Day 0)
- **Project Scope Clarified:** Building a modular indoor **Personal Home Assistant Robot** (inspired by Amazon Astro)—capable of smooth, spill-free transport, obstacle avoidance, and future expansion to an interactive display, SLAM navigation, and custom Python voice/chatbot integration.
- **Architecture & Phase 1 Decisions:**
  - **2WD + 1 Front Caster** chosen over 4WD to eliminate tire-scrubbing vibrations during turns and keep wheel-encoder odometry accurate.
  - **12V JGB37-520 Geared Motors with Hall Encoders** selected for sufficient torque and closed-loop PID speed control.
  - **ESP32** selected as the Phase 1 main controller (over Arduino UNO / NodeMCU ESP8266) due to pin count and interrupt requirements for dual quadrature encoders + sensors + future expansion.
- **Existing Hardware Inventory Audit (Verified at Desk):**
  - 1x Arduino UNO (for bench testing)
  - 1x NodeMCU ESP8266 / ESP-12E (for Wi-Fi/desk prototyping)
  - 1x IBT-2 BTS7960 Motor Driver *(confirmed PCB marking `HW-039` = IBT-2)*
  - 1x HC-SR04 Ultrasonic Sensor
  - 1x Breadboard + Jumper Wires
- **Phase 1 Remaining BOM & Cost Research (Pakistan Market):**
  - Researched local pricing (Digilog / Electrobes / Colgroad / Hallroad) for: 2x JGB37-520 encoder motors, wheels/couplings/brackets/caster, 2nd IBT-2 driver, ESP32 DevKit, LM2596 5V buck converter, 12.6V 3S Li-ion pack + BMS + charger, switch, 10A fuse, and base materials (~Rs 16,000–19,500 remaining).
- **Next Steps:** Draft rough chassis concept/CAD layout and begin C++ fundamentals for non-blocking robot control.
