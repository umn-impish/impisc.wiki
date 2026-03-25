# How we are handling commands

## The golden rule
Our approach to commanding is simple: send strings to be executed in the shell.
**It is important that only a single command is issued at a given time.**
This means one **shall not** execute more than one command by separating them by a semicolon `;` or the conditional `&&` and `||` operators.

## (Un)locking
All commands received by IMPISH are sent to `command_router`, which handles the logic for the incoming strings.
We have a locking system that controls when `unsafe` (defined below) commands can be executed; this is to prevent accidentally doing something dangerous and to make the user think about their actions before issuing a command.
If an `unsafe` command is issued while the system is locked, it is ignored.

Two "pseudo-commands" are defined that interface with the locking system:
* `unlock`: allows execution of a single `unsafe` command within a specified timeout window. The system re-locks either after the unsafe command is executed or the timeout expires.
* `lock`: locks the execution of `unsafe` commands after issuing `unlock`. It does nothing if the system is already locked.

They are pseudo-commands in the sense that they aren't actually executed in the shell and are handled only within `command_router`.
The timeout is defined as an environment variable in `impisc/services/variables.env` by `COMMAND_UNLOCK_TIMEOUT`.
We will probably need to tweak the value once we get more information from StarSpec about network latency.

## Command classes
We have defined three "classes" of commands:
* `special`: commands that are sent to IMPISH and bypass `command-executor`; they are executed with `sudo`. A very limited number of commands are in this class and are intended to reset/refresh the system in case something goes wrong. They are explicitly defined in the `command_router` process.
* `safe`: commands that are sent to `command-executor` without needing a prior `unlock` command. Currently all scripts in `/usr/local/bin` (consisting of scripts defined in [`impisc/scripts`](https://github.com/umn-impish/impisc/tree/main/scripts)) are considered safe.
* `unsafe`: commands that are not explicitly defined in either of the other two classes. The execution of these commands requires an `unlock` command to be sent separately preceding one of these commands.


# Commanding during development

## `scommand`
StarSpec sent us their suite of tools designed to emulate communications (telemetry and commanding) during flight: `flightsim`.
For handling data transfer between the ground station and IMPISH, an instance of `flightsim` is always running on the ground station.

A GUI tool called `scommand` is included in this suite.
Their README explains the details of how to configure the various config files to work with their system.
However, we don't need to worry about most of their config system since we are only sending strings to be executed in the shell.
`scommand` runs on the ground station and operates by sending commands through `flightsim`.

### How to use:
Note: you must be **physically at the ground station computer** in the lab to use `scommand`, and all following instructions are to be performed on the ground station.
1. Open a terminal
2. Ensure that `flightsim.service` is running by executing `sudo systemctl start flightsim.service`
3. Navigate to `/home/impish/fsim/bin/`
4. Start `scommand` by executing `./scommand`, and the GUI should pop up
5. Verify the connection to IMPISH is open by examining the status at the bottom of the window
  - If the "Destination" is "Down" then `command_router` is not running on IMPISH. Logon to IMPISH and try running `sudo systemctl restart command-router.service` in attempt to make it work.
6. In the left side bar, click `gencmd`
7. Near the top middle, click the radio button next to `impish:gencmd`, and a text box should appear below it
8. Type whatever command you want to send to IMPISH in the text box, then click "Send Command" at the bottom right to send it
9. You can use Grafana to monitor responses from IMPISH

### How `flightsim` and `scommand` are configured
You can read the `flightsim` README for detail, but this section briefly documents how we have configured it to work with IMPISH.
There are three files that define the commanding configuration in `flightsim` (they all live in `/home/impish/fsim/config/cmd/`):
* `FLIGHTSIM.exp`: this file defines the experiments to interface with `flightsim`; for our purposes, it tells `flightsim` what file to read the command definitions from (`impish.rcf`).
* `FLIGHTSIM.routes`: this file defines the IP, port, and command "type" (string or packet; we're using strings). The IP is the IMPISH network IP and the port is the port the `command-router` TCP socket is listening on.
* `impish.rcf`: this file had to be created and defines the IMPISH commanding scheme within `scommand`.

We have two groups defined:
* `special`: we explicitly defined our special commands (explained above) so that StarSpec can easily send any of them without needing to contact us first; e.g. if they need to shutdown IMPISH for whatever reason, they can do so safely by issuing the command rather than abruptly cutting power.
* `arbcmd`: this defines a text box for sending arbitrary commands to IMPISH.

## `tcommand`
This is our dead-simple, custom tool meant as a substitute for `scommand`, mainly for convenience purposes.
It is a command-line interface (CLI) tool that allows one to send commands to IMPISH with keyboard input without having to setup and use `scommand` from the ground station.
Currently, it must be ran on IMPISH, so it forgoes the `flightsim` interface.

### How to use:
Simply type each command into the terminal and hit "Enter" to send it to IMPISH.


# Commanding during flight

Currently, it's unclear exactly how we're going to send our commands to StarSpec, but we will update this page once we have more info.
Considering `flightsim` is supposed to emulate flight systems, it shouldn't be too different from what we are doing during development.