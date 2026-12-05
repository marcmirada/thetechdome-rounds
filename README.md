# The Tech Dome — Startup Funding Rounds

An open, machine-readable dataset of startup funding rounds, maintained by [The Tech Dome](https://thetechdome.com).

There is no free, structured source of funding round data for the Spanish and wider European startup ecosystem — most of it sits behind paid platforms. This repo publishes the rounds tracked by The Tech Dome Monitor as plain JSON and CSV, updated daily, so anyone can use them in research, journalism, dashboards or their own tools.

## Files

| File | Description |
|---|---|
| `data/rounds.json` | Full dataset with metadata (`source`, `url`, `license`, `updated`, `rounds`) |
| `data/rounds.csv` | Same rounds as a flat CSV (investor lists joined with `; `) |
| `schema.json` | JSON Schema for `data/rounds.json` |

## Fields

| Field | Type | Notes |
|---|---|---|
| `date` | string (YYYY-MM-DD) | Announcement date |
| `startup` | string | Company name |
| `city` | string \| null | City where the startup is based |
| `country` | string | Country where the startup is based |
| `founders_from` | string \| null | Founders' origin, when known |
| `amount_eur` | number \| null | Round size in euros; `null` if undisclosed |
| `stage` | string | e.g. `pre-seed`, `seed`, `series-a`, `unspecified` |
| `lead_investors` | string[] | May be empty |
| `other_investors` | string[] | May be empty |
| `description` | string \| null | One-line description of the startup |
| `story` | string \| null | Link to The Tech Dome article, if any |

## Usage

```python
import json, urllib.request
url = "https://raw.githubusercontent.com/marcmirada/thetechdome-rounds/main/data/rounds.json"
rounds = json.load(urllib.request.urlopen(url))["rounds"]
print(len(rounds), "rounds")
```

```bash
curl -s https://raw.githubusercontent.com/marcmirada/thetechdome-rounds/main/data/rounds.json | jq '.rounds | length'
```

## Updates

A GitHub Action syncs the dataset from [thetechdome.com/data/rounds.json](https://thetechdome.com/data/rounds.json) every day and commits only when something changed, so the git history doubles as a changelog of the data.

## Contributing

Spotted a missing round, a wrong amount or a typo? Open an issue with a link to a public source (press release, company post, news article). Corrections are applied at the source and flow back here on the next sync.

## License

Data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can use it for anything, including commercially — just credit **The Tech Dome** with a link to [thetechdome.com](https://thetechdome.com).
