# LLM Latency Compare

[Português](README.pt-BR.md) · [Contributing](CONTRIBUTING.md)

Detect latency regressions when you change an LLM configuration. Compare the same recorded requests before and after a change. The tool runs offline with Python 3.11 or newer and requires only a pair of CSV files.

```sh
python3 -m llm_latency_compare examples/baseline.csv examples/candidate.csv \
  --max-p95-regression-ms 30 --max-error-increase-pp 10
```

Use UTF-8 CSV with `request_id,status,duration_ms,ttft_ms`. Every ID must appear exactly once in both files. Status is `ok` or `error`, and timings are finite nonnegative milliseconds. Leave `ttft_ms` blank for failures or when no streaming measurement was captured. Use the same workload and measurement protocol in both runs.

The latency report uses nearest-rank p50 and p95 on pairs that succeeded in both runs. Time to first token uses only pairs with that value measured twice. All attempts count toward the error-rate change in percentage points. The sample shows a p95 increase of 60 ms and one additional error. Both gates fail. Results omit request IDs and model output. [OpenTelemetry GenAI observability](https://opentelemetry.io/blog/2026/genai-observability/)

Exit status is `0` for a completed check with passing or absent gates, `1` for a gate failure, and `2` for invalid input. A requested p95 gate fails when no paired successes are available. `python -m pip install .` installs the `llm-latency-compare` command.

The report counts requests that went from success to failure (`newly_failed_requests`) and from failure to success (`recovered_requests`). The net error rate can stay flat when one request recovers and another starts failing. Use `--max-newly-failed-requests 0` to fail the check when any previously successful request starts failing.

## When successful requests have missing TTFT

```sh
python3 -m llm_latency_compare examples/missing-ttft/baseline.csv examples/missing-ttft/candidate.csv
```

All three synthetic requests succeeded twice, so `paired_successes` is `3`. Only `a` has a time to first token in both files. The baseline is missing it for `b`, and the candidate for `c`. The tool matches by ID, not row order, and never treats a blank as zero.

Expect `paired_ttft: 1`: TTFT p95 falls from 30 to 25 ms even as duration p95 rises from 300 to 330 ms. The command exits `0` because no gates were requested.
