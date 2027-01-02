# JSON report fields (schema 1)

`lothscan --format json` writes one JSON object. The same data feeds the text
and HTML reports. `demo-report.json` is the checked-in output of the offline
demo (`python3 -m lothscan --demo --format json`).

## Top-level fields

| Field | Meaning |
| --- | --- |
| `schema` | Report format version. Currently `1`. |
| `tool` | Always `LOTHSCAN`. |
| `url` | The checked URL, or `https://example.invalid/` for the offline demo. |
| `http_status` | Final HTTP status code of the single response. |
| `redirects` | Number of same-host redirects followed (at most three). |
| `final_response_header_ms` | Milliseconds until the final response headers arrived. |
| `final_response_elapsed_ms` | Milliseconds for the bounded body read. |
| `body_bytes_read` | Bytes read from the body (at most 1 MiB plus one detection byte). |
| `body_truncated` | `true` when the body exceeded the reading limit and was cut. |
| `counts` | Totals for `pass`, `review` and `unknown` checks. |
| `checks` | List of observations. |
| `limitations` | Short statement of what one bounded response can and cannot show. |
| `demo` | `true` for the offline demo fixture, `false` for a live scan. |

Timing fields measure one request on the machine that ran the scan. They are
observations, not a benchmark or a service-level measurement. OS DNS work and
protocol header reads can take longer than the configured socket timeout.

## Checks and states

Each entry in `checks` has `category`, `check`, `state` and `detail`.

- `pass` means the observed signal met the rule. For example, a security header
  is present or one H1 was found. It does not prove the policy is strong.
- `review` means a person should look at it. For example, a header is missing
  or an image lacks an `alt` attribute.
- `unknown` means the check could not be evaluated, for example because the
  response was compressed, incomplete or not HTML.

The demo report has `14 pass`, `3 review` and `0 unknown`. Counts add up to the
length of `checks`. Header presence is not a certificate of policy quality,
and these observations are not a security audit, WCAG certification, search
ranking score or production monitor.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | A report was produced. |
| `1` | The request failed, the URL was rejected by the transport guards, or the report file could not be written. |
| `2` | A report was produced and `--fail-on-review` was set while `counts.review` is greater than zero. |

Invalid command-line arguments exit with argparse's usage code (`2`) before a
scan starts.

## Offline check

Run from the checkout root (Python 3.10+):

```sh
python3 -m unittest discover -s tests
python3 -m lothscan --demo --format json
```

The checked-in `demo-report.json` is the output of the offline demo command.
LOTHSCAN refuses to overwrite an existing output file, so remove the old file
or use `--output` with a new name to write another copy.

Results on Linux, Python 3.12: 31 tests passed, and the demo printed
`14 pass / 3 review / 0 unknown` with `HTTP 200 | headers 42.0 ms | 234 B`.
Opening the HTML report in a browser was not tested.
