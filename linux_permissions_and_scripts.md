# Linux Permissions and Simple Scripts

Linux permissions control who can read, modify, or execute a file.

## View File Permissions

Use `ls -l` to view permissions.

```bash
ls -l script.sh
```

A permission string such as `-rwxr-xr--` describes whether the owner, group, and other users can read, write, or execute the file.

## Make a Script Executable

Use `chmod` to change file permissions.

```bash
chmod +x script.sh
```

After adding execute permission, run the script with:

```bash
./script.sh
```

## Create a Simple Bash Script

A Bash script can automate repeated commands.

```bash
#!/bin/bash

echo "Starting analysis"
echo "Current directory:"
pwd
echo "Analysis complete"
```

The first line tells Linux to use Bash to run the script.

## Use Variables

Variables store values that can be reused.

```bash
sample="sample_01"
directory="results"

echo "Processing ${sample}"
mkdir -p "${directory}"
```

Using braces around variables makes the variable name clear.

## Use a Loop

Loops can process multiple files.

```bash
for file in data/*.txt
do
    echo "Processing ${file}"
done
```

## Bioinformatics Tip

Scripts make analyses easier to reproduce because the same commands can be run again on different samples or datasets.

Keep scripts in a dedicated `scripts/` directory and use descriptive filenames.
