# jacketcheck

**Tells Purdue students what to wear for the walk to and from each class.** A Bash script that checks the forecast for when every class starts and ends.

[![Video walkthrough](https://img.youtube.com/vi/4VNcy_VWJKs/hqdefault.jpg)](https://youtu.be/4VNcy_VWJKs)

```
CLASS        START  END    TEMP   RAIN   CONDITIONS                               BRING
CS18000      16:30  17:20  41F    18%    Slight Chance Light Rain (walk back)     jacket
```

**One forecast request covers a whole day of walks:** up to 8 on my own schedule.

## How it works

1. Reads your classes from `schedule.txt` and keeps the ones that meet today.
2. Gets the hourly forecast from the National Weather Service API.
3. Compares the walk there with the walk back and plans for the worse one.
4. Recommends a jacket, an umbrella or light clothes.

![System diagram](docs/diagram.drawio.png)

**Stack:** Bash, curl, jq, National Weather Service API

## Run it

You need [jq](https://jqlang.org/): `winget install jqlang.jq`, `sudo apt install jq` or `brew install jq`. On Windows, use Git Bash.

```bash
git clone https://github.com/yuvraj-del/jacketcheck
cd jacketcheck
bash jacketcheck.sh
```

Put your own classes in `schedule.txt`, one per line, as `DAYS,CLASS,START,END`. Days are M T W R F, and times are 24-hour:

```
MWF,CS18000,16:30,17:20
```

The forecast is for West Lafayette. To use it elsewhere, change `URL` at the top of the script.

## Next

- Run every morning with cron
- A `--tomorrow` flag
