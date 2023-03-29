# Install

Install it with the following command:

    go install github.com/techygrrrl/timerrr@latest

Or a specific version:

    go install github.com/techygrrrl/timerrr@0.1.2

You can see [all available versions here](https://github.com/techygrrrl/timerrr/releases).

# Update to a new version

To update to a new version of timerrr, [uninstall](https://github.com/techygrrrl/timerrr/wiki/Uninstalling-timerrr) the current version and reinstall a new version.


# Usage

```text
timerrr help
Usage:
  timerrr [flags]
  timerrr [command]

Available Commands:
  add         Add a new timer
  help        Help about any command
  start       Start a timerrr!

Flags:
  -h, --help   help for timerrr

Use "timerrr [command] --help" for more information about a command.
```

## timerrr

The root command `timerrr` will display a table view. This is to choose a timer that has already been made. To create a new one, see [add](#timerrr-add).

<img width="700" alt="image" src="https://user-images.githubusercontent.com/88961088/228444421-4e00a984-7a54-45a2-8997-3042a67292d5.png">


## timerrr add

Add a timer with `timerrr add`. 

```text
timerrr add --help
Add a new timer

Usage:
  timerrr add [flags]

Flags:
  -h, --help   help for add
```

<img width="700" alt="image" src="https://user-images.githubusercontent.com/88961088/228443570-ba2195bf-d064-4c89-843c-c3abaca29fc4.png">


## timerrr start

The `start` command is for starting a one-off timerrr without saving it.

```text
timerrr start --help
You can start a timer with the flag -d 2m30s to start a timer for 2 minutes and 30 seconds. Add options --name and --say to name your timerrr and speak a message aloud with TTS.

If both are omitted, a 30 second timer will be started.

Usage:
  timerrr start [flags]

Flags:
  -d, --duration duration   Duration to run the timer (default 30s)
  -h, --help                help for start
  -n, --name string         Message to speak after completed (default "My Timerrr")
      --say string          Message to speak after completed
```

<img width="700" alt="image" src="https://user-images.githubusercontent.com/88961088/228444692-244edcee-5c07-4af4-8122-a59336fd379b.png">




