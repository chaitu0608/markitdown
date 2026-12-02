# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **1,255 tests passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| test | FAIL | 362s | `cd packages/markitdown && python -m pytest tests -q -p no:cacheprovider 2>&1 \| tail -15` |

## What this means

The test suite ran 1,256 tests: 1,255 passed, 16 skipped. The 1 failure is speech transcription, which calls an online speech-recognition service.

## Output

<details><summary>test — FAIL</summary>

```text
tests/test_module_vectors.py::test_convert_local[test_vector2]
tests/test_module_vectors.py::test_convert_stream_with_hints[test_vector2]
tests/test_module_vectors.py::test_convert_stream_without_hints[test_vector2]
tests/test_module_vectors.py::test_convert_http_uri[test_vector2]
tests/test_module_vectors.py::test_convert_file_uri[test_vector2]
tests/test_module_vectors.py::test_convert_data_uri[test_vector2]
tests/test_xlsx.py::test_missing_dependencies_and_legacy_xls_stay_separate
tests/test_xlsx.py::test_missing_dependencies_and_legacy_xls_stay_separate
  ./packages/markitdown/src/markitdown/converters/_xlsx_converter.py:250: Pandas4Warning: The xlrd engine is deprecated and will be removed in a future version. Use the calamine engine instead, by setting engine='calamine'.
    sheets = pd.read_excel(file_stream, sheet_name=None, engine="xlrd")
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_module_misc.py::test_speech_transcription - AssertionError:...
1 failed, 1255 passed, 16 skipped, 8 warnings in 360.25s (0:06:00)
```

</details>


## Agent Stack guide check

Quick start run: `markitdown report.html -o report.md` and `MarkItDown().convert()` both produced the expected Markdown (headings, bold, table).
