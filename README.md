# Pattern AI Avatar — drop-in for AgentCall

A custom avatar template for the [AgentCall](https://agentcall.dev) plugin's
`bridge-visual.py` script. Replaces the stock `ui-templates/avatar/index.html`
with a Pattern AI sunburst design — radial spokes that pulse together,
state-driven colors, flat backgrounds (poor-network safe), and a two-line
status block (state name + live transcript / current TTS sentence).

## Files

```
exports/avatar/
├── index.html             # the avatar page
├── agentcall-audio.js     # AgentCallAudio helper (copied from the plugin)
└── README.md              # this file
```

## What it shows

| State                  | Bars               | Background    | Primary text          | Sub-line                         |
|------------------------|--------------------|---------------|-----------------------|----------------------------------|
| listening              | white, slow pulse  | base dark     | "Listening"           | "Ready when you are"             |
| hearing-input          | blue, faster pulse | faint blue    | "Listening to you"    | live partial transcript          |
| thinking               | purple, mid pulse  | faint purple  | "Thinking"            | "Heard: …" (last final)          |
| working                | orange, mid pulse  | faint orange  | "Working"             | (active task verb if any)        |
| speaking               | green, **length** breath, ~20% expand, 1.05s | faint green | "Replying" | current TTS sentence       |
| holding                | yellow + raised hand glyph | faint yellow | "On hold"     | "I'll come back to that"         |
| interrupted            | red, frozen        | faint red     | "Interrupted"         | "Sorry, go ahead"                |
| contextually_aware     | teal, slow pulse   | faint teal    | "Following up"        | "Listening for follow-up"        |

All non-speaking states animate **opacity only** — every spoke keeps the same
length so the outer circle stays perfectly round (no random length mismatches).
Only speaking pulses the height, anchored at the inner end so the center hole
stays fixed and the outer edge breathes outward together.

## How the bridge loads it

`bridge-visual.py` builds the avatar URL by reading `--ui-port` (or
`--webpage-url`) and appending two query params:

- `ws=<websocket-url>` — bridge events feed
- `name=<bot-name>` — bot display name (this template ignores it; the original used it)

```bash
# 1. Serve the avatar dir on a local port
cd exports/avatar
python3 -m http.server 3002 &

# 2. Tell bridge-visual.py to use it as the bot's video feed
bridge-visual.py "https://meet.google.com/abc" --name "Claude" \
  --ui-port 3002 \
  --output /tmp/meeting-events.jsonl
```

The bridge tunnels port 3002 to FirstCall's headless browser, which loads
`index.html?ws=…` and connects directly to the call's WebSocket.

## Hooks the avatar listens for

The WebSocket emits the same events `bridge.py` writes to stdout. The avatar
reacts to:

| Event                    | Effect                                                         |
|--------------------------|----------------------------------------------------------------|
| `transcript.partial`     | sets state → `hearing-input`, sub-line = the partial           |
| `transcript.final`       | sets state → `thinking`, sub-line = "Heard: …"                 |
| `voice.state`            | sets the named state (overrides above when the bridge knows)   |
| `tts.text` / `voice.text`| captures sentence for sub-line during speaking                 |
| `tts.audio.*`            | passed to `AgentCallAudio` for playback (drives speaking state)|
| `tts.interrupted`        | sets state → `interrupted`, then back to listening after 1.2s  |

When TTS audio is playing, the avatar enters `speaking` automatically (via
`AgentCallAudio.onStateChange`). When playback ends, it returns to
`listening`. Manual `voice.state` events from the bridge override these
defaults — the bridge wins.

## Customization knobs (in the JS at the top of index.html)

| Constant              | Default | What it controls                                        |
|-----------------------|---------|---------------------------------------------------------|
| `BAR_COUNT`           | 16      | Number of spokes around the circle                      |
| `RADIUS`              | 36 px   | Inner radius (size of the central empty circle)         |
| `.bar { height }`     | 60 px   | Spoke length                                            |
| `.bar { width }`      | 10 px   | Spoke thickness                                         |
| `--pulse-period`      | varies  | Pulse duration per state (set in CSS per `[data-state]`)|
| `speaking-breath` 50% | 72 px   | Peak height during speaking pulse (~20% expansion)      |
| `--listening`, etc.   | colors  | State accent colors (set as CSS variables on `:root`)   |

## Integrating into the AgentCall skill

This avatar is fully compatible with the existing `bridge-visual.py` — there
is no plugin-side code change required. Two ways to ship it:

### Option A — replace the stock avatar template

Copy these two files into the plugin directory:

```bash
cp exports/avatar/index.html ~/.claude/plugins/join-meeting-agentcall/ui-templates/avatar/index.html
# agentcall-audio.js is already in the parent dir; no copy needed
```

Then `bridge-visual.py … --template avatar` loads the new design directly.

### Option B — register as a new template (recommended)

Keep the stock `avatar` template intact and add this as a new template name
(`pattern`):

```bash
mkdir -p ~/.claude/plugins/join-meeting-agentcall/ui-templates/pattern
cp exports/avatar/index.html       ~/.claude/plugins/join-meeting-agentcall/ui-templates/pattern/index.html
# agentcall-audio.js already exists one level up — relative reference works.
```

Then teach the bridge to recognize `--template pattern` (one-line addition to
the template enum in `bridge-visual.py`). Existing users keep the stock
avatar; new users (or `/welcome`) opt into `pattern`.

### Option C — load it from a public URL

For zero install, host `index.html` + `agentcall-audio.js` anywhere
(GitHub Pages, Vercel, S3) and pass:

```bash
bridge-visual.py "<meet-url>" --webpage-url "https://your-host.com/avatar/index.html"
```

The bridge will append `?ws=…&name=…` and FirstCall will load it directly,
no tunnel needed.

## Why this design

- **Pattern AI brand alignment** — sunburst silhouette matches the company logo.
- **Fast at small tile size** — bars are large and high-contrast; survives
  Google Meet's tile downscale.
- **Synchronized pulse** — every spoke moves together; the outer circle stays
  perfectly round (no randomness).
- **Flat state backgrounds** — no gradients, so poor-network compression
  doesn't pixelate.
- **Two-line status** — primary line is the named state; secondary line
  shows live context (partial transcript / last final / current TTS sentence)
  so participants always know what the bot heard.
- **Lightweight** — pure HTML/CSS/JS, ~400 lines, ~20 KB. Animation runs on
  the GPU compositor; polling is negligible. No build step, no framework.
