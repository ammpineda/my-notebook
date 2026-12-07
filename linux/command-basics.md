# Linux Command Basics

## Command Arguments

An argument is a value passed to a command.

```bash
echo hello world
```

- `echo` is the command.
- `hello` and `world` are arguments.

Arguments can include files, directories, text, numbers, or patterns.

```bash
ls /usr/bin
cat readme.md
mkdir projects
```

If an argument contains spaces, wrap it in quotes:

```bash
mkdir "my projects"
```

## Command Options

Options modify how a command behaves. They usually start with `-` or `--`.

### Short options

Short options use a single dash.

```bash
ls -l
ls -a
ls -lah
```

- `-l` shows a detailed, long listing.
- `-a` includes hidden files.
- `-h` displays human-readable file sizes.

Short options can usually be combined, as in `-lah`.

### Long options

Long options use two dashes.

```bash
ls --long
ls --all
ls --human-readable
```

### Option syntax

The general command structure is:

```text
command [options] [arguments]
```

Examples:

```bash
ls -l /usr/bin
grep -i "linux" readme.txt
```

Some options require values:

```bash
grep -n "main" app.js
head -n 5 readme.md
```

- `-n "main"` passes `main` as a search pattern.
- `-n 5` tells `head` to show five lines.

An option that uses `--` to separate it from arguments is treated differently by some commands:

```bash
grep -- "-hello" file.txt
```

Use `command --help` or `man command` to view a command's options.