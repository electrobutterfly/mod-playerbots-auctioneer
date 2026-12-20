![](icon.png)

# Running the baseline tool on Windows

This document covers the parts of the install that look different on Windows - mainly steps 5 to 7 of the main [README](README.md). Cloning, building and configuring the module (steps 1 to 4) are the same everywhere. The baseline tool itself does not care about the platform; what changes are the paths, and the fact that instead of a systemd timer or a cron job you schedule it with Task Scheduler.

One honest caveat up front: none of this was written on a Windows machine. The maintainer develops on Linux, so these instructions come from reading the tool's source and the AzerothCore Windows documentation, not from clicking through them. If something does not behave the way this document says, that is a bug in the document - please [open an Issue](https://github.com/electrobutterfly/mod-playerbots-auctioneer/issues) or start a [Discussion](https://github.com/electrobutterfly/mod-playerbots-auctioneer/discussions) and tell us what happened.

------

## 1. What you need

**MySQL** - you already have it, most likely. Compiling the core requires a MySQL installation (the worldserver links against its client library), and the official Windows build requirements have you add the MySQL `bin` folder - for example `C:\Program Files\MySQL\MySQL Server 8.4\bin` - to your system PATH. That folder is where `mysql.exe` lives, and it is the only thing the baseline tool needs from MySQL: the script shells out to the `mysql` client for all database work. Open a new command prompt and run `mysql --version` to confirm. If it is not found, add that bin folder to your PATH (System Properties → Environment Variables).

