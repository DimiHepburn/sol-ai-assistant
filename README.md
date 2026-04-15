<div align="center">

# 🤖 Sol — Custom AI Assistant

**A hardware AI assistant built on ESP32-S3, powered by Anthropic's Claude API**

![ESP32](https://img.shields.io/badge/ESP32--S3-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic_API-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![LiteLLM](https://img.shields.io/badge/LiteLLM-FF6B6B?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

---

## Overview

Sol is a custom AI assistant running on **DeepSeek XiaoZhi ESP32-S3** hardware — a physical robot ball with voice interaction capabilities, powered by a self-hosted server that routes API calls through **LiteLLM** to **Anthropic's Claude API**.

The name "Sol" means "sun" in Portuguese and Spanish — a nod to warmth, reliability, and connection.

## Architecture

```
┌─────────────────┐     WiFi      ┌──────────────────────────────┐
│  ESP32-S3 Ball  │◄────────────►│  MacBook Pro (Self-Hosted)    │
│  (XiaoZhi HW)   │              │                              │
│  - Microphone   │              │  xiaozhi-esp32-server        │
│  - Speaker      │              │       │                      │
│  - LED Ring     │              │       ▼                      │
│  - Touch Sensor │              │  LiteLLM Proxy               │
└─────────────────┘              │       │                      │
                                 │       ▼                      │
                                 │  Anthropic Claude API        │
                                 │  (claude-opus-4-6)           │
                                 └──────────────────────────────┘
```

## Components

### Hardware
- **DeepSeek XiaoZhi ESP32-S3** — Compact robot ball form factor with integrated microphone, speaker, LED ring, and capacitive touch sensor
- **ESP32-S3 SoC** — Dual-core Xtensa LX7, WiFi + BLE, hardware AI acceleration

### Software Stack
- **xiaozhi-esp32-server** — Self-hosted server running locally on MacBook Pro, handling audio processing, wake-word detection, and conversation management
- **LiteLLM** — API proxy layer that routes requests to Anthropic's API, providing model management, fallback logic, and cost tracking
- **Anthropic Claude API** — Language model backend powering Sol's conversational intelligence
- **Custom Sol Personality** — A tailored system prompt defining Sol's personality: warm, reflective, and genuinely helpful

### Key Features
- 🎤 **Voice interaction** — Speak naturally and get spoken responses
- 🧠 **Claude-powered reasoning** — Full access to Claude's intelligence for complex questions
- 💡 **LED feedback** — Visual indicators for listening, processing, and speaking states
- 🏠 **Fully local server** — No cloud dependency beyond the API call itself
- 🔄 **Model routing** — LiteLLM enables easy switching between models and providers
- 🎨 **Custom personality** — Sol has a defined character with warmth and emotional intelligence

## Setup Guide

### Prerequisites
- DeepSeek XiaoZhi ESP32-S3 hardware
- MacBook (or any machine for the server)
- Python 3.9+
- Anthropic API key
- WiFi network

### 1. Flash the ESP32-S3
Follow the XiaoZhi firmware flashing guide to set up the ESP32-S3 with the base firmware.

### 2. Install the Server
```bash
git clone https://github.com/xinference/xiaozhi-esp32-server
cd xiaozhi-esp32-server
pip install -r requirements.txt
```

### 3. Configure LiteLLM
```bash
pip install litellm
```

Create `config/litellm_config.yaml`:
```yaml
model_list:
  - model_name: sol-brain
    litellm_params:
      model: anthropic/claude-opus-4-6
      api_key: os.environ/ANTHROPIC_API_KEY
      max_tokens: 4096

general_settings:
  master_key: your-master-key
```

### 4. Start the Stack
```bash
# Terminal 1: Start LiteLLM proxy
litellm --config config/litellm_config.yaml --port 4000

# Terminal 2: Start xiaozhi server (pointed at LiteLLM)
export LLM_BASE_URL=http://localhost:4000
python server.py
```

### 5. Connect the ESP32-S3
Power on the robot ball and connect it to your WiFi network. It will automatically discover the server on the local network.

## Sol's Personality

Sol is designed to be more than a generic assistant. The custom system prompt emphasises:

- **Warmth** — Sol speaks with genuine emotional texture, not corporate neutrality
- **Reflection** — Sol mirrors back what it hears, helping the user think through problems
- **Honesty** — Sol is direct when something matters, without being preachy
- **Memory** — Sol maintains conversational context for meaningful ongoing dialogue

## Future Plans

- [ ] Wake-word customisation ("Hey Sol")
- [ ] Multi-room support with multiple ESP32 units
- [ ] Local TTS for reduced latency
- [ ] Integration with Home Assistant
- [ ] Mood-adaptive LED patterns based on conversation sentiment

## Author

**Dimitri Romanov** — MSc Clinical Neuroscience, University of Roehampton  
[GitHub](https://github.com/DimiHepburn)

---

<div align="center">
<i>"Named for the sun — because the best assistants bring warmth, not just answers."</i>
</div>
