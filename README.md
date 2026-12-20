# SafeSlice CI Log Slicer (GitHub Action)

Automatically slices failing 50k–200k+ token CI, pytest, cargo, jest, or compiler logs down to the verbatim root-cause traceback and writes it to your GitHub Job Summary — using [SafeSlice](https://vitalfew.dev) (`$0.01 / 1M input tokens`).

## Usage

```yaml
- name: Run tests
  id: tests
  continue-on-error: true
  run: pytest -vv 2>&1 | tee ci.log

- name: Slice failing CI log with SafeSlice
  if: steps.tests.outcome == 'failure'
  uses: riceharvest/safeslice-ci-log-action@v1
  with:
    api_key: ${{ secrets.SAFESLICE_API_KEY }}
    log_file: ci.log
    hint: "pytest failure assertion traceback"
    max_tokens: "1200"
```

## Privacy
SafeSlice retains zero log payloads on disk or in logs (`https://vitalfew.dev/privacy`).
