# The Funniest Excuse for Skipping a Meeting

![make.fun competition](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334.svg)
![make.fun rank](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/Fawulana/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334-entry/rank.svg)
![make.fun reward](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/Fawulana/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334-entry/reward.svg)

A one-line entry for the [make.fun competition](https://make.fun/competitions/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334): the funniest excuse for skipping a meeting.

## What it does

`main.py` is a deterministic, offline, standard-library-only Python program. It writes exactly one line — the excuse — to `/output/entry.txt`, with no trailing newline. If the output filesystem is read-only, it still exits 0.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

For local testing, set `OUTPUT_DIR` to write `entry.txt` somewhere else:

```sh
OUTPUT_DIR=/tmp/out python3 main.py
```
