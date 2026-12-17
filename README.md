# Synopso

Turn the [Hugging Face daily papers page](https://huggingface.co/papers)
into a Telegram digest. Each post includes the paper's title, authors, a
five or six sentence summary and the arXiv link. The prompt asks the model
to stick to the paper. Check the original before relying on a summary.

## Try the PDF parser offline

Use Python 3.12+ and [uv](https://github.com/astral-sh/uv). From a fresh checkout run

```bash
git clone https://github.com/karanjakhar7/synopso.git
cd synopso
uv sync --locked
uv run python -c 'from core.parsers.pdf_parser import PDFParser; print(len(PDFParser().extract_text("test/test.pdf")))'
```

After installation, the last command parses [test/test.pdf](test/test.pdf)
and prints the character count. It needs no credentials and makes no provider calls.

## Send the first digest

**Both `--test` and the daily run send the extracted text to your configured
model and post to Telegram.** Start with a private test channel. The model
provider may charge for each paper.

1. Copy [.env.example](.env.example) to `.env` if you haven't already.
2. Set `MODEL` and the matching [LiteLLM provider credentials](https://docs.litellm.ai/docs/providers).
   The default is `openai/gpt-4o-mini` with `OPENAI_API_KEY`.
3. Create a bot with [BotFather](https://t.me/botfather), give it permission
   to post to the destination channel and set `TG_BOT_TOKEN` and `TG_CHANNEL_ID`.
4. Choose one command below. The CLI reads process environment variables.
   Pass `--env-file .env` to uv when using a local file.

| Command | Effect |
| --- | --- |
| `uv run --env-file .env python -m core.main --test` | Send one summary using the sample PDF and placeholder title, author and URL. |
| `uv run --env-file .env python -m core.main` | Fetch today's list, download PDFs to `papers/`, summarize and post each paper. |
| `uv run --env-file .env python -m core.main --cleanup` | Run the daily pipeline and delete the PDFs it processed after attempting delivery. |

## How a paper becomes a post

1. [fetch_papers.py](core/fetch_papers.py) reads article links from the daily
   page. Eight worker threads fetch arXiv metadata and PDFs.
2. [pdf_parser.py](core/parsers/pdf_parser.py) extracts text with pypdf.
   The [prompt](core/templates/summarize_paper.py) includes the whole text,
   so image-only or very long papers need special handling.
3. [main.py](core/main.py) schedules batches of five papers. The
   [summarizer](core/summarizers/summarize.py) uses a LiteLLM Router.
   `LLM_RPM` and `LLM_TPM` configure request and token limits when nonzero.
   `LLM_NUM_RETRIES` counts **total Tenacity attempts**, three by default.
   The wait between attempts grows exponentially, up to 60 seconds.
4. After all summaries finish, [telegram.py](core/share/telegram.py) sends
   Markdown messages sequentially. It logs Telegram errors and continues.

## Scheduling and recovery

The program runs once per invocation. For a daily 08:00 cron job, replace the
paths below and create `logs/` first. Use the scheduler's local timezone.

```cron
0 8 * * * cd /path/to/synopso && /path/to/uv run --env-file .env python -m core.main >> logs/synopso.log 2>&1
```

A fetch, parse or final summarization failure can stop the run before delivery.
Check logs and the channel before retrying. A successful process exit can still
include Telegram errors, and rerunning can send duplicate posts. Leave off
`--cleanup` when investigating missing posts.

## License

MIT
