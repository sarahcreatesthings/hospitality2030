# Rosewood Orchestrator

Live staff operations dashboard for hospitality teams. Surfaces guest state, sentiment, VIP profiles, operational bottlenecks, and staff coordination in a single real-time view — with voice-driven communication built directly into the interface.

---

## ElevenLabs Integration

ElevenLabs powers two distinct voice capabilities in this system: text-to-speech delivery and speech-to-text command input.

### Text-to-Speech (TTS) — Outbound Staff Notifications

When a manager clicks **Send Voice** on any cascade feed event, or confirms a voice command from the mic button, the message text is sent to the ElevenLabs TTS API via a server-side proxy at `/api/speak`.

The system uses the **Daniel** voice (`onwK4e9ZLuTAKqWW03F9`) with model `eleven_flash_v2_5`, chosen for its ~75ms latency which keeps the notification pipeline fast enough for real-time operations. The audio is streamed back as an MP3, collected into a server-side buffer, and stored in an in-memory store (`app/lib/audioStore.ts`) keyed by a UUID.

Two things happen with that audio simultaneously:
1. It is returned directly to the dashboard browser and played immediately, so the manager hears a preview of the message being sent.
2. The UUID is passed to the Twilio call pipeline so the employee's phone plays the exact same ElevenLabs voice note when they answer.

The in-memory store uses a 10-minute TTL — long enough for Twilio to fetch the audio during the call, short enough to avoid accumulating stale buffers.

**Relevant files:**
- `app/api/speak/route.ts` — ElevenLabs TTS proxy, buffers audio, returns `X-Audio-Id` header
- `app/api/audio/[id]/route.ts` — Serves the buffered audio to Twilio during active calls
- `app/lib/audioStore.ts` — In-memory Map with TTL-based expiry

### Speech-to-Text (STT) — Voice Command Input

The floating microphone button in the bottom-right corner of the dashboard lets a manager record a spoken instruction. When recording stops, the audio blob is sent to `/api/transcribe`, which forwards it to the ElevenLabs **Scribe** STT API (`scribe_v1`).

The transcription is returned to the dashboard and shown in the command modal. The system performs keyword matching against known staff names and departments (e.g., "kitchen" → Chef Martinez, "valet" → James W.) to auto-select a recipient. The manager can override the recipient and edit the message before confirming.

On confirmation, the transcribed and edited text flows into the same TTS + Twilio pipeline as any cascade feed notification — the spoken input becomes a voice note delivered to the selected employee's phone.

**Relevant files:**
- `app/api/transcribe/route.ts` — ElevenLabs STT proxy using Scribe model
- `app/components/VoiceCommandBar.tsx` — Record → transcribe → command modal → send flow

---

## Twilio Integration

Twilio handles the outbound phone call that delivers the ElevenLabs voice note to the employee's physical handset. The call is initiated via the Twilio Programmable Voice API at `/api/call`.

### Call Flow

1. The dashboard sends `staffName`, `audioId`, and the original `text` to `/api/call`.
2. The route resolves the staff member's phone number from a map of environment variables (`STAFF_PHONE_*`).
3. A TwiML document is constructed and passed inline to `client.calls.create()`.
4. Twilio calls the employee. When they answer, Twilio executes the TwiML.

### Localhost vs. Production TwiML

Twilio cannot reach `localhost` to fetch audio files, so the TwiML differs by environment:

**Localhost (development):**
```xml
<Response>
  <Pause length="1"/>
  <Say voice="Polly.Matthew-Neural">{message text}</Say>
</Response>
```
Twilio's own neural TTS reads the message aloud. Same content, different voice.

**Production (Vercel):**
```xml
<Response>
  <Pause length="1"/>
  <Play>{base_url}/api/audio/{audioId}</Play>
</Response>
```
Twilio fetches the ElevenLabs MP3 from the public `/api/audio/[id]` endpoint and streams it to the employee — the exact same voice note the manager previewed.

### Staff Phone Configuration

Each staff member maps to an environment variable. All numbers must be in E.164 format (`+1xxxxxxxxxx`). On Twilio Trial accounts, destination numbers must be verified in the Twilio console.

```
TWILIO_ACCOUNT_SID=...
TWILIO_AUTH_TOKEN=...
TWILIO_PHONE_NUMBER=+1xxxxxxxxxx     # The Twilio number calls are placed FROM

STAFF_PHONE_CHEF_MARTINEZ=+1xxxxxxxxxx
STAFF_PHONE_MARIA_L=+1xxxxxxxxxx
STAFF_PHONE_JAMES_W=+1xxxxxxxxxx
STAFF_PHONE_CARLOS_R=+1xxxxxxxxxx
STAFF_PHONE_PRIYA_S=+1xxxxxxxxxx
STAFF_PHONE_DANIEL_K=+1xxxxxxxxxx
STAFF_PHONE_LENA_T=+1xxxxxxxxxx
```

**Relevant files:**
- `app/api/call/route.ts` — Twilio client, TwiML construction, localhost/production branching

---

## AI Agent Orchestration System

The AI layer is not a chatbot. It is a silent operations engine that monitors inputs, detects meaningful changes, and triggers coordinated responses across departments without requiring staff to manually relay information.

