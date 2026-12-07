# Getting Help

## The Manual (`man` Pages)

Linux includes manual pages that document commands, tools, configuration files, and system functions.

```bash
man command
```

For example:

```bash
man ls
```

The `man` command opens the manual page for `ls`.

### Reading the Synopsis

The `SYNOPSIS` section near the top of a manual page shows the command's general usage:

```text
command [options] [arguments]
```

Brackets indicate optional parts:

- `[options]` - options are optional.
- `[arguments]` - arguments are optional.
- Repeated brackets, such as `[file...]`, indicate that multiple values may be provided.

Literal text without brackets is required.

For example, view the `ls` manual and read its `SYNOPSIS`:

```bash
man ls
```

```text
ls [OPTION]... [FILE]...
```

- `ls` is required; it is the command to run.
- `[OPTION]...` means zero or more options may be supplied.
- `[FILE]...` means zero or more files or directories may be supplied.
- `...` means the preceding item may be repeated.
- Square brackets mean the enclosed item is optional.

You can therefore run `ls` alone, add one or more options, or specify files and directories:

```bash
ls
ls -l
ls -l /usr/bin
ls file1.txt file2.txt
```

Example of another synopsis:

```text
grep [OPTION]... PATTERN [FILE]...
```

- `[OPTION]...` means options may appear before or, when supported, elsewhere around the arguments.
- `PATTERN` is required without brackets.
- `[FILE]...` means files are optional; no file argument commonly causes `grep` to read standard input.

```bash
grep -i "linux" readme.txt
```

### Interpreting Common Notation

- `[item]` - optional item.
- `item...` - one or more repetitions of the item.
- `[item]...` - zero or more repetitions of the item.
- `|` - alternative choices.
- `-h, --help` - `-h` and `--help` are alternative names for the same option.
- `-n NUMBER` or `--lines=NUMBER` - the option requires a value.
- `{a,b,c}` - choose one of the listed values.
- `--` - end of options; following arguments are treated as values rather than options.

Some manual pages use angle brackets for placeholder values:

```text
--color[=WHEN]
```

- `COLOR` or `WHEN` represents a value you replace with a real value.
- Brackets around `=WHEN` mean that the `=WHEN` portion is optional.

The `DESCRIPTION` section explains what the command and options do. The `OPTIONS` section lists options individually, and often includes default behavior and accepted values.

### Navigating a Manual Page

- `q` quits the manual.
- Arrow keys or `Page Up` / `Page Down` scroll through the page.
- `/pattern` searches forward for a pattern.
- `n` goes to the next search result.
- `N` goes to the previous search result.

### Manual Page Sections

Manual pages are grouped into numbered sections:

| Section | Contents |
| --- | --- |
| 1 | User commands |
| 2 | System calls |
| 3 | Library calls |
| 4 | Special files |
| 5 | File formats and configuration files |
| 6 | Games |
| 7 | Miscellaneous |
| 8 | System administration commands |

Open a specific section:

```bash
man 1 ls
```

This opens the section 1 manual page for `ls`.

### Other Help Options

Many commands provide a shorter built-in help page:

```bash
command --help
```

For example:

```bash
ls --help
```

Search manual page descriptions:

```bash
man -k keyword
apropos keyword
```

Show a one-line manual description:

```bash
whatis ls
```

## Types of Commands

Linux commands are different kinds of instructions that the shell can execute.

### Shell Built-ins

Built-in commands are implemented directly in the shell.

```bash
type cd
```

The shell executes `cd` without starting a separate external program.

Examples include `cd`, `pwd`, `echo`, `alias`, and `export`.

### External/Executable Files

External commands are programs stored on disk. The shell searches for them using the `PATH` environment variable.

```bash
type ls
which ls
```

The shell normally executes the first matching executable it finds in `PATH`.

Examples include `ls`, `grep`, `mkdir`, and `curl`.

### Aliases

An alias is a user-defined replacement for another command.

```bash
alias ll='ls -l'
type ll
ll
```

The shell expands `ll` to `ls -l` before executing it.

Aliases can be removed with:

```bash
unalias ll
```

### Shell Functions

A shell function is a named sequence of shell commands.

```bash
greet() {
  echo "Hello, $1"
}

greet Andy
type greet
```

Functions can use arguments, variables, and control flow.

### Shell Reserved Words

Reserved words have special meaning to the shell.

Examples include `if`, `then`, `for`, `while`, `case`, and `do`.

```bash
type for
```

## `type` Command

`type` identifies how the shell will interpret a command name.

```bash
type ls
type cd
type echo
```

It can also identify an alias or function:

```bash
type ll
type greet
```

Show all matching definitions:

```bash
type -a ls
```

This is useful when both an alias and an executable exist for the same name.

To execute the external command directly:

```bash
/bin/ls
```

## `which` Command

`which` shows the path to an executable command.

```bash
which ls
which grep
```

Show all matching executables in `PATH`:

```bash
which -a ls
```

`which` only reports executable files found through `PATH`. It generally does not identify built-ins, aliases, shell functions, or reserved words.

Use `type` when you need to identify the command type itself. Use `which` when you need the executable's file location.

## `who` and `whoami`

`who` shows users who are currently logged into the system.

```bash
who
```

The output may include:

- Username
- Terminal or login session
- Login date and time
- Remote host or source, when applicable

`whoami` prints the username associated with the current effective session.

```bash
whoami
```

Use `whoami` when you want to verify which user account is currently running commands.