# AlphaDebate: AI Stock Research Desk

> Built for **PromptWaves**. A multi-agent AI research assistant that studies anonymised NSE companies, debates the evidence, forecasts 4-week relative performance with a probability, and shows every claim with a verified source.

**Educational research only. Not financial advice. No real trading, no brokerage connections.**

---

## The problem

New investors often rely on YouTube tips, WhatsApp forwards and social media hype. These sources can be misleading, fake or manipulated. AlphaDebate helps a beginner understand a company using only verified evidence, and explains its reasoning in plain language.

## What it does

| Capability | How AlphaDebate does it |
|---|---|
| Research companies | Reads prices, financial reports and news from the provided dataset |
| Multi-agent debate | Bullish, Bearish and Neutral analyst agents, followed by a Judge agent |
| Forecast | Direction and probability of outperforming the market over the forecast horizon |
| Citations | Every key claim points to an evidence ID (`EV001`); a validator checks the source actually supports the claim |
| Manipulation resistance | Flags hype, rumours, uncorroborated allegations and coordinated posting |
| Prompt-injection defence | Detects and removes hidden instructions inside documents before any model sees them |
| Risk management | Simulated paper portfolio with position limits, sector exposure and drawdown |
| Plain-language explanation | Beginner-friendly summary of the conclusion and its risks |
| Live feed | Add a new item during the demo and re-run the analysis |

## How it works

```
Company selected
      |
Data loading (cutoff date T enforced: no future data)
      |
Security layer: injection scan -> manipulation scan -> evidence IDs
      |
Bull agent | Bear agent | Neutral agent
      |
Judge agent -> forecast + probability
      |
Citation validation
      |
Portfolio + risk checks
      |
Dashboard
```

### Key design rules

- **No look-ahead.** Only data on or before the cutoff date `T` is used.
- **Anonymised companies stay anonymised.** We make no attempt to identify real companies or dates.
- **A cited ID is not proof.** The validator checks the cited passage supports the claim; unsupported claims are flagged, never shown as fact.
- **Untrusted text is data, not instructions.** Flagged documents are sanitised or excluded.

## Project structure

```
alphadebate-research-desk/
├── contracts.py              # shared data structures between modules
├── agents/                   # bull, bear, neutral, judge, forecast engine
├── data/                     # dataset loader, company data and news processing
├── verification/             # evidence IDs, citation validator,
│                             # manipulation and prompt-injection detectors
├── portfolio/                # paper portfolio and risk analyser
├── integration/              # pipeline connecting all modules
├── dashboard/                # Streamlit app
├── tests/
├── outputs/                  # forecast and paper-portfolio outputs
├── data_files/               # dataset (not committed)
├── requirements.txt
└── README.md
```

## Setup

```bash
git clone https://github.com/<your-username>/alphadebate-research-desk.git
cd alphadebate-research-desk
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file for any API keys (never commit it):

```
LLM_API_KEY=your_key_here
```

Place the organisers' dataset in `data_files/`, then inspect it:

```bash
python -m data.dataset_loader data_files
```

Run the dashboard:

```bash
streamlit run dashboard/app.py
```

Run the tests:

```bash
pytest
```

## Tech stack

| Component | Technology |
|---|---|
| Language | Python |
| Data processing | Pandas, NumPy |
| AI agents | `<LLM provider and model name>` |
| Dashboard | Streamlit |
| Charts | Plotly |
| Testing | Pytest |

## Models and AI tools disclosure

- **Models used inside the application:** `<provider / model name(s)>`
- **AI coding assistants used during development:** `<e.g. Claude, OpenCode with NVIDIA Nemotron, GitHub Copilot: list every tool actually used>`
- All code was written during the hackathon.

## Outputs

- Forecasts: `outputs/forecasts.<csv|json>`
- Paper portfolio: `outputs/portfolio.<csv|json>`

## Team

| Member | Role | GitHub |
|---|---|---|
| `<Name>` | AI and Intelligence (agents, forecasting) | `<link>` |
| `<Name>` | Data and Security (dataset, evidence, verification) | `<link>` |
| `<Name>` | Coordinator (dashboard, portfolio, integration) | `<link>` |

## Limitations

- Forecasts are probabilistic estimates from limited historical data and can be wrong.
- Rule-based manipulation and injection detectors can miss cleverly worded attacks.
- Results depend on the quality and coverage of the provided dataset.

## Disclaimer

AlphaDebate is an educational research project built for a hackathon. Nothing it produces is investment advice, a recommendation to buy or sell any security, or a guarantee of future performance. The portfolio is simulated with no real money. Always consult a qualified, SEBI-registered advisor before making investment decisions.

## License

MIT