**Python** - the one thing the core build does not hand you. Compiling AzerothCore needs no Python, but the baseline tool does. If `python --version` fails in a new command prompt, install Python 3 from [python.org](https://www.python.org/downloads/windows/) and tick **"Add python.exe to PATH"** on the first screen of the installer. That is the whole story - the script is pure Python standard library, so there is no `pip install` step anywhere.

------

## 2. Configure the tool (step 5, Windows edition)

Copy `auctioneer.conf.example` to `auctioneer.conf` as usual and fill in the database credentials. The one change that matters on Windows is the `[paths]` section. Pick a folder the tool can own, and create it:

```bat
mkdir C:\auctioneer-baseline
```

Then set:

```ini
[paths]
work_dir = C:\auctioneer-baseline
log_file = C:\auctioneer-baseline\auctioneer.log
```

Do not leave the example's `/var/lib/auctioneer-baseline` in there. On Windows the script does not complain - it happily creates `C:\var\lib\auctioneer-baseline` (relative to whatever drive you happen to be on) and puts its files there, which is never what you want.

Backslashes are fine in the config file. Both entries should be absolute paths, for the same reason cron wants them on Linux: the working directory of a scheduled task is not something you want to guess.

We suggest keeping `auctioneer.conf` itself in that same folder (`C:\auctioneer-baseline\auctioneer.conf`), so everything the tool owns - config, downloads, logs - sits in one place, and `--config` can point at it from anywhere.

------

## 3. First run (step 6, Windows edition)

Create the tables, then run the pipeline once by hand. In **cmd.exe** this is straightforward:

```bat
cd C:\path\to\modules\mod-playerbots-auctioneer\auctioneer_baseline

python auctioneer.py schema > C:\auctioneer-baseline\schema.sql
mysql -u acore -p acore_characters -e "source C:/auctioneer-baseline/schema.sql"

python auctioneer.py run --config C:\auctioneer-baseline\auctioneer.conf
```

(The `schema` step is only needed if your install did not apply the tables automatically - same rule as on Linux.)

One PowerShell wrinkle: Windows PowerShell 5.1 re-encodes redirected text as UTF-16 on the way to a file, and the `mysql` client chokes on that. Either use cmd for the two lines above, or in PowerShell write `python auctioneer.py schema | Out-File -Encoding ascii C:\auctioneer-baseline\schema.sql`. PowerShell 7 does not have this problem.

The run takes 30-60 seconds. The worldserver does not need to be up for it - the tool only talks to MySQL - but if it is running, it picks up the new data at its next reload check. No restart needed.

------

## 4. Schedule the refresh (step 7, Windows edition)

The Windows counterpart of the systemd timer and the cron file is **Task Scheduler**. All three options below end up running the same `auctioneer.py run` command every 12 hours - at 03:00 and 15:00 with the times shown. Keep the 12-hour interval: the source mirror updates on roughly that cadence and rate-limits, so running more often is wasted bandwidth and can get your IP banned.

### Option A - import the bundled template

The module ships a ready-made task definition at `auctioneer_baseline/windows/auctioneer.xml`. Open it in a text editor first and fix the three `C:\path\to\...` placeholders: the folder holding `auctioneer.py` (it appears twice - once in the command, once as the working directory) and the file your `auctioneer.conf` lives in.

Then open Task Scheduler, click **Import Task...** on the right, and pick the file. The dialog offers a task name based on the file name; `AuctioneerBaseline` is a good one.

One setting worth checking in the task's **General** tab: the template defaults to "Run only when the user is logged on", which is fine for a desktop you leave logged in. For a server, choose **"Run whether user is logged on or not"** - it asks for your Windows password once. If the task then reports that it cannot find `python`, replace the bare `python` in the **Actions** tab with the full path to `python.exe` (a `where python` in a command prompt tells you where it is). Same idea if `mysql` comes up missing: that one is found through the PATH, so the fix is the one from step 1 - get MySQL's bin folder onto the system PATH.

### Option B - one command line

From an ordinary command prompt:

```bat
schtasks /create /tn "AuctioneerBaseline" /sc HOURLY /mo 12 /st 03:00 /tr "python C:\path\to\auctioneer_baseline\auctioneer.py run --config C:\auctioneer-baseline\auctioneer.conf"
```

That registers the task and it fires on the next 12-hour boundary. To try it without waiting: `schtasks /run /tn "AuctioneerBaseline"`. To remove it again: `schtasks /delete /tn "AuctioneerBaseline" /f`. If any of your paths contain spaces, they need escaped quotes inside the `/tr` value - or, simpler, keep the tool in a folder without spaces.

### Option C - click through the GUI

If you prefer dialogs: Task Scheduler → **Create Task...** (not "Basic Task"):

- **General:** name it `AuctioneerBaseline`; pick "Run whether user is logged on or not" if this is a server.
- **Triggers:** New... → begin the task *On a schedule* → Daily, starting at 03:00 → tick *Repeat task every* `12 hours` with a duration of `1 day` → OK.
- **Actions:** New... → *Start a program* → Program/script: `python` → Add arguments: `C:\path\to\auctioneer_baseline\auctioneer.py run --config C:\auctioneer-baseline\auctioneer.conf` → *Start in*: the `auctioneer_baseline` folder → OK.
- Press OK; it asks for your password if you chose "Run whether user is logged on or not".

Right-click the task and choose **Run** to test it immediately.

------

## 5. Checking it worked

The same checks as step 8 of the README, adapted:

- The task writes its own log - `C:\auctioneer-baseline\auctioneer.log` with the setup above - one timestamped line per step. After a manual **Run**, this is the first place to look. A successful run ends with `insert finished ok` and an `exit in ...s (command=run)` line; a failed step logs which one and why just above.
- The tables: the same SQL as step 8, in whatever database tool you use.
- The worldserver: `Select-String "auctioneer baseline" logs\Playerbots.log` instead of the `grep`.

------

## 6. A note on priority (optional)

The systemd unit runs the refresh at low priority (`nice -n 10`, idle I/O) so it does not compete with the worldserver. Task Scheduler is closer to that than you might think - tasks already run at "Below Normal" priority by default - so in practice there is usually nothing to do. If you want to be certain anyway, the simplest way is a tiny batch file that the task calls instead of python directly:

```bat
@echo off
start "" /low python C:\path\to\auctioneer_baseline\auctioneer.py run --config C:\auctioneer-baseline\auctioneer.conf
```

(`start /low` returns immediately, so the task itself finishes right away while the refresh keeps running in the background - that is expected.)

------

## Still stuck?

If something looks broken - and remember, this document has never met an actual Windows machine - [open an Issue](https://github.com/electrobutterfly/mod-playerbots-auctioneer/issues) and attach your `auctioneer.log`. If you are not sure whether it is broken or just unexpected, start a [Discussion](https://github.com/electrobutterfly/mod-playerbots-auctioneer/discussions) instead.
