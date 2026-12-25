# Operator manual: DATATYPE.wireless.PDF

## Purpose

The worker reads a SoundBase PDF frequency report. It rebuilds the table from the glyph positions on each page. It returns one record for each frequency row.

The worker has no screen of its own. It takes jobs from the message bus and answers on the message bus. The panel that shows the table is in the Data Migration tab of APK.audio.

![Output of read-only commands in this repository](../📸Shots/DATATYPE.wireless.PDF-output.png)

Figure 1. Real output of read-only commands run in this repository: the configuration, the files and the Python edge tests.

## Before you start

- You need a SoundBase PDF frequency report.
- The file must be 16 MiB or smaller.
- The broker and the worker containers must run.
- Use the original PDF from SoundBase. A scanned image has no text to read.

## Start the worker

1. Set the variable `APK_DEPS_TOKEN` for the image build.
2. Run `docker compose -f PODS/POD.workers/Docker/docker-compose.yml up -d --build wireless-pdf` from the APK.audio root.
3. Check that the container `Worker-WIRELESS_PDF` is healthy.

The worker opens no network port. Its only door is the bus.

## Import a file in the panel

1. Open the Data Migration tab.
2. Open the frame for this format.
3. Press the button **LOOK FOR SOUNDBASE FILE (.csv / .pdf)...**.
4. Select the file.
5. Wait for the table to fill.

The browser reads the file and sends its content as a job. The panel sends no file path. The table shows these columns: name, group, model, band, frequency_mhz, spacing.

## How the worker finds the table

1. It takes each glyph with its page and position.
2. It joins glyphs into lines and words.
3. A header row with `Frequency` and one more column name opens a section.
4. The heading above the header gives the group name.
5. Each frequency starts one row. Nearby words join the row.

## Import a file from the bus

1. Subscribe to `APK.audio/System/Protocols/wireless_pdf/incoming/result`.
2. Build a job with a `job_id`, a `filename` and either `text` or `content_b64`.
3. Publish the job to `APK.audio/System/Protocols/wireless_pdf/outgoing/job`. Do not set the retain flag.
4. Wait for the answer with the same `job_id`.
5. Read `ok` first. When `ok` is false, read `error`.

The answer is not retained. A client that subscribes late does not get it.

## See the imported carriers

The worker keeps the carriers of each imported file until you import a file with the same name again. It also keeps them until it restarts. Each carrier appears on the bus under `APK.audio/System/Protocols/wireless_pdf/Device/`. A carrier has the status `discovered`. That means that a plan names it. It does not mean that a transmitter answered.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| No answer arrives. | The worker container is not running, or the broker is down. | Start the broker and the worker. |
| The answer says the job has no job_id. | The job has no `job_id` string. | Add a `job_id`. |
| The answer says the job carries neither text nor content_b64. | The file content is missing. | Add the content. |
| The answer says the file is too large. | The file is larger than 16 MiB. | Split the file. |
| `status` is `empty`. | No row has a usable frequency. | Check the file and `skipped_rows`. |
| A second job gets a busy answer. | One job runs at a time. | Send it again later. |
| The answer says the file is not a PDF. | The bytes do not start with `%PDF-`. | Send the PDF file itself. |
| The answer says there is no header row. | The PDF is not a SoundBase frequency report. | Export the frequency report from SoundBase. |
| The answer says the PDF is encrypted. | The file has a password. | Save an unprotected copy. |
| The answer says text extraction failed. | The extractor stopped on this file. | Export the report again. |

## Limits

- Usable frequencies are above 100 MHz and below 3000 MHz.
- The parser follows the layout of one SoundBase report only.
- The `name` and `preset` columns are empty in that report. Their reading is not yet seen with data.
- The worker cannot read text from a scanned image.
