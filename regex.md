Regex means **regular expression**.

It is a pattern used to **search, match, extract, or replace text**.

In Python and Linux, regex is very useful for:

* finding emails
* validating phone numbers
* extracting IP addresses
* searching logs
* filtering text

## Simple idea

Suppose text is:

```text
My number is 9876543210
```

A regex can help find:

```text
9876543210
```

So regex is basically a **text pattern matcher**.

## Common regex symbols

### `.`

Matches any single character

Example:

```text
a.c
```

Matches:

* `abc`
* `axc`

---

### `*`

Matches 0 or more of previous character

Example:

```text
ab*c
```

Matches:

* `ac`
* `abc`
* `abbc`

---

### `+`

Matches 1 or more of previous character

Example:

```text
ab+c
```

Matches:

* `abc`
* `abbc`

But not `ac`

---

### `?`

Matches 0 or 1 of previous character

Example:

```text
colou?r
```

Matches:

* `color`
* `colour`

---

### `^`

Start of string

Example:

```text
^hello
```

Matches text starting with `hello`

---

### `$`

End of string

Example:

```text
world$
```

Matches text ending with `world`

---

### `[]`

Character class

Example:

```text
[abc]
```

Matches one character: `a` or `b` or `c`

Example:

```text
[0-9]
```

Matches any digit

Example:

```text
[a-z]
```

Matches lowercase letters

---

### `[^ ]`

Negation inside brackets

Example:

```text
[^0-9]
```

Matches anything except digit

---

### `\d`

Digit
Same as:

```text
[0-9]
```

### `\D`

Non-digit

### `\w`

Word character:

* letters
* digits
* underscore

### `\W`

Non-word character

### `\s`

Whitespace

### `\S`

Non-whitespace

---

### `{n}`

Exactly `n` times

Example:

```text
\d{4}
```

Matches exactly 4 digits

### `{n,m}`

Between `n` and `m` times

Example:

```text
\d{3,5}
```

Matches 3 to 5 digits

---

### `()`

Grouping

Example:

```text
(ab)+
```

Matches:

* `ab`
* `abab`

---

### `|`

OR operator

Example:

```text
cat|dog
```

Matches `cat` or `dog`

---

## Common examples

### Match a number

```text
\d+
```

Matches one or more digits

### Match a 10-digit phone number

```text
\d{10}
```

### Match an email roughly

```text
\w+@\w+\.\w+
```

### Match only word "error"

```text
error
```

### Match line starting with ERROR

```text
^ERROR
```

### Match line ending with failed

```text
failed$
```

---

# Regex in Python

Python uses the `re` module.

## Example: search

```python
import re

text = "My number is 9876543210"
match = re.search(r"\d{10}", text)

if match:
    print(match.group())
```

Output:

```python
9876543210
```

---

## Example: find all matches

```python
import re

text = "Prices are 100, 200 and 300"
matches = re.findall(r"\d+", text)
print(matches)
```

Output:

```python
['100', '200', '300']
```

---

## Example: replace using regex

```python
import re

text = "My number is 9876543210"
result = re.sub(r"\d", "*", text)
print(result)
```

Output:

```python
My number is **********
```

---

## Example: split using regex

```python
import re

text = "apple,banana mango"
parts = re.split(r"[,\s]+", text)
print(parts)
```

Output:

```python
['apple', 'banana', 'mango']
```

---

# Regex in Linux

Used with commands like:

* `grep`
* `sed`
* `awk`

## Example with grep

```bash
grep "^ERROR" app.log
```

Matches lines starting with `ERROR`

```bash
grep "[0-9]\{4\}" file.txt
```

Matches 4 digits in basic grep style

Extended regex:

```bash
grep -E "[0-9]{4}" file.txt
```

---

# Real-world examples

## Find IP address pattern

```text
\d+\.\d+\.\d+\.\d+
```

## Find date like 2026-04-05

```text
\d{4}-\d{2}-\d{2}
```

## Find log lines with ERROR or FAIL

```text
ERROR|FAIL
```

## Check if string contains only digits

```text
^\d+$
```

---

# Important Python regex functions

### `re.search()`

Find first match anywhere

### `re.match()`

Match only at beginning

### `re.findall()`

Return all matches

### `re.sub()`

Replace matches

### `re.split()`

Split string by pattern

---

# Raw strings in Python

Usually write regex like this:

```python
r"\d+"
```

This is called a raw string.

It avoids escape issues.

Better:

```python
re.findall(r"\d+", text)
```

instead of:

```python
re.findall("\\d+", text)
```

---

# Interview-style answer

Regex, or regular expression, is a sequence of characters used to define a search pattern for matching, extracting, validating, or replacing text. It is commonly used in Python and Linux for tasks like log parsing, input validation, and text processing.

# Very short summary

* regex = text pattern
* used for search, match, extract, replace
* common symbols:

  * `.` any char
  * `*` 0 or more
  * `+` 1 or more
  * `\d` digit
  * `^` start
  * `$` end

### Example

```python
import re

text = "Order id is 12345"
print(re.findall(r"\d+", text))
```

Output:

```python
['12345']
```
