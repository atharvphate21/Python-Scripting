`subprocess` in Python is used to **run system commands or other programs from a Python script**.

It is very useful in DevOps, automation, and scripting when you want Python to call Linux commands like:

* `ls`
* `pwd`
* `kubectl`
* `docker`
* `terraform`

## Why `subprocess` is used

Python code cannot directly run shell commands by itself.
`subprocess` provides a safe and structured way to do that.

Example use cases:

* run a shell command
* capture command output
* check exit code
* automate CLI tools
* call bash scripts from Python

---

## Basic example

```python
import subprocess

subprocess.run(["ls", "-l"])
```

This runs:

```bash
ls -l
```

---

## `subprocess.run()`

This is the most commonly used function.

### Example

```python
import subprocess

result = subprocess.run(["pwd"])
```

This runs the `pwd` command.

---

## Capture output

```python
import subprocess

result = subprocess.run(["pwd"], capture_output=True, text=True)

print(result.stdout)
```

### Important parts

* `capture_output=True` → captures stdout and stderr
* `text=True` → returns output as string instead of bytes

---

## Check return code

```python
import subprocess

result = subprocess.run(["ls", "-l"], capture_output=True, text=True)

print("Return code:", result.returncode)
print("Output:", result.stdout)
print("Error:", result.stderr)
```

### Meaning

* `returncode = 0` → success
* non-zero → failure

---

## Run shell command with spaces or pipes

If you want shell features like:

* pipe `|`
* redirection `>`
* wildcard `*`

you may use `shell=True`.

Example:

```python
import subprocess

result = subprocess.run("ls -l | grep py", shell=True, capture_output=True, text=True)
print(result.stdout)
```

But use `shell=True` carefully, especially with user input, because it can be risky.

---

## Safer way without shell

Prefer this when possible:

```python
import subprocess

result = subprocess.run(["grep", "py", "file.txt"], capture_output=True, text=True)
print(result.stdout)
```

---

## Example: run a Linux command

```python
import subprocess

result = subprocess.run(["df", "-h"], capture_output=True, text=True)

print(result.stdout)
```

This can be useful in automation scripts.

---

## Example: handle command failure

```python
import subprocess

result = subprocess.run(["ls", "/wrongpath"], capture_output=True, text=True)

if result.returncode != 0:
    print("Command failed")
    print(result.stderr)
else:
    print(result.stdout)
```

---

## `check=True`

If you want Python to raise an exception when command fails:

```python
import subprocess

try:
    result = subprocess.run(
        ["ls", "/wrongpath"],
        capture_output=True,
        text=True,
        check=True
    )
    print(result.stdout)
except subprocess.CalledProcessError as e:
    print("Command failed")
    print(e.stderr)
```

This is useful when failure should stop the script.

---

## Running a script

### Bash script

```python
import subprocess

subprocess.run(["bash", "script.sh"])
```

### Python script

```python
import subprocess

subprocess.run(["python3", "app.py"])
```

---

## `subprocess.Popen()`

`Popen` is used for more control, like:

* running long processes
* reading output gradually
* interacting with process
* asynchronous process handling

Basic example:

```python
import subprocess

process = subprocess.Popen(
    ["ping", "-c", "4", "google.com"],
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
    text=True
)

stdout, stderr = process.communicate()

print(stdout)
print(stderr)
```

Use `run()` for simple cases. Use `Popen()` when you need more control.

---

## Difference: `run()` vs `Popen()`

### `subprocess.run()`

* simple
* waits until command finishes
* best for most use cases

### `subprocess.Popen()`

* advanced
* more control over process
* useful for long-running or interactive processes

---

## Example: get command output only

Older style:

```python
import subprocess

output = subprocess.check_output(["whoami"], text=True)
print(output)
```

This works, but `run()` is usually preferred now.

---

## Useful examples

### Get current user

```python
import subprocess

result = subprocess.run(["whoami"], capture_output=True, text=True)
print(result.stdout.strip())
```

### Check disk usage

```python
import subprocess

result = subprocess.run(["df", "-h"], capture_output=True, text=True)
print(result.stdout)
```

### Run kubectl

```python
import subprocess

result = subprocess.run(
    ["kubectl", "get", "pods", "-A"],
    capture_output=True,
    text=True
)

print(result.stdout)
```

### Run Docker command

```python
import subprocess

result = subprocess.run(
    ["docker", "ps"],
    capture_output=True,
    text=True
)

print(result.stdout)
```

---

## Common parameters

```python
subprocess.run(
    ["command", "arg1"],
    capture_output=True,
    text=True,
    check=True,
    shell=False
)
```

### Important arguments

* `capture_output=True` → capture stdout/stderr
* `text=True` → string output
* `check=True` → raise exception if command fails
* `shell=True` → run through shell
* `stdout=subprocess.PIPE` → capture stdout manually
* `stderr=subprocess.PIPE` → capture stderr manually

---

## Best practices

Use:

* list form like `["ls", "-l"]`
* `capture_output=True`
* `text=True`
* `check=True` when failure matters

Avoid:

* unnecessary `shell=True`
* passing raw user input into shell commands

Safer:

```python
subprocess.run(["ls", folder_name])
```

Riskier:

```python
subprocess.run(f"ls {folder_name}", shell=True)
```

---

## Interview-style answer

`subprocess` is a Python module used to create and manage new processes, run shell commands, and interact with external programs. The most common function is `subprocess.run()`, which can execute commands, capture output, and check return codes. It is widely used in automation, DevOps, and system scripting.

## Very short summary

* `subprocess` lets Python run Linux/system commands
* most common function: `subprocess.run()`
* can capture:

  * output
  * errors
  * exit code

### Example

```python
import subprocess

result = subprocess.run(["ls", "-l"], capture_output=True, text=True)
print(result.stdout)
```

