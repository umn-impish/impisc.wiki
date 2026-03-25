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

## `tcommand`
This is our dead-simple, custom tool meant as a substitute for `scommand`, mainly for convenience purposes.
It is a command-line interface (CLI) tool that allows one to send commands to IMPISH with keyboard input without having to setup and use `scommand` from the ground station.
Currently, it must be ran on IMPISH, so it forgoes the `flightsim` interface.
To use it, simply type each command into the terminal and hit "Enter" to send it to IMPISH.


# Commanding during flight

Currently, it's unclear exactly how we're going to send our commands to StarSpec, but we will update this page once we have more info.
Considering `flightsim` is supposed to emulate flight systems, it shouldn't be too different from what we are doing during development.