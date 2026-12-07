<h1 align="center">TravelBrain</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-blue.svg" alt="License"></a>
  <a href="https://github.com/YOUR-USERNAME/YOUR-REPO-NAME/issues"><img src="https://img.shields.io/github/issues/YOUR-USERNAME/YOUR-REPO-NAME.svg" alt="GitHub Issues"></a>
</p>

---

<p align="center"> A multi-agent AI travel planner. Describe the trip you want in
    plain English and get back flights, hotels, weather and a day-by-day
    itinerary, researched for you in about a minute.
    <br>
</p>

> Based on [TravelBrain-Multi-Agent-AI-Travel-Planner](https://github.com/KalyanM45/TravelBrain-Multi-Agent-AI-Travel-Planner) by KalyanM45, licensed under GPL-3.0.

## 📝 Table of Contents

- [About](#about)
- [How It Works](#how-it-works)
- [How It's Built](#how-its-built)
- [Getting Started](#getting_started)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)
- [License](#license)

## 🧐 About <a name = "about"></a>

Planning a trip usually means juggling half a dozen browser tabs: one for flights, another for hotels, a third for the weather, and a notes app where you try to fit it all into a sensible order. TravelBrain collapses that into a single conversation. You describe the trip you want in your own words, for example *"Plan a 10 day Europe trip from India in April, mid-range budget"*, and a team of AI specialists researches it. One looks into flights, another finds places to stay, another checks the weather. Their findings are pulled together into a single plan with a day-by-day schedule and a cost estimate.

| | |
|---|---|
| ✈️ **Flights** | Likely airports, airlines on the route, typical duration and fare range |
| 🏨 **Hotels** | Accommodation options matched to your destination and budget |
| 🌤️ **Weather** | Current conditions and the forecast, with travel advice |
| 🗺️ **Itinerary** | A realistic day-by-day plan you can actually follow |
| 💰 **Budget** | An estimated breakdown of what the trip will cost |

Plans are saved as you go, so you can reopen a trip later and ask follow-up questions without starting over.

## ⚙️ How It Works <a name = "how-it-works"></a>

The project uses a **multi-agent design**. Instead of one AI doing everything, the work is split between specialists, and a final step merges their results.

```
User request
     |
     v
Understand the request (destination, dates, budget, travellers)
     |
     +--> Flight agent   --> AviationStack API
     +--> Hotel agent    --> Tavily search API
     +--> Weather agent  --> OpenWeather API
     |
     v
Planner agent combines all findings
     |
     v
Itinerary + budget + final plan
     |
     v
Saved to PostgreSQL, shown in the web UI
```

1. **Request parsing:** the language model (Groq) reads your message and works out the origin, destination, dates, duration, travellers and budget.
2. **Specialist agents:** each agent handles one job and calls the service that fits it: flights from AviationStack, hotels through Tavily search, weather from OpenWeather.
3. **Planning:** a final agent takes everything the specialists found and writes the day-by-day itinerary and cost estimate.
4. **Saving:** the trip and its conversation are stored in PostgreSQL, which is how follow-up questions keep their context.
5. **Display:** the web frontend shows the result in tabs (Plan, Itinerary, Flights, Hotels, Weather) with copy, Markdown download and print options.

A plan takes 30-90 seconds because the agents run in turn and each step involves live API and model calls.

## 🛠️ How It's Built <a name = "how-its-built"></a>

### Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3.11 |
| Package management | [uv](https://docs.astral.sh/uv/) |
| AI model | Groq API (default `openai/gpt-oss-20b`, configurable) |
| Agent framework | **[check: e.g. LangGraph / LangChain / custom]** |
| Backend server | **[check: e.g. FastAPI / Flask]**, started from `app.py` on port 8000 |
| Database | PostgreSQL |
| Hotel search | Tavily |
| Flight data | AviationStack |
| Weather data | OpenWeather |
| Frontend | Web UI in `frontend/` **[check: framework]**, with light and dark mode |
| Deployment | Docker (`Dockerfile`, `docker-compose.yml`) and Vercel (`vercel.json`) |

### Project structure

```
.
├── app.py              # Entry point: starts the server and API
├── src/                # Agents, tools and core planning logic
├── frontend/           # Web interface
├── scripts/            # Helper scripts
├── Dockerfile          # Container build
├── docker-compose.yml  # Run the app in containers
├── vercel.json         # Vercel deployment config
├── pyproject.toml      # Project metadata and dependencies
├── uv.lock             # Locked dependency versions
└── LICENSE             # GPL-3.0
```

**[check: open `src/` and add a line for each main file]**

### Design choices

- **Specialist agents over one big prompt:** each agent gets one focused task and one data source, which keeps answers more accurate and easier to debug.
- **Live data tools:** hotels, flights and weather come from real APIs rather than the model's memory, so results are current.
- **Configurable model:** the model name is an environment variable, so a retired model can be swapped without changing code.
- **Persistent trips:** storing conversations in PostgreSQL lets users return and ask follow-ups.

## 🏁 Getting Started <a name = "getting_started"></a>

### Prerequisites

- **Python 3.11**
- **[uv](https://docs.astral.sh/uv/)** to install dependencies
- **A PostgreSQL database** (a free [Render](https://render.com/) instance works)
- **API keys** (all have free tiers): [Groq](https://console.groq.com/), [Tavily](https://tavily.com/), [AviationStack](https://aviationstack.com/), [OpenWeather](https://openweathermap.org/api)

### Installing

Clone the repository and move into it:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME
```

Install the dependencies:

```bash
uv sync
```

Create a file named `.env` in the project root and add your keys:

```dotenv
# Required
GROQ_API_KEY=your_groq_key
DATABASE_URL=postgresql://user:password@host:5432/dbname
TAVILY_API_KEY=your_tavily_key
AVIATIONSTACK_API_KEY=your_aviationstack_key
OPENWEATHER_API_KEY=your_openweather_key

# Optional
GROQ_MODEL=openai/gpt-oss-20b
```

| Variable | Required | What it's for |
|---|:---:|---|
| `GROQ_API_KEY` | ✅ | Powers the AI planning |
| `DATABASE_URL` | ✅ | Saves your trips so you can return to them |
| `TAVILY_API_KEY` | ✅ | Hotel search |
| `AVIATIONSTACK_API_KEY` | ✅ | Airport and airline information |
| `OPENWEATHER_API_KEY` | ✅ | Weather and forecasts |
| `GROQ_MODEL` | ❌ | Switch the AI model without editing any code |

Your `.env` file is ignored by Git. Never commit real keys.

Start the app:

```bash
uv run python app.py
```

Open **<http://127.0.0.1:8000>** in your browser. A green *API connected* dot at the bottom of the sidebar means you're ready.

## 🎈 Usage <a name="usage"></a>

**Planning a trip:** type your request into the box at the bottom and press **Enter**, for example:

> Plan a 10 day Europe trip from India in April, mid-range budget

> I want a relaxed 5 day trip to Rome and Florence in September for two people

You can also click one of the suggestion cards on the home screen. A plan takes 30-90 seconds, and you'll see each stage as it progresses.

**Trip builder:** click the sliders icon next to the message box, fill in origin, destination, dates, duration, travellers and budget, pick your interests, then hit **Write my prompt**.

**Reading your plan:** results are split into tabs: **Plan** · **Itinerary** · **Flights** · **Hotels** · **Weather**.

**Saving and exporting:**
- Every trip is saved to the sidebar automatically; click one to reopen it
- Ask follow-up questions on an open trip and it remembers the context
- Use the icons at the top of a result to copy, download as Markdown or print
- Click **New trip** to start fresh
- Switch between light and dark mode with the sun/moon icon in the sidebar

## 🤔 Troubleshooting <a name = "troubleshooting"></a>

<details>
<summary><b>The page loads but planning fails</b></summary>

Check the status indicator at the bottom of the sidebar. If it says *API unreachable*, restart the app with `uv run python app.py` and check the terminal for errors.
</details>

<details>
<summary><b>An error says the model does not exist</b></summary>

AI providers retire models over time. List the ones your key can use:

```bash
curl -s https://api.groq.com/openai/v1/models \
  -H "Authorization: Bearer $GROQ_API_KEY"
```

Pick one and set it as `GROQ_MODEL` in your `.env` file.
</details>

<details>
<summary><b>An error says DATABASE_URL is missing</b></summary>

Add a PostgreSQL connection string to your `.env` file (see [Installing](#getting_started)).
</details>

<details>
<summary><b>Plans take a long time</b></summary>

This is normal. Several specialists research your trip in turn using live data and AI calls, so 30-90 seconds is expected.
</details>

## 📄 License <a name = "license"></a>

Licensed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for details.
