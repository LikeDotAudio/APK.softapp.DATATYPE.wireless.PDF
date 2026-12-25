# Contracts: DATATYPE.wireless.PDF

Each line gives the code that keeps the contract. Paths are relative to this repository.

## MQTT topics

| Topic | Direction | Retained | Payload | Kept by |
|---|---|---|---|---|
| `APK.audio/System/Protocols/wireless_pdf/outgoing/job` | subscribe | no | `{job_id, filename?, text? \| content_b64?}` | `SRC/src/lib.rs:6` |
| `APK.audio/System/Protocols/wireless_pdf/incoming/result` | publish | no | `{schema:1, job_id, tool, ok, result, error, elapsed_ms}` | `SRC/src/lib.rs:7` |
| `APK.audio/System/Protocols/wireless_pdf/incoming/api` | publish | yes | the worker's self description, written by `apk-plugin-runner` | `SRC/src/lib.rs:100` |
| `APK.audio/System/Protocols/wireless_pdf/Device/{key}/{leaf}` | publish | no | one topic per leaf, restated every `restate_s` | `SRC/src/carriers.rs:7` |
| `APK.audio/Discovery/wireless_pdf/{deviceId}` | publish | per runner | DiscoveryPresence, status `discovered` | `SRC/src/carriers.rs:8` |

The `text` field wins over `content_b64`. A job over `max_job_bytes`, or without a `job_id`, is answered with `ok: false`. The job reader is `read_file_job` in the wireless kernel (DATATYPE.wireless.CSV, `SRC/kernel/src/job.rs`). `tool` is `DATATYPE.wireless.PDF` (`SRC/src/lib.rs:37`).

## Result document

`result` is `{status, source_format: "Soundbase_PDF_Report", file_path, total_channels, skipped_rows, channels[]}`. Each entry is `{group, model, band, name, preset, spacing, frequency_mhz}`. The shape is pinned by the test `the_result_shape_is_pinned` (`SRC/src/lib.rs:217`).

## Carrier leaves and identity

Leaves: `name`, `device_class` (`Wireless Transmitter`), `frequency_mhz`, `channel`, `band`, `model`, `manufacturer`, `device`, `zone`, `group`, `source_file` (`SRC/src/carriers.rs:51`). A value the file does not carry is `-`. An empty `band` takes the ITU band of the frequency (`SRC/src/carriers.rs:141`).

`deviceId` is `wireless_pdf:plan:{fnv1a64(unit)}` (`SRC/src/carriers.rs:23`). The unit for this format is: file, group, model, band, name (`SRC/src/lib.rs:63`). An address is never an identity.

## Configuration, `SRC/config.ini` section `[wireless_pdf]`

| Key | Value shipped | Read by |
|---|---|---|
| `raise`, `enabled` | `compose`, `true` | `apk-plugin-runner` |
| `max_job_bytes` | 16777216 | `SRC/src/lib.rs:46` |
| `restate_s` | 30 | `SRC/src/carriers.rs:224` |
| `presence_protocols`, `presence_inactive_after_s` | `wireless_pdf`, 90 | runner presence tracker |

The file is compiled into the binary (`SRC/src/lib.rs:40`).

## Environment variables

| Variable | Default | Meaning | Kept by |
|---|---|---|---|
| `MQTT_HOST`, `MQTT_PORT` | `broker`, `1883` (from `APK_WORKER_MQTT_HOST`/`PORT`) | broker address | `Docker/docker-compose.yml:46` |
| `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD` | empty | broker sign-in | `Docker/docker-compose.yml:48` |
| `APK_NODE`, `APK_IMAGE_REV`, `APK_POD` | empty, `unstamped`, `POD.workers` | reported in `incoming/api` | `Docker/docker-compose.yml:55` |
| `APK_TELEMETRY_PORT` | 8226 | telemetry port; 0 turns it off | `SRC/agent.toml:20` |

## HTTP and container

| Item | Value | Kept by |
|---|---|---|
| `GET /status`, `GET /telemetry` | 127.0.0.1:8226 inside the container; not published | `SRC/agent.toml:21` |
| Health check | `apk-plugin-health` | `Docker/docker-compose.yml:60` |
| Container | `Worker-WIRELESS_PDF`, project `workers`, read-only root, all capabilities dropped | `Docker/docker-compose.yml:28` |

## Input format

| Rule | Kept by |
|---|---|
| A header row names `frequency` and another of `model`, `band`, `name`, `preset`, `spacing` | `SRC/importer/src/lib.rs:41` |
| Group heading ends with "(N frequencies)" | `SRC/importer/src/lib.rs:10` |
| A row is anchored on its frequency; words join within 1.5 font sizes | `SRC/importer/src/lib.rs:17` |
| Only words in the header font size are table words | `SRC/importer/src/lib.rs:21` |

## Library contracts

