These are Python’s main built-in data collections.

## List

A **list** stores multiple items in order.

* ordered
* mutable
* allows duplicates

Example:

```python
fruits = ["apple", "banana", "apple"]
print(fruits[0])      # apple
fruits.append("mango")
print(fruits)
```

Use a list when:

* order matters
* you may change items
* duplicates are okay

---

## Set

A **set** stores unique items.

* unordered
* mutable
* does not allow duplicates

Example:

```python
nums = {1, 2, 3, 2, 1}
print(nums)           # {1, 2, 3}
nums.add(4)
print(nums)
```

Use a set when:

* you want unique values
* you want fast membership checks
* order is not important

Example:

```python
names = {"john", "alice", "john"}
print(names)          # {'john', 'alice'}
```

---

## Dictionary

A **dictionary** stores data as **key-value pairs**.

* ordered
* mutable
* keys must be unique

Example:

```python
student = {
    "name": "Atharv",
    "role": "DevOps",
    "age": 23
}

print(student["name"])      # Atharv
student["city"] = "Pune"
print(student)
```

Use a dictionary when:

* you want to store related data with labels
* you need fast lookup by key

---

## Quick difference

### List

```python
items = ["a", "b", "c"]
```

Access by **index**:

```python
print(items[0])
```

### Set

```python
items = {"a", "b", "c"}
```

No index access:

```python
# items[0]  ❌
```

### Dictionary

```python
items = {"name": "Atharv", "role": "DevOps"}
```

Access by **key**:

```python
print(items["name"])
```

---

## Examples together

```python
my_list = [1, 2, 2, 3]
my_set = {1, 2, 2, 3}
my_dict = {"a": 1, "b": 2}

print(my_list)   # [1, 2, 2, 3]
print(my_set)    # {1, 2, 3}
print(my_dict)   # {'a': 1, 'b': 2}
```

---

## Common operations

### List

```python
nums = [10, 20, 30]
nums.append(40)
nums.remove(20)
print(len(nums))
```

### Set

```python
nums = {10, 20, 30}
nums.add(40)
nums.remove(20)
print(10 in nums)
```

### Dictionary

```python
user = {"name": "John", "age": 25}
user["city"] = "Mumbai"
print(user.get("name"))
print(user.keys())
print(user.values())
```

---

## When to use what

Use:

* **list** → ordered collection
* **set** → unique collection
* **dictionary** → key-value mapping

---

## Interview-style summary

A **list** is an ordered, mutable collection that allows duplicates.
A **set** is an unordered, mutable collection of unique items.
A **dictionary** is a mutable key-value data structure where keys are unique and used to access values.

---

## Very simple memory trick

* **List** = sequence
* **Set** = unique items
* **Dictionary** = label : value

