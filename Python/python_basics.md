# Python Basics

Python is a readable programming language commonly used in bioinformatics for data processing, automation, and analysis.

## Variables

Variables store information.

```python
sample_name = "sample_01"
read_count = 1500
quality_score = 97.5
```

## Lists

Lists store multiple values.

```python
samples = ["sample_01", "sample_02", "sample_03"]

print(samples[0])
```

Python uses zero-based indexing, so the first item is at position `0`.

## Loops

A `for` loop repeats an action for each item.

```python
for sample in samples:
    print(sample)
```

## Conditional Statements

Conditional statements allow code to make decisions.

```python
read_count = 1500

if read_count > 1000:
    print("High-read-count sample")
else:
    print("Low-read-count sample")
```

## Functions

Functions organize reusable code.

```python
def calculate_percentage(part, whole):
    return (part / whole) * 100

percentage = calculate_percentage(25, 100)
print(percentage)
```

## Reading a Text File

The `with open()` structure safely opens and closes a file.

```python
with open("samples.txt", "r") as file:
    for line in file:
        print(line.strip())
```

## Useful Tips

- Use meaningful variable names.
- Python requires consistent indentation.
- Python indexing starts at zero.
- Use comments to explain important steps.
- Test code with small input files before using large datasets.
## Importing Modules

Modules give Python extra tools and functions. Use `import` at the beginning of a script to access these tools.

```python
import math

number = 25
print(math.sqrt(number))
```

The output is 5.0 because `math.sqrt()` calculates the square root of a number.

The math module is useful for calculations when working with biological data.