| Item | What it is | Where |
|---|---|---|
| `parse_soundbase_pdf(bytes, name)` | pure parser; `SOURCE_FORMAT` = `Soundbase_PDF_Report` | `SRC/importer/src/lib.rs:215` |
| `SoundbaseParseResult` | the same record as the CSV worker | `SRC/importer/src/lib.rs:38` |
| `IMPORT.file.PDF/Entry.py` | a declared stub: `STATUS = "stub"`, converters raise `NotImplementedError` | `IMPORT.file.PDF/Entry.py:43` |

## Outside standards and shared contracts

- MQTT, through the shared runner `apk-plugin-runner` and `apkaudio-contracts`, tag `sdk-v2.5` (`SRC/Cargo.toml:34`).
- MHz frequencies; ITU band names VHF and UHF for the carrier `band` leaf.

## Test path variable, manifest and check

| Item | Contract | Kept by |
|---|---|---|
| `APK_WIRELESS_IMPORT_DIR` | folder of `apk_wireless_import` for the Python tests, when it is not installed. Default: the sibling `DATATYPE.wireless.CSV/SRC/python` | `IMPORT.file.PDF/Tests/conftest.py:20` |
| `display.json` | `name` `Wireless PDF Datatype`, `category` `DATATYPE`, `tech` `rust`, `entry` `SRC/importer/src/lib.rs`, `requires` plugin `wireless_pdf` and service `broker` | `display.json` |
| `bash SRC/check.sh` | `cargo test --workspace --locked`, then the Python tests when pytest is installed | `SRC/check.sh` |

The worker also sends `APK.audio/System/Log/wireless_pdf/{level}` and retained `APK.audio/System/Problems/wireless_pdf/{key}` through `apk-plugin-runner`.

## Self-test, build and dependency contracts

| Item | Contract | Kept by |
|---|---|---|
| `APK.audio/System/Protocols/wireless_pdf/outgoing/selftest_run` | the runner answers it with the report of `self_test(depth)`. Checks, all of depth `Own`: `landing_spots_build`, `config_section_still_names_this_module`, `a_job_round_trips_through_the_parser` (the fixture PDF compiled in; expects 20 channels) | `SRC/src/self_test.rs` |
| Job packet limit | MQTT maximum packet = `max_job_bytes / 3 * 4 + 64 KiB` | `SRC/src/lib.rs`, `run_job_agent` |
| Health check timing | every 60 s (start 5 s, start period 20 s), timeout 5 s, 3 retries | `Docker/docker-compose.yml` |
| Networks | `default` = `workers`; `bus` = external `apk-audio_default` | `Docker/docker-compose.yml` |
| Image | `worker-wireless-pdf:local`; user `worker`, uid 10001 | `Docker/Dockerfile` |
| `APK_DEPS_TOKEN` | BuildKit secret `apk_deps_token`, used to fetch the pinned sibling repositories; never a build argument. Not used at run time | `Docker/docker-compose.yml:81`, `Docker/Dockerfile` |
| Pinned git sources | `apkaudio-wireless-kernel` at rev `235ab6df` of DATATYPE.wireless.CSV; `apkaudio-wireless-soundbase` at rev `4a7125d6` of DATATYPE.wireless.SOUNDbase (the record types); `pdf-extract` 0.7 | `SRC/Cargo.toml`, `SRC/importer/Cargo.toml` |

## Names in the source that are not contracts

The source holds these names. Each one is not a contract, for the reason given.

| Name | File and line | Why |
|---|---|---|
| `APK.audio/System/Protocols/wireless_test/Device/wireless_test_plan_` | `SRC/src/carriers.rs:257` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<token>/Device/{key}/{leaf}` |
| `APK.audio/System/Protocols/wireless_pdf/Device/wireless_pdf_plan_` | `SRC/src/lib.rs:246` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<token>/Device/{key}/{leaf}` |

## Audit coverage

Audit of 2026-12-24.

Read: `SRC/src/lib.rs` (code), `SRC/src/carriers.rs` (read once; the file is byte-identical in the five wireless repositories), `SRC/src/bin/apk-plugin-health.rs` (identical), `SRC/src/bin/apk-worker-*.rs`, `SRC/agent.toml`, `SRC/config.ini`, `SRC/check.sh`, `display.json`, `Docker/docker-compose.yml`, `Docker/Dockerfile`, `SRC/Cargo.toml`, `SRC/importer/src/lib.rs`, `SRC/importer/tests/fixture.rs`, `SRC/src/self_test.rs` (the first 45 lines), `IMPORT.file.PDF/Entry.py` (from line 18), `IMPORT.file.PDF/Tests/test_entry.py`, three lines of `SRC/importer/fixtures/SB PDF.csv`.

Not read line by line: the unit-test module of `SRC/src/lib.rs`, the rest of `SRC/src/self_test.rs`, the header of `Entry.py`, `Tests/conftest.py` (byte-identical to the IAS file, which was read), `requirements.txt` (identical to IAS), `README.md`, `.gitignore`. Not read: `SRC/Cargo.lock`, the two PDF files (binary).
