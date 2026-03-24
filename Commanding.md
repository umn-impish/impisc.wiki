# How we are handling commands

## The golden rule
Our approach to commanding is simple: send strings to be executed in the shell.
**It is important that only a single command is issued at a given time.**
This means one **shall not** execute more than one command by separating them by a semicolon `;` or the conditional `&&` and `||` operators.

## (Un)locking
All commands received by IMPISH are sent to `command_router`, which handles the logic for the incoming strings.
We have a locking system that controls when `unsafe` (defined below) commands can be executed; this is to prevent accidentally doing something dangerous and to make the user think about their actions when issuing the command.
If an `unsafe` command is issued while the system is locked, it is ignored.
Two "pseudo-commands" are defined that interface with the locking system:
* `unlock`: allows execution of a single `unsafe` command during a specified timeout window. The system re-locks after a the unsafe command is executed or the timeout expires.
* `lock`: locks the execution of `unsafe` commands after issuing `unlock`.

They are pseudo-commands in the sense that they aren't actually executed in the shell and are handled only within the `command_router`.

## Command classes
We have defined three "classes" of commands:
* `special`: commands that are sent to IMPISH and bypass `command-executor`; they are executed with `sudo`. A very limited number of commands are in this class and are intended to reset/refresh the system in case something goes wrong. They are explicitly defined in the `command_router` process.
* `safe`: commands that are sent to `command-executor` without needing a prior `unlock` command. Currently all scripts in `/usr/local/bin` (consisting of scripts defined in [`impisc/scripts`](https://github.com/umn-impish/impisc/tree/main/scripts)) are considered safe.
* `unsafe`: commands that are not explicitly defined in either of the other two classes. The execution of these commands requires an `unlock` command to be sent separately preceding one of these commands.


# Commanding during development

## `scommand`
StarSpec sent us their suite of tools designed to emulate communications (telemetry and commanding) during flight: `flightsim`.
A GUI tool called `scommand` is included in this package.
Their README explains the details of how to configure the various config files to work with their system.
However, we don't need to worry about most of it since we are only sending strings to be executed in the shell.

## `tcommand`
