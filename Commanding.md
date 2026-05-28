# How we are handling commands

## The golden rule
Our approach to commanding is simple: send strings to be executed in the shell.
**It is important that only a single command is issued at a given time.**
This means one **shall not** execute more than one command by separating them by a semicolon `;` or the conditional `&&` and `||` operators.

## (Un)locking
All commands received by IMPISH are sent to [`command_router`](https://github.com/umn-impish/impisc/blob/b90d06bee4fdee50d27fee13015393cca20d6a04/processes/command_router), which handles the logic for the incoming strings.
We have a locking system that controls when `unsafe` commands (defined below) can be executed; this is to prevent accidentally doing something dangerous and to make the user think about their actions before issuing a command.
If an `unsafe` command is issued while the system is locked, it is ignored.

Two "pseudo-commands" are defined that interface with the locking system:
* `unlock`: allows execution of a single `unsafe` command within a specified timeout window. The system re-locks either after the unsafe command is executed or the timeout expires.
* `lock`: locks the execution of `unsafe` commands after issuing `unlock`. It does nothing if the system is already locked.

They are pseudo-commands in the sense that they aren't actually executed in the shell and are handled only within `command_router`.
The timeout is the environment variable `COMMAND_UNLOCK_TIMEOUT` defined in [`impisc/services/variables.env`](https://github.com/umn-impish/impisc/blob/b90d06bee4fdee50d27fee13015393cca20d6a04/services/variables.env).

## Command classes
We have defined three "classes" of commands:
* `special`: commands that are sent to IMPISH and bypass `command-executor`; they are executed with `sudo`. A very limited number of commands are in this class and are intended to reset/refresh the system in case something goes wrong. They are explicitly defined in the `command_router` process.
* `safe`: commands that are sent to `command-executor` *without* needing a prior `unlock` command. Currently all scripts in `/usr/local/bin` (consisting of scripts defined in [`impisc/scripts`](https://github.com/umn-impish/impisc/tree/main/scripts)) are considered safe.
* `unsafe`: commands that are not explicitly defined in either of the other two classes. The execution of these commands requires an `unlock` command to be sent **separately** preceding one of these commands.


# Issuing commands

Commands will be sent to IMPISH using a Grafana dashboard hosted on the ground station.
The following is a screenshot of the textbox that allows someone to input commands with `power_status` as an example command:

![Commander textbox](commander.png)

An SSH tunnel between the ground station and IMPISH allows the two to communicate.
Every command received by IMPISH will result in a [`CommandResponsePacket`](https://github.com/umn-impish/impisc/blob/b90d06bee4fdee50d27fee13015393cca20d6a04/impisc/packets.py#L111C7-L111C28) sent from IMPISH to the endpoint (the ground station).
The responses received by the ground station are put into a database for later viewing.
A preview of the unparsed command responses are displayed on the Grafana dashboard.
Below is an example showing the response on the dashboard from the `power_status` command.
In this case, the command executed successfully (exit code 0), and the response only contained `stdout`:

![Command response](command-response.png)

It is worth noting that `power_status` is a safe command.
For an unsafe command, `unlock` would need to be sent first as a separate standalone command, with the unsafe command sent afterwards.

# Reading command responses

We built a little tool that will parse and display the command responses: [`cmdrb`](https://github.com/umn-impish/impisc/blob/b90d06bee4fdee50d27fee13015393cca20d6a04/ground_station/scripts/cmdrb).
The command will parse the response into `stdout` and `stderr` to the best of its ability.
If the response is a multi-packet sequence, then it may not be possible to do so.

Each command response is assigned a unique ID.
If you want to parse the output for a specific ID, you can pass it as an argument to `cmdrb` (e.g. `cmdrb -i 1234` will parse and print the output for the response with ID `1234`).
Executing `cmdrb` with no arguments will tell it to parse the most recent command.

`cmdrb` also has the `-p` flag which will additionally print each packet individually and print each packet in ASCII as well as hex.
This is primarily intended for debugging purposes.

## Useful tips

`cmdrb` works well with standard bash tools:
- `watch -n 0.5 cmdrb` will monitor the most recent command and automatically update the terminal window every 0.5 seconds; useful for basic monitoring, but the downside is that you cannot scroll for long responses.
- `cmdrb | less` will produce a scrollable display; useful for long responses
