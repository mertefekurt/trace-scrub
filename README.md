# trace-scrub

Removes personal data and secrets from LLM traces, prompts, and logs before you share them.

## Install

Requires Python 3.10 or newer.

```bash
git clone https://github.com/mertefekurt/trace-scrub.git
cd trace-scrub
python -m pip install .
```

## Example

```bash
trace-scrub examples/chat-trace.jsonl
```

```text
{"id": "req_001", "messages": [{"role": "user", "content": "My email is [REDACTED:email] and my card is [REDACTED:credit_card]."}], "metadata": {"ip": "[REDACTED:ipv4]"}}
{"id": "req_002", "api_key": "[REDACTED:sensitive_key]", "messages": [{"role": "tool", "content": "called billing lookup for [REDACTED:phone]"}]}
Sensitive values redacted:
- credit_card: 1 match(es) at $[1].messages[0].content
- email: 1 match(es) at $[1].messages[0].content
- ipv4: 1 match(es) at $[1].metadata.ip
- phone: 1 match(es) at $[2].messages[0].content
- sensitive_key: 1 match(es) at $[2].api_key
```

## Details

- `-o FILE` writes the cleaned content and `--report FILE` writes the findings.
- `--keep-last N` keeps the final characters of a value, which helps when matching records.
- `--fail-on-findings` exits with `2` when anything sensitive was found.
- Detection is pattern based and can miss values. Check the output before publishing it.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
```

## License

[MIT](LICENSE)
