# Linux Text Processing

Linux commands can quickly inspect and summarize sequencing and text files.

## View Parts of a File

Use `head` and `tail` to view the beginning or end of a file.

```bash
head -n 10 samples.txt
tail -n 10 samples.txt
```

## Count Lines, Words, and Characters

Use `wc` to count information in a file.

```bash
wc -l samples.txt
wc -w samples.txt
wc -c samples.txt
```

The `-l` option counts lines, which is useful for checking sample lists.

## Search for Text

Use `grep` to search for a pattern.

```bash
grep "tumor" sample_metadata.txt
grep -i "control" sample_metadata.txt
grep -v "control" sample_metadata.txt
```

The `-i` option ignores capitalization, and `-v` shows lines that do not match.

## Combine Commands with Pipes

A pipe (`|`) sends the output of one command into another command.

```bash
grep -i "fastq" files.txt | wc -l
```

This counts the number of lines containing `fastq`.

## Sort and Remove Duplicates

Use `sort` and `uniq` to organize repeated values.

```bash
sort sample_names.txt | uniq
```

To count repeated values:

```bash
sort sample_names.txt | uniq -c
```

## Redirect Output

Use `>` to save command output to a new file.

```bash
grep "sample_01" metadata.txt > sample_01_metadata.txt
```

Use `>>` to append output to an existing file.

```bash
echo "sample_02" >> sample_names.txt
```

## Bioinformatics Tip

Pipes and text-processing commands are useful for quickly checking metadata, sample names, read lists, and other plain-text files without opening them in a graphical program.
