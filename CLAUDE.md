# Synopso developer guide

Use [README.md](README.md) for setup, credentials, scheduling and known failure modes.
For an offline check, run the PDF parser directly as shown in the README.
Both `--test` and a normal run send real messages and use model credentials.

## Change points

- Run the CLI with `python -m core.main`. Its `summarize_batch()` function
  schedules five summaries at a time, then the main loop sends them in order.
- `core/fetch_papers.py` returns a list of `core.models.Paper` instances with
  `filepath_local` populated. Check HTTP status, timeouts and handling of
  malformed HTML before adding another source.
- `core/parsers/pdf_parser.py` extracts text with pypdf.
- `core/summarizers/summarize.py` owns the LiteLLM Router and Tenacity retry
  policy. Edit the prompt in `core/templates/summarize_paper.py`.
- `core/share/telegram.py` owns Telegram delivery. Add new channels alongside
  it and wire them into the orchestration in `core/main.py`.

Use `uv add <package>` for runtime dependencies and `uv add --dev <package>`
for development tools. Keep credentials out of source control.
