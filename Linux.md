
# Basic Bash/Linux Tutorial

Bash is useful in bioinformatics because it helps us work with files, move between folders, and go through large amounts of data without having to do everything manually.

## The Shell

The shell lets us communicate with our computer by typing commands into the terminal. Bash stands for Bourne Again Shell.

The basic format of a command is:

`command [OPTIONS] arguments`

## Moving around

The `pwd` command tells you what directory you're currently in.

```
pwd
```

The `ls` command shows what files and folders are in your current directory.

```
ls
```

The `cd` command lets you move into another directory.

```
cd practice
```

**Tip:** If you ever get lost, just use `pwd` to check where you are.

## File management

### Creating directories and files

Use `mkdir` to make a new folder and `touch` to make an empty file.

```
mkdir practice
cd practice
touch data.txt
```

### Copying and moving files

Use `cp` to copy a file and `mv` to move or rename a file.

```
cp data.txt copy.txt
mv copy.txt results.txt
```

### Deleting files

Use `rm` to delete a file you no longer need.

```
rm results.txt
```

**Note:** Double-check what you're deleting because it won't normally go into the Trash.

## Viewing files

Sometimes files are too large to look through all at once. These commands can help:

- `cat` shows everything inside a file.
- `head` shows the first 10 lines.
- `tail` shows the last 10 lines.

```
cat data.txt
head data.txt
tail data.txt
```

## Basic data parsing

Data parsing helps us find specific information without having to look through an entire file ourselves.

The `grep` command searches for matching text in a file. For example, we can use it to find lines containing the word exon in an annotation file.

```
grep "exon" annotation.gff
```

The `wc` command can help us count things in a file. Adding `-l` counts the number of lines.

```
wc -l annotation.gff
```

## Getting help

If you forget what a command does or how to use it, you can look it up using `man`.

```
man grep
```

Press `q` when you're done reading.

## References

- BIOL 638/738, Fall 2026, Session 4 (September 8).
- [Brendel Group Handbook: Basic UNIX Shell Tutorial](https://github.com/BrendelGroup/bghandbook/blob/master/doc/02.2-Howto-UNIX.md)
