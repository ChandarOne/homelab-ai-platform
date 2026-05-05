# Homelab AI Platform

**Project Goal:** Establishing a private, local LLM environment for secure executive decision support and platform engineering experimentation.

## 🏗️ Architecture & Stack
This lab is designed to test the feasibility of running state-of-the-art models (like Google's Gemma) in a local, air-gapped-capable environment.

*   **Host OS:** Windows 11 with WSL2 (Ubuntu 22.04 LTS)
*   **Container Orchestration:** Docker Compose
*   **AI Engine:** Ollama
*   **Interface:** Open WebUI
*   **Primary Model:** Gemma 4 36B-A4B
*   **Architecture Advantage: Efficiency/Intelligence Ratio — it provides GPT-4 class reasoning with the low latency of a 4B parameter model.

## 💻 Hardware Specifications
Optimized for high-performance local inference:
*   **System:** Desktop with 64GB DDR4 RAM (Corsair Vengeance LPX)
*   **Optimization:** XMP Profile enabled for high-speed memory throughput

```mermaid
graph TD
    User[Browser / Open WebUI] -->|API Request| Docker[Docker Container]
    Docker -->|Orchestration| Ollama[Ollama Engine]
    Ollama -->|Load Weights| RAM[64GB DDR4 RAM]
    RAM -->|MoE Inference| Model[Gemma 4 26B-A4B]
    Model -->|Active Experts| Token[Response]
```
