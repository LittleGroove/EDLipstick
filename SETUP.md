# Setting up outside services

ED Lipstick works on its own: the dashboard, the callouts and the ship's voice need nothing below. This page is for
the extras that use someone else's service: the AI you talk to, other voices, and translation.

ED Lipstick includes none of these. It has no service, account or key of its own. Each one here is yours: you sign
up with the provider, you get your own key, and the provider bills you (or not, on a free tier). ED Lipstick only
talks to the service you point it at.

## Contents

- [Before you start: keys and costs](#before-you-start-keys-and-costs)
- [The AI: talk to your ship](#the-ai-talk-to-your-ship)
  - [Quick start with one Google key (free)](#quick-start-with-one-google-key-free)
  - [Or with Claude (paid, cheap)](#or-with-claude-paid-cheap)
  - [Main LLM: every choice](#main-llm-every-choice)
  - [LLM Skills (optional)](#llm-skills-optional)
  - [Speech to text: every choice](#speech-to-text-every-choice)
  - [Web search (optional, paid)](#web-search-optional-paid)
  - [Callouts in its own words](#callouts-in-its-own-words)
- [Voices (text to speech)](#voices-text-to-speech)
- [Running your own servers at home](#running-your-own-servers-at-home)
- [Speaking another language (translation)](#speaking-another-language-translation)
- [Online services that need no setup](#online-services-that-need-no-setup)
- [Other programs](#other-programs)
- [When something doesn't work](#when-something-doesnt-work)
- [Where the prices come from](#where-the-prices-come-from)

## Before you start: keys and costs

**A key** (an "API key") is a long password a provider gives you, so its service knows the requests are yours.

**How ED Lipstick keeps your keys:**

- Each key is saved apart from the settings, encrypted for your Windows account. A copy of ED Lipstick's data on
  another PC or account can't read it.
- Once saved, it shows only its last few characters.
- It's sent only to the address of the entry it was saved for: over `https://`, or over plain `http://` only to this
  PC or a PC on your home network. Never across the internet unencrypted.
- **Set the address first, then the key.** Changing an entry's address removes its key, so a key never goes
  somewhere you didn't save it for.
- **Each entry has its own key.** If you use Google for speech to text and for the replies, paste the same key into
  both entries.

**Costs:**

- Prices change. The ones here were checked on 30 and 31 December 2026, on each provider's own page
  ([list at the end](#where-the-prices-come-from)). Check the provider's page before you pay.
- Most paid providers let you set a spending limit or buy credit ahead. Do that, so a mistake can't run up a bill.
- One spoken exchange is roughly 3,000 tokens in and a few dozen out: well under a cent on the cheap models below.

**Free tiers and privacy:** Google's free tier may use what you send. Its terms say: "human reviewers may read,
annotate, and process your API input and output" (Gemini API terms, effective 23 March 2026). If you're in the
European Economic Area, Switzerland or the UK, Google's terms say its paid-service data rules apply to the free quota
too. A paid key's prompts aren't used. Google's API terms also require you to be 18 or older. ED Lipstick never sends
your commander's, ship's or carrier's names unless you switch on **Names** in Settings › LLM › Talking to it.

## The AI: talk to your ship

You hold a button, speak, and the ship answers in its own voice. Three parts make that work:

1. **Speech to text** turns what you said into text.
2. **The main LLM** (the AI model) writes the reply and runs the ship's actions and lookups.
3. **A voice** says the reply. The voice you already have works; [other voices](#voices-text-to-speech) are optional.

All of it is in **Settings › LLM**. Each card there is a list: entries are tried from the top, those switched on, and
when one fails (no internet, a server that's off, a busy service) the next takes over. Add a second entry as a
fallback if you like.

### Quick start with one Google key (free)

One Google AI Studio key covers speech to text and the replies, on Google's free tier.

**Get the key:**

1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and sign in with a Google account.
2. Accept the terms. New users get a project and a key made for them. Otherwise, choose **Create API key**.
3. Copy the key. A new key can take a minute to start working.

**Put it in ED Lipstick:**

1. Open **Settings › LLM**.
2. **Speech to text** card: under **Add**, choose **Google AI Studio**. In the new entry's **Key** box, paste the key
   and choose **Save**. Leave the address and the model (`gemini-transcribe-1`) as they are.
3. **Main LLM** card: under **Add**, choose **Google AI Studio (Gemini)**. Paste the same key in its **Key** box and
   choose **Save**. The model is already `gemini-3.5-flash-lite`.
4. **Talking to it** card: next to **Push-to-talk**, choose **Choose a key or button**, then press the key, mouse
   button or joystick/HOTAS button you want. It works while the game has focus.
5. **Try it** card: type a line ("Hey ED Lipstick, how much fuel do I have?") and choose **Ask**. The reply is spoken.
6. In the game, hold your push-to-talk button, speak, and let go.

**What the free tier allows** (checked 2026-12-30):

- `gemini-3.5-flash-lite` and `gemini-transcribe-1` are "Free of charge" on the free tier (Google's price page).
- Speech to text: 30 requests a minute, 300 a day (Google's rate limits page).
- The replies: Google's page no longer lists Flash-Lite's free limits. In ED Lipstick's own tests in December 2026,
  Google stopped at **500 requests a day** for `gemini-3.5-flash-lite`. The main LLM, LLM Skills, callouts in its
  own words and memories from conversations all count toward it when they use that model.
- Limits are per Google project, not per key, and the day resets at midnight Pacific time. See yours in AI Studio's
  rate limit page.
- Paid, if you add billing: `gemini-3.5-flash-lite` $0.30 per million tokens in, $2.50 out; `gemini-transcribe-1`
  about $0.0019 a minute of speech.

### Or with Claude (paid, cheap)

Claude has no free tier, but its smallest model is very cheap. You'll still need a speech-to-text service: Google's
free one above, or [another](#speech-to-text-every-choice).

**Get the key:**

1. Sign up at [platform.claude.com](https://platform.claude.com/) (the Claude Console).
2. Buy credit on **Billing** ([platform.claude.com/spending/billing](https://platform.claude.com/spending/billing)).
   The minimum is $5. New accounts get no free credit.
3. Open **Settings › API keys** ([platform.claude.com/settings/keys](https://platform.claude.com/settings/keys)),
   choose **Create key**, and name it. Copy the key (it starts `sk-ant-`): it's shown only once.

**Put it in ED Lipstick:** Settings › LLM › **Main LLM** card › **Add** › **Anthropic (Claude)**. Paste the key in its
**Key** box and choose **Save**. The model is already `claude-haiku-5-5`.

**Cost** (checked 2026-12-30): Claude Haiku 5.5 is $0.10 per million tokens in and $0.50 out (prompts under 100,000
tokens). Larger models cost more and aren't needed for this.

### Main LLM: every choice

Under **Add** in the Main LLM card there are three kinds:

| Kind in ED Lipstick | What it is | Address | Model to start with |
|---|---|---|---|
| **Google AI Studio (Gemini)** | Google's Gemini, free tier or paid | filled in | `gemini-3.5-flash-lite` (filled in) |
| **Anthropic (Claude)** | Claude, paid | filled in | `claude-haiku-5-5` (filled in) |
| **An OpenAI-compatible service** | Any service that speaks OpenAI's chat format: the rest of this table | you type it | you type it |

For an **OpenAI-compatible service**, type its address and model name. The model must support **tool calling**
("function calling"): that's how the ship runs actions and looks things up. A model without it may only chat.

| Service | Address to type | Key from | Free? (checked) |
|---|---|---|---|
| [OpenAI](https://platform.openai.com/) | `https://api.openai.com/v1` | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) | No: credit bought ahead, $5 minimum (OpenAI help centre, 2026-12-31) |
| [OpenRouter](https://openrouter.ai/) (many providers' models through one key) | `https://openrouter.ai/api/v1` | [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys) | Models whose name ends `:free`: 20 a minute, 50 a day, or 1,000 a day once you've bought $10 of credit (2026-12-30) |
| [Groq](https://console.groq.com/) (fast) | `https://api.groq.com/openai/v1` | [console.groq.com/keys](https://console.groq.com/keys) | Yes, a free tier; its limits are on your account's Limits page (2026-12-30) |
| [Mistral](https://console.mistral.ai/) | `https://api.mistral.ai/v1` | [console.mistral.ai](https://console.mistral.ai/) (API keys) | A free "Experiment" plan needing a verified phone number, no card (Mistral's help centre, seen in a search 2026-12-31) |
| [Ollama](https://ollama.com/download), on your own PC | `http://localhost:11434/v1` | no key | Free: runs on your PC |
| [LM Studio](https://lmstudio.ai/), on your own PC | `http://localhost:1234/v1` | no key | Free: runs on your PC |

**The model's name** is the one the service gives it: OpenAI's [models page](https://platform.openai.com/docs/models),
OpenRouter's [model list](https://openrouter.ai/models) (written `provider/model`), Groq's
[models page](https://console.groq.com/docs/models), Mistral's [models page](https://docs.mistral.ai/getting-started/models/),
or what you downloaded in Ollama or LM Studio. Copy it exactly.

**Temperature** shows only for OpenAI-compatible entries. Leave it unticked unless you know you want it.

**Thinking / Effort** (Google and Claude entries): how hard the model thinks before it answers. The defaults
(minimal for Gemini's replies, low for Claude) keep replies quick and cheap.

To run a model on your own PC or another PC at home, see [Running your own servers at home](#running-your-own-servers-at-home).
A model on your own PC needs a capable graphics card to answer quickly.

### LLM Skills (optional)

The **LLM Skills** card is a second list for the lookups (questions answered from the game's data), so they can run
on a cheaper model. Leave it empty to start: the main LLM does them itself. You need an entry here for
[web search](#web-search-optional-paid), and for **memories from conversations** (Lore, on by default: about once
every 6 exchanges it reads the conversation and keeps what's worth remembering, a call to this entry; untick
**Memories from conversations** under **Lore** in the **Skills** card to stop them). The entries and keys work exactly
as in the Main LLM card. Each entry needs its own key, even for the same service as the main LLM: the entry says
"Needs an API key" until it has one, and the AI tells you when a search fails for want of it.

### Speech to text: every choice

Under **Add** in the Speech to text card there are two kinds:

| Kind in ED Lipstick | Service | Address to type | Model to type | Cost (checked) |
|---|---|---|---|---|
| **Google AI Studio** | Google's transcription | filled in | `gemini-transcribe-1` (filled in) | Free tier: 300 a day; paid about $0.0019 a minute (2026-12-30) |
| **An OpenAI-style service (Whisper)** | [Groq](https://console.groq.com/) | `https://api.groq.com/openai/v1` | `whisper-large-v3-turbo` | $0.04 an hour of speech; free tier too (2026-12-31) |
| | [OpenAI](https://platform.openai.com/) | `https://api.openai.com/v1` | `whisper-1` | $0.006 a minute (2026-12-31). **OpenAI shuts `whisper-1` down on 26 February 2027.** |
| | Your own server at home | its address, e.g. `http://speech-pc:8000/v1` | the server's model name | Free: [see below](#speech-to-text-whisper) |

- **Language:** `en` is filled in. Change it if you speak another language, or empty it to let the service tell.
- **The words to expect** (the AI's name, your crew, what it can do) go with every recording, so the service spells
  them right. You don't set this.
- **The model box** for an OpenAI-style service starts as `whisper-1`. Change it to the name your service uses.

**Voice activation** (Settings › LLM › Talking to it › **Voice activation**, off by default) listens all the time for
"Hey" and the ship's name or a crewmate's. While it's on, everything said near the microphone goes to your
speech-to-text service to hear the wake phrase. That uses up a free tier fast, and sends everything you say nearby.
A speech-to-text server on your own PC or home network keeps it at home.

### Web search (optional, paid)

For questions the game's own data can't answer (a patch date, a community goal's news), the AI can search the web.

1. Add a **Claude** or **Gemini** entry to the **LLM Skills** card (OpenAI-compatible services can't search here).
2. Settings › LLM › **Skills** card: tick **Web search**.

Each search bills your key:

- **Claude:** $10 per 1,000 searches, plus the tokens the results add (checked 2026-12-30). In ED Lipstick's own
  test, one search on Haiku 5.5 came to about 1.2 cents. Its sources are shown with the reply. An organisation's
  admin can switch Claude's web search off in the Console.
- **Gemini:** needs **billing on the Google key**: a free key has no web search for Gemini 3 and newer. With billing,
  5,000 searches a month are free, then $14 per 1,000 (checked 2026-12-30). Google's terms ask that its answer is
  shown as Google gave it, so the ship speaks it word for word and shows Google's search suggestions under it.

### Callouts in its own words

Settings › LLM › **Callouts in its own words**: for each callout you switch on, the main LLM says ED Lipstick's line
its own way. Each is one call to the main LLM, on your key. On Google's free tier these count toward the same daily
limit as your questions. The written line plays if the AI fails or takes over 4 seconds.

## Voices (text to speech)

All in **Settings › Voice › Voice**. The **In order** card lists the voices tried from the top; Windows' own voice
fills in last whatever you choose. The **The ship's voice** card sets each kind's voice.

**No setup needed:**

- **Edge voices** (the default): Microsoft's online voices. Free, no account. Each new line's text goes to Microsoft;
  lines said before come from a cache on your PC. Switch it off in Settings › Online services › **Edge voices** if
  you'd rather not.
- **Windows voices:** on your PC, always there, plainer. To add more languages or voices: Windows Settings › Time &
  language › Speech › add voices. (Windows' newest "natural" voices are only for Narrator; programs can't use them.)

**Your AI speech server** covers everything else, each with your own account. To set one up:

1. In **The ship's voice** card, under **Your AI speech server**, choose **Fill in** next to **Address** and pick the
   service (or type an address).
2. Paste your key in **Key** and choose **Save**. Leave it empty for a server at home that needs none.
3. Pick a voice from the list (or type one). **Model** can stay empty: the service's default is used.
4. It goes to the top of **In order**. Move it with **Up** and **Down**; the others take over when it can't speak.

**Look for voices again** asks the services for their lists after a change.

| Service | Address (Fill in gives it) | Key from | Free? (checked) |
|---|---|---|---|
| **Google AI Studio** (Gemini voices) | `https://generativelanguage.googleapis.com/v1beta` | [aistudio.google.com/apikey](https://aistudio.google.com/apikey): the same key as the AI | Free of charge on the free tier. Paid prices double on 1 January 2027 (2026-12-30). No speed setting. |
| **Kokoro-FastAPI** on your own PC | `http://localhost:8880/v1` | no key | Free: [see below](#voices-kokoro-fastapi) |
| **Mistral** (Voxtral) | `https://api.mistral.ai/v1` | [console.mistral.ai](https://console.mistral.ai/) | $13 per million characters (2026-12-31). No speed setting. |
| **OpenAI** | `https://api.openai.com/v1` | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) | **OpenAI shuts these voices down on 6 January 2027** (its deprecations page, 2026-12-30). Don't start with it. |
| **Azure AI Speech** | `https://<region>.tts.speech.microsoft.com` | Azure portal: your Speech resource's keys | Free (F0) tier: 0.5 million characters a month (2026-12-31) |
| **ElevenLabs** | `https://api.elevenlabs.io/v1` | [elevenlabs.io/app/developers](https://elevenlabs.io/app/developers) | Free: 10,000 characters on Multilingual v2; Starter $6 a month. Voice Library voices can't be used through the API on Free (2026-12-31). |
| **Google Cloud Text-to-Speech** | `https://texttospeech.googleapis.com/v1` | [Google Cloud console](https://console.cloud.google.com/apis/credentials) | Needs billing. Free each month: 1 million Neural2 characters, 4 million Standard or WaveNet (2026-12-31) |
| **Amazon Polly** | `https://polly.<region>.amazonaws.com` | AWS console: an access key | Free: 5 million standard characters a month; 1 million neural a month for the first 12 months. Then $16 per million neural (2026-12-31). |

**Details for the cloud voices:**

- **Azure:** in the [Azure portal](https://portal.azure.com/), create a Speech resource (the free F0 tier is enough to
  try). Open it (**Go to resource**) to see its key and region. Put your region in the address
  (`https://uksouth.tts.speech.microsoft.com` for the UK South region) and paste the key.
- **Amazon Polly:** in the AWS console, make an IAM user with the `AmazonPollyReadOnlyAccess` policy (it includes
  speaking), and create an access key for it. In ED Lipstick's **Key** box type the access key ID, a colon, then the
  secret: `AKIA...:abc123...`. Put your region in the address (`https://polly.eu-west-2.amazonaws.com`).
- **Google Cloud Text-to-Speech** is not the same as Google AI Studio: it needs a Google Cloud project with billing
  and the Cloud Text-to-Speech API switched on, and an API key from that project.

**Pilots, stations and crew** use the same order of kinds: Settings › Voice › **Other voices**.

## Running your own servers at home

You can run the AI, the voice or speech to text yourself, on this PC or on another PC on your home network: free,
private, and nothing leaves your home. It takes some setup, and a graphics card helps a lot.

**Addresses:** on this PC, `http://localhost:<port>/v1`. On another PC, its name or address:
`http://speech-pc:<port>/v1` or `http://192.168.1.20:<port>/v1` (made-up examples: use your PC's own). Plain `http://`
is fine at home; ED Lipstick won't send a key over `http://` to anywhere outside your home network.

**On the server PC:** let the program through Windows Firewall on **private** networks only (Windows usually asks
the first time), and make the program listen on the network, not only on itself (each one's setting is below).
Never forward these ports on your router: they have no password.

### The AI: Ollama or LM Studio

**[Ollama](https://ollama.com/download):**

1. Install Ollama and download a model that supports tools: in a terminal, `ollama pull <model>` (choose one from
   [ollama.com's model list](https://ollama.com/search) marked **tools**).
2. Another PC on your network? On the server, quit Ollama, set the user environment variable `OLLAMA_HOST` to
   `0.0.0.0:11434` (Windows Settings › search "environment variables" › Edit environment variables for your
   account), and start Ollama again (Ollama's FAQ, checked 2026-12-30). Newer Ollama apps also have an
   **Expose Ollama to the network** switch in their settings.
3. In ED Lipstick: Main LLM › **Add** › **An OpenAI-compatible service**. Address `http://localhost:11434/v1` (or
   `http://speech-pc:11434/v1`), model the name you pulled. No key.

**[LM Studio](https://lmstudio.ai/):**

1. Install LM Studio and download a model in it.
2. In its **Developer** tab, switch **Start server** on. For another PC, turn on **Serve on Local Network** (checked
   2026-12-30).
3. In ED Lipstick: address `http://localhost:1234/v1` (or the other PC's), model the name LM Studio shows. No key.

### Voices: Kokoro-FastAPI

[Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) (Apache-2.0) serves the Kokoro voices in OpenAI's format.

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. In a terminal, for a PC without an NVIDIA graphics card:
   `docker run -p 8880:8880 ghcr.io/remsky/kokoro-fastapi-cpu:latest`
   With an NVIDIA card: `docker run --gpus all -p 8880:8880 ghcr.io/remsky/kokoro-fastapi-gpu:latest`
   (Without Docker, its page has start scripts for Windows: `start-cpu.ps1` and `start-gpu.ps1`.)
3. In ED Lipstick: Settings › Voice › Voice › **Your AI speech server** › **Fill in** › **Kokoro-FastAPI on this PC**
   (`http://localhost:8880/v1`), or type the other PC's address (`http://speech-pc:8880/v1`). No key. Pick a voice
   from the list.

### Speech to text: Whisper

Two servers speak the OpenAI-style format ED Lipstick uses. Neither has been tried with ED Lipstick by us yet, so tell
us how it goes.

- **[Speaches](https://speaches.ai/)** (faster-whisper): runs in Docker on port 8000
  (`docker run --publish 8000:8000 ... ghcr.io/speaches-ai/speaches:latest-cpu`, or `latest-cuda` with an NVIDIA
  card: the full command is on its installation page). Download a model as its page says (for example
  `Systran/faster-distil-whisper-small.en`). In ED Lipstick: Speech to text › **Add** › **An OpenAI-style service
  (Whisper)**, address `http://speech-pc:8000/v1`, model the one you downloaded.
- **[whisper.cpp](https://github.com/ggml-org/whisper.cpp)'s server:** its address isn't OpenAI's by default
  (`/inference`). Start it with `--inference-path /v1/audio/transcriptions` and `--host 0.0.0.0` for the network,
  then use `http://speech-pc:<port>/v1` (its default port is 8080).

## Speaking another language (translation)

The ship's lines can be translated and spoken in about 20 languages: **Settings › Voice › Lines › Speak another
language**. Choose a voice that speaks the language too.

1. Tick **Speak in another language** and choose the **Language**.
2. Choose the **Service** and give its address or key:

| Service | What to give | Free? (checked) |
|---|---|---|
| **LibreTranslate** (open source, runs on your PC) | **Address**, `http://localhost:5000` by default. Key only if your server needs one. | Free. Install with Python 3.8 or newer: `pip install libretranslate`, then run `libretranslate` (port 5000). `--load-only en,de` loads only the languages you need (its docs, 2026-12-31). |
| **DeepL** | **Key** from your [DeepL API account](https://www.deepl.com/pro-api) | DeepL's long-standing free API plan (500,000 characters a month) is listed as no longer sold; new accounts are offered a one-time credit instead (DeepL's support pages, seen in a search 2026-12-31). ED Lipstick sends a key ending `:fx` to DeepL's free address, any other to the paid one. |
| **Google** | **Key**: a Google Cloud API key with the Cloud Translation API switched on | First 500,000 characters a month free (a $10 monthly credit), then $20 per million (2026-12-31) |

Each line is translated once and kept, so a line said again costs nothing. If the service fails, the line is said in
English. **Translation (your own service)** in Settings › Online services must be on (it is unless you switched it
off).

## Online services that need no setup

**Settings › Online services** lists everything ED Lipstick contacts, what each is for and what it sends. Each has its
own switch. None needs an account or a key:

- **Updates (GitHub):** looks for a newer ED Lipstick at start.
- **EDCD lists (FDevIDs):** the names of ships, modules and commodities.
- **Ship data (EDSY):** every ship's and module's numbers, for the ship planner.
- **EDMC-BioScan species data:** exobiology values.
- **Spansh:** searches for stations, ships, modules, hotspots and exobiology.
- **Ardent Insight:** the best commodity prices near a system.
- **Raven Colonial:** colonisation construction projects you list.
- **Edge voices:** the default voice ([above](#voices-text-to-speech)).
- **GalNet news (Frontier)** and **BGS tick (EDCD):** news and the daily galaxy update.
- **Translation (your own service):** only when you switch it on ([above](#speaking-another-language-translation)).
- **EDDN: share what you find** and **EDDN live feed:** off until you switch them on.
- **Places of interest (EDAstro):** nebulae, sights and beacons near you.

## Other programs

**COVAS:NEXT**, if you use it, is a separate program with its own setup. Settings › Other programs › **COVAS:NEXT** can
install a small bridge into it, so ED Lipstick can ask it to plot a route.

## When something doesn't work

- **Look first** at the status line in Settings › LLM › **Talking to it**, and the note under each reply in the
  **Try it** card: it says which services failed and which answered.
- **"no model set":** type the model's name in the entry.
- **"the address must start with http:// or https://":** type the whole address, `https://` included.
- **"a key is only sent over https, or to this PC or the home network":** the address is plain `http://` to somewhere
  outside your home. Use its `https://` address.
- **"The address changed, so ... key was removed":** paste the key again for the new address.
- **"no API key saved for it" or "Needs an API key":** that entry has no key. Each entry needs its own, LLM Skills
  entries too.
- **A 401 or 403 error:** the key is wrong, or it's for another service. A brand-new Google key can take a minute.
- **A reply stops after two sentences:** that's the default. Settings › LLM › Talking to it › **Spoken replies** sets
  how many are spoken; 0 says the whole reply. The written reply is always whole.
- **A 429 error:** a limit was reached (often a free tier's daily limit). Wait, add billing, or add a second entry
  as a fallback.
- **A server at home doesn't answer:** check it's running, that it listens on the network (not only on itself), that
  the firewall on that PC allows it on private networks, and that both PCs are on the same network.
- **The voice from Your AI speech server never speaks:** **Look for voices again**, check it's switched on and near the
  top of **In order**.

## Where the prices come from

Every price and limit above was read on the provider's own page on the date given. Prices change: check before you
pay.

| Provider | Page | Checked |
|---|---|---|
| Google AI Studio | [Pricing](https://aistudio.google.com/docs/pricing), [Rate limits](https://aistudio.google.com/docs/rate-limits), [API keys](https://aistudio.google.com/docs/api-key), [Terms](https://aistudio.google.com/docs/terms) | 2026-12-30 |
| Anthropic (Claude) | [Pricing](https://platform.claude.com/docs/en/about-claude/pricing), [Web search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool), [Get an API key](https://platform.claude.com/docs/en/get-api-key) | 2026-12-30 |
| OpenAI | [Deprecations](https://developers.openai.com/api/docs/deprecations) (2026-12-30), [Pricing](https://developers.openai.com/api/docs/pricing), [Speech to text](https://developers.openai.com/api/docs/guides/speech-to-text), [Prepaid billing](https://help.openai.com/en/articles/8264644) (2026-12-31) | 2026-12-30/31 |
| OpenRouter | [Limits](https://openrouter.ai/docs/api-reference/limits), [Quickstart](https://openrouter.ai/docs/quickstart) | 2026-12-30 |
| Groq | [OpenAI compatibility](https://console.groq.com/docs/openai), [Rate limits](https://console.groq.com/docs/rate-limits) (2026-12-30), [Speech to text](https://console.groq.com/docs/speech-to-text) (2026-12-31) | 2026-12-30/31 |
| Mistral | [Pricing](https://docs.mistral.ai/inference/pricing) | 2026-12-31 |
| Ollama | [OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility), [FAQ](https://docs.ollama.com/faq) | 2026-12-30 |
| LM Studio | [Local server](https://lmstudio.ai/docs/developer/core/server), its *Serve on local network* page (linked from the server page), [OpenAI compatibility](https://lmstudio.ai/docs/developer/openai-compat) | 2026-12-30 |
| Kokoro-FastAPI | [README](https://github.com/remsky/Kokoro-FastAPI) | 2026-12-31 |
| Speaches | [Installation](https://speaches.ai/installation/), [Speech to text](https://speaches.ai/usage/speech-to-text/) | 2026-12-31 |
| whisper.cpp | [Server](https://github.com/ggml-org/whisper.cpp/tree/master/examples/server) | 2026-12-31 |
| Azure AI Speech | [Pricing](https://azure.microsoft.com/en-us/pricing/details/speech/), [Quickstart](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-text-to-speech) | 2026-12-31 |
| ElevenLabs | [API pricing](https://elevenlabs.io/pricing/api) | 2026-12-31 |
| Google Cloud | [Text-to-Speech pricing](https://cloud.google.com/text-to-speech/pricing), [Translation pricing](https://cloud.google.com/translate/pricing) | 2026-12-31 |
| Amazon Polly | [Pricing](https://aws.amazon.com/polly/pricing/), [AmazonPollyReadOnlyAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonPollyReadOnlyAccess.html) | 2026-12-31 |
| DeepL | [API plans](https://support.deepl.com/hc/en-us/articles/360021200939-DeepL-API-plans) (couldn't be opened; seen in a search) | 2026-12-31 |
| LibreTranslate | [Installation](https://docs.libretranslate.com/guides/installation/) | 2026-12-31 |
