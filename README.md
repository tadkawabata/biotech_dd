# biotech-dd
 
A due-diligence framework for biotech stocks, packaged as an agent skill (a `SKILL.md` file). Give it a ticker and it runs a fixed checklist with a small number of tool calls, then returns a standard write-up: verdict, catalysts, mechanism and precedents, trial data, approval odds, cash and dilution, ownership, scenarios with expected value, and a position plan.
 
## Modes
 
| Command | What it does |
| --- | --- |
| `full TICKER` | The complete checklist (default) |
| `quick TICKER` | Go / no-go in a few tool calls |
| `update TICKER` | Refreshes a saved DD file with new price, cash, catalysts and news |
| `why TICKER` | Explains a sharp price move |
| `claims TICKER` | Fact-checks a thesis, post or transcript against filings |
 
## Install
 
1. Download this repo and keep the `biotech-dd` folder with `SKILL.md` inside it.
2. Add it to any AI tool that supports agent skills. For a desktop or web app, zip the `biotech-dd` folder and upload it in the app's skills settings. For a coding agent, copy the folder into its skills directory.
 
## Requirements
 
- Python 3 with `yfinance` and `pandas` (`pip install yfinance pandas`) for the data script
- Web search and fetch, used for SEC filings, press releases and trial data
 
## Use
 
Ask your AI tool something like `quick VRTX` or `full SRPT`. If it can write files, results are saved to `dd/TICKER-YYYY-MM-DD.md`, so `update` mode can build on them later.
 
## Notes
 
- Every figure taken from a search is listed in a Sources section so it can be checked.
- Keep personal details (positions, cost basis, account info) out of the `dd/` files.
- This is a research aid, not financial advice. Verify everything against primary filings before you trade.
 
