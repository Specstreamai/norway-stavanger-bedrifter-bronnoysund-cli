# Norway Stavanger Bedrifter Bronnoysund CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `no-bedrifter-lists` catalog, covering **17,684 verified records** in the full dataset.

* **Full downloadable CSV dataset (17,684 rows):** [https://specstream.ai/data/no-bedrifter-lists/bedrifter-i-stavanger](https://specstream.ai/data/no-bedrifter-lists/bedrifter-i-stavanger)
* **Browse all no bedrifter lists datasets:** [https://specstream.ai/data/no-bedrifter-lists](https://specstream.ai/data/no-bedrifter-lists)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai](https://specstream.ai)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search cloud --json
```

## Schema

| Column | Description |
| --- | --- |
| `Bedriftsnavn` | Structured field from the live SpecStream no bedrifter lists dataset |
| `Organisasjonsnummer` | Structured field from the live SpecStream no bedrifter lists dataset |
| `Organisasjonsform` | Structured field from the live SpecStream no bedrifter lists dataset |
| `Næringskode NACE` | Structured field from the live SpecStream no bedrifter lists dataset |
| `Kommune` | Structured field from the live SpecStream no bedrifter lists dataset |
| `Poststed` | Structured field from the live SpecStream no bedrifter lists dataset |
| `Status` | Structured field from the live SpecStream no bedrifter lists dataset |
| `Source` | Structured field from the live SpecStream no bedrifter lists dataset |

## License

* CLI code: MIT License
* 50 row open sample CSV: CC BY 4.0 (attribution to SpecStream at https://specstream.ai/data/no-bedrifter-lists)