### 1. Event-Driven Cascade Logic

The core pattern is a cascade: one external event propagates automatically through every department it touches. The AI Cascade Feed in the dashboard is the audit trail of this propagation — every entry records what triggered the event, what the AI decided, what action was taken, and which guest and department are affected.

A typical cascade:
> Guest flight delayed 2h 15m → AI recalculates arrival → kitchen shifts dinner timing → valet pickup delayed → room prep rescheduled → concierge briefed automatically

Each step produces an entry in the feed tagged as `trigger`, `ai-update`, `action`, or `notification`. Action and notification events are directly sendable — a manager can dispatch the AI-composed message to the responsible employee via voice call with one click.

New events are injected into the feed on a staggered timer to simulate a live backend event stream. In production these would arrive via WebSocket or Server-Sent Events from an inference service.

### 2. Sentiment & Risk Scoring

Every guest carries a running sentiment score (0–100) derived from complaint logs, service request frequency, response times, historical stay data, and staff notes. The AI updates this score continuously and flags guests whose score crosses a risk threshold or drops sharply in a short window.

When a guest is flagged, the AI surfaces a recommended intervention (proactive call, upgrade offer, manager visit) and assigns it to the appropriate staff member with a suggested action. The goal is to catch dissatisfied guests before they check out unhappy or escalate publicly.

### 3. VIP Moment Detection

The AI cross-references guest profiles against a set of moment triggers: anniversaries and birthdays from profile data, milestone stay counts (e.g., 10th Rosewood visit), previously expressed preferences not yet actioned this stay, and upgrade eligibility based on occupancy and loyalty tier.

When a moment is detected, it surfaces to staff in the VIP Profiles panel with a suggested action and time window. The AI does not act autonomously — it hands off to the team, who confirm or dismiss.

### 4. Operational Bottleneck Detection

The AI monitors throughput metrics across departments in real time: kitchen cover load vs. capacity, valet queue depth vs. SLA, housekeeping rooms pending vs. arrival schedule. When a department exceeds a defined threshold, it raises a bottleneck alert with severity (warning or critical) and the number of affected guests. Staff reassignment stays with the supervisor — the AI ensures the right people are informed immediately rather than when a guest complains.

### 5. Voice Command Orchestration

The voice command pipeline adds a natural-language input layer to the orchestration system. A manager speaks an instruction; the system transcribes it, resolves the recipient, generates a voice note, and delivers it to the employee's phone — all within a single confirmed action. This bridges AI-generated alerts (which the system sends automatically) with manager-initiated directives (which require human judgment before sending).

---

## Project Structure

```
app/
  components/
    Header.tsx              — Live clock, summary counts
    GuestStatePanel.tsx     — Per-guest status, ETA, sentiment bar, risk flag
    BottlenecksPanel.tsx    — Department alerts with severity and affected guest count
    SentimentRiskPanel.tsx  — Ranked sentiment scores and high-risk callouts
    VIPMomentsPanel.tsx     — Detected moments with recommended staff actions
    StaffPanel.tsx          — Per-staff availability, current task, shift completion count
    CascadeFeed.tsx         — Live AI event log with ElevenLabs + Twilio send flow
    VoiceCommandBar.tsx     — Floating mic → STT → command modal → voice call
  lib/
    types.ts                — All TypeScript interfaces
    mockData.ts             — Static seed data for all panels
    audioStore.ts           — In-memory audio buffer with TTL
  api/
    speak/route.ts          — ElevenLabs TTS proxy
    transcribe/route.ts     — ElevenLabs STT proxy
    audio/[id]/route.ts     — Audio delivery endpoint for Twilio
    call/route.ts           — Twilio outbound call with TwiML
  page.tsx                  — Dashboard layout (server component)
  layout.tsx                — Font loading, global styles
  globals.css               — Tailwind v4 theme with brand color tokens
```

---

## Environment Variables

```bash
ELEVENLABS_API_KEY=           # ElevenLabs API key
TWILIO_ACCOUNT_SID=           # Twilio Account SID
TWILIO_AUTH_TOKEN=            # Twilio Auth Token
TWILIO_PHONE_NUMBER=          # Twilio number used as caller ID (FROM)
NEXT_PUBLIC_BASE_URL=         # Public URL for Twilio to fetch audio (use ngrok locally)

STAFF_PHONE_CHEF_MARTINEZ=
STAFF_PHONE_MARIA_L=
STAFF_PHONE_JAMES_W=
STAFF_PHONE_CARLOS_R=
STAFF_PHONE_PRIYA_S=
STAFF_PHONE_DANIEL_K=
STAFF_PHONE_LENA_T=
```

---

## Running Locally

```bash
npm install
npx next dev -p 3004
```

For Twilio audio delivery in local dev, run [ngrok](https://ngrok.com) and set `NEXT_PUBLIC_BASE_URL` to the ngrok HTTPS URL. Without it, the localhost fallback uses Twilio's built-in neural TTS instead of ElevenLabs audio.

```bash
npx ngrok http 3004
```

## Deploying to Vercel

```bash
vercel
```

Set all environment variables in the Vercel project dashboard. Set `NEXT_PUBLIC_BASE_URL` to your Vercel deployment URL so Twilio fetches ElevenLabs audio in production.
