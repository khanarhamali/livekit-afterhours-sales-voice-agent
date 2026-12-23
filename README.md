# LiveKit After-Hours Sales Voice Agent

An AI-powered inbound voice agent built with **LiveKit Agents** and **OpenAI** to handle customer phone calls when the sales team is offline. Designed for short, precise, and natural conversations, the agent greets callers, answers inquiries, captures customer details, and automatically manages call duration and termination.

---

## Key Features

- **24/7 After-Hours Call Handling:** Automatically answers inbound SIP phone calls when your sales team is unavailable.
- **Short & Precise Conversations:** Tuned for brisk, natural, and concise responses without long pauses.
- **Caller ID & Detail Capture:** Automatically detects the caller's phone number via SIP attributes and records customer details during the conversation.
- **Low-Latency Voice Pipeline:** Powered by OpenAI (`gpt-4o-mini-transcribe` STT, `gpt-4o-mini` LLM, and `gpt-4o-mini-tts` TTS) with preemptive generation and semantic turn detection.
- **Enhanced Audio Clarity:** Uses AI-Coustics (`QUAIL_VF_S`) noise cancellation to keep phone audio crisp.
- **Automated Call & Cost Controls:**
  - **Voice-Triggered Hangup:** Automatically disconnects the call when the user says goodbye (`end_call` tool).
  - **5-Minute Session Limit:** Issues a polite warning at 4.5 minutes and ends the call cleanly at 5 minutes.
  - **Idle Detection:** Closes the session early if the caller goes silent/away for 45 seconds.
  - **Instant Room Cleanup:** Deletes the room immediately upon disconnect to optimize LiveKit usage.
- **Cloud-Ready Deployment:** Configured for seamless deployment on **LiveKit Cloud**.

---

## Tech Stack

- **Framework:** LiveKit Agents SDK (Python)
- **Telephony:** LiveKit SIP / Phone Numbers
- **Speech-to-Text (STT):** OpenAI `gpt-4o-mini-transcribe`
- **LLM:** OpenAI `gpt-4o-mini`
- **Text-to-Speech (TTS):** OpenAI `gpt-4o-mini-tts`
- **Noise Cancellation:** AI-Coustics (`QUAIL_VF_S`)

---

## Project Structure

```text
├── agent.py          # Main LiveKit voice agent & telephony session logic
├── prompt.py         # System instructions and greeting prompt
├── requirements.txt  # Python dependencies
├── .env.local        # Environment variables (excluded from Git)
└── .gitignore        # Ignored files and secrets
```

---

## Setup & Local Development

### 1. Clone the Repository
```bash
git clone https://github.com
cd livekit-afterhours-sales-voice-agent
```

### 2. Install Dependencies
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure Environment Variables
Create a `.env.local` file in the root directory and add your credentials:
```env
LIVEKIT_URL=wss://your-project.livekit.cloud
LIVEKIT_API_KEY=your_livekit_api_key
LIVEKIT_API_SECRET=your_livekit_api_secret
OPENAI_API_KEY=your_openai_api_key
```

### 4. Run Locally
Test in terminal console mode or connect to LiveKit Cloud in dev mode:
```bash
python agent.py dev
```

---

## Deployment (LiveKit Cloud)

Deploy the agent directly to LiveKit Cloud using the LiveKit CLI:

```bash
lk agent deploy
```

Once deployed, link your **LiveKit Phone Number / SIP Dispatch Rule** to the registered `agent_name` in your LiveKit Cloud Dashboard to start receiving inbound calls.

---

## License

This project is open-source and available under the [MIT License](LICENSE).
