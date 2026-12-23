# companies_presentation

A one-off Python script from 2024 that opens a list of company pages in headless Chrome, reads the presentation block of each page and asks GPT-4o for a new French presentation text from a prompt drawn at random.

## Input and output

Input:

- a semicolon-separated CSV with a `URL` column, one company page per row. The other columns are copied to the output.
- `prompts.txt`: 13 French prompts, one per line. Each company gets one at random.
- a text file with one HTTP proxy per line, its path in `PROXY_FILE_PATH`

Output: `company_info.json`, keyed by URL. Each entry holds the CSV row (`Informations clés`), the scraped text (`Texte de présentation existant`) and the generated HTML (`Texte généré`).

## Stack and requirements

- Python 3.9 or later, Google Chrome and a matching ChromeDriver
- openai, pandas, beautifulsoup4, selenium, fake-useragent, tqdm, python-dotenv, psutil (`requirements.txt`)
- `OPENAI_API_KEY` and `PROXY_FILE_PATH` (names in `.env.example`)

## Run

```bash
pip install -r requirements.txt
cp .env.example .env   # then fill in the two values
python src/generate_presentations.py companies.csv
```

The script stops and names the missing variables when one is not set. As committed it runs in test mode: 15 companies drawn at random. Call `main(path)` without `mode_test` for the whole file.

## Result

One JSON entry per company. The repository holds no sample: the company list and the output of the original run came from a private site and were removed.

## Limits

- The CSS selector of the presentation block matches one site's page template. Elsewhere the script sends "Présentation non disponible." to the model.
- Each page waits a fixed 15 seconds and starts a new Chrome. Between 1 and 5 workers run, set from CPU and memory load at start.
- The output is written once at the end. A crash loses the run.

## Licence

MIT, see `LICENSE`.
