JSON and YAML parsing means **reading structured data files and extracting values from them**.

These formats are very common in DevOps.

Examples:

* JSON → API responses, config files
* YAML → Kubernetes manifests, CI/CD files, Docker Compose

---

## 1. JSON parsing in Python

Python has a built-in `json` module.

### Example JSON file: `data.json`

```json
{
  "name": "Atharv",
  "role": "DevOps",
  "skills": ["Linux", "Python", "AWS"]
}
```

### Read and parse JSON

```python
import json

with open("data.json", "r") as f:
    data = json.load(f)

print(data)
print(data["name"])
print(data["skills"])
```

### Output

```python
{'name': 'Atharv', 'role': 'DevOps', 'skills': ['Linux', 'Python', 'AWS']}
Atharv
['Linux', 'Python', 'AWS']
```

---

## 2. Parse JSON string

If JSON is in a string, use `json.loads()`.

```python
import json

text = '{"name": "Atharv", "role": "DevOps"}'
data = json.loads(text)

print(data["role"])
```

### Difference

* `json.load()` → reads from file
* `json.loads()` → reads from string

---

## 3. Writing JSON

```python
import json

data = {
    "name": "Atharv",
    "role": "DevOps"
}

with open("output.json", "w") as f:
    json.dump(data, f, indent=2)
```

---

## 4. YAML parsing in Python

For YAML, Python usually uses **PyYAML**.

Install:

```bash
pip install pyyaml
```

### Example YAML file: `config.yaml`

```yaml
name: Atharv
role: DevOps
skills:
  - Linux
  - Python
  - AWS
```

### Read and parse YAML

```python
import yaml

with open("config.yaml", "r") as f:
    data = yaml.safe_load(f)

print(data)
print(data["name"])
print(data["skills"])
```

### Output

```python
{'name': 'Atharv', 'role': 'DevOps', 'skills': ['Linux', 'Python', 'AWS']}
Atharv
['Linux', 'Python', 'AWS']
```

---

## 5. Writing YAML

```python
import yaml

data = {
    "name": "Atharv",
    "role": "DevOps",
    "skills": ["Linux", "Python", "AWS"]
}

with open("output.yaml", "w") as f:
    yaml.dump(data, f)
```

---

## 6. JSON vs YAML in parsing

### JSON

* built-in support in Python
* strict syntax
* commonly used in APIs

### YAML

* needs external library like PyYAML
* easier for humans to read
* commonly used in Kubernetes and CI/CD

---

## 7. Example with nested data

### JSON

```json
{
  "user": {
    "name": "Atharv",
    "address": {
      "city": "Pune"
    }
  }
}
```

### Python

```python
import json

with open("data.json", "r") as f:
    data = json.load(f)

print(data["user"]["name"])
print(data["user"]["address"]["city"])
```

### YAML

```yaml
user:
  name: Atharv
  address:
    city: Pune
```

### Python

```python
import yaml

with open("data.yaml", "r") as f:
    data = yaml.safe_load(f)

print(data["user"]["name"])
print(data["user"]["address"]["city"])
```

---

## 8. Handling errors

### JSON

```python
import json

try:
    with open("data.json", "r") as f:
        data = json.load(f)
except FileNotFoundError:
    print("File not found")
except json.JSONDecodeError:
    print("Invalid JSON format")
```

### YAML

```python
import yaml

try:
    with open("config.yaml", "r") as f:
        data = yaml.safe_load(f)
except FileNotFoundError:
    print("File not found")
except yaml.YAMLError:
    print("Invalid YAML format")
```

---

## 9. Linux command-line tools

### JSON with `jq`

```bash
jq '.' data.json
jq '.name' data.json
jq '.skills[0]' data.json
```

### YAML with `yq`

```bash
yq '.' config.yaml
yq '.name' config.yaml
yq '.skills[0]' config.yaml
```

These are very useful in DevOps.

---

## 10. Real DevOps examples

### Read Kubernetes YAML

```python
import yaml

with open("deployment.yaml", "r") as f:
    data = yaml.safe_load(f)

print(data["kind"])
print(data["metadata"]["name"])
```

### Read API JSON response stored in file

```python
import json

with open("response.json", "r") as f:
    data = json.load(f)

print(data["status"])
```

---

## Interview-style answer

JSON and YAML parsing means reading structured configuration or data files and converting them into Python objects like dictionaries and lists. In Python, JSON is parsed using the built-in `json` module with `load()` and `loads()`, while YAML is commonly parsed using the `yaml` module with `safe_load()`.

## Very short summary

* JSON parsing → `json.load()` / `json.loads()`
* YAML parsing → `yaml.safe_load()`
* both become Python dictionaries/lists

### Small example

```python
import json

with open("data.json") as f:
    data = json.load(f)

print(data["name"])
```

For YAML:

```python
import yaml

with open("config.yaml") as f:
    data = yaml.safe_load(f)

print(data["name"])
```
