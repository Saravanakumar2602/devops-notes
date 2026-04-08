# 📄 YAML Basics for DevOps

This section covers YAML fundamentals used in DevOps tools like Kubernetes, Docker, Ansible, and CI/CD pipelines.  
YAML is widely used for configuration files because it is simple, readable, and supports complex data structures.

---

# What is YAML

YAML stands for:

YAML Ain’t Markup Language

It is a **data serialization language** used to store and transfer structured data.

YAML is commonly used in:
- Kubernetes manifests
- Docker Compose
- GitHub Actions
- Ansible playbooks
- CI/CD pipelines
- Configuration files

Example:

```yaml
name: saravan
role: devops
```

---

# Data Serialization vs Deserialization

## Serialization

Converting object → YAML / JSON

Example:

Object:
```
name = saravan
```

Serialized YAML:

```yaml
name: saravan
```

---

## Deserialization

Converting YAML → object

YAML:

```yaml
name: saravan
```

Converted to object:
```
name = saravan
```

---

# Benefits of YAML

- Human readable
- Easy syntax
- Supports comments
- Supports multiple documents
- No brackets required
- Used in DevOps tools
- Supports complex data types

---

# YAML Syntax Rules

Important rules:

- Indentation matters
- Use spaces not tabs
- Key value separated by colon
- Space required after colon

Correct:

```yaml
name: saravan
```

Wrong:

```yaml
name:saravan
```

---

# Key Value Datatype

Basic YAML structure:

```yaml
name: saravan
age: 21
city: chennai
```

Key → name  
Value → saravan  

---

# List Datatype

Lists use dash (-)

```yaml
languages:
  - python
  - java
  - go
```

---

# Block Style

Nested YAML using indentation

```yaml
employee:
  name: saravan
  age: 21
```

---

# Multiple YAML Documents

YAML supports multiple documents using:

```
---
```

Example:

```yaml
---
name: saravan
---
name: devops
```

---

# YAML vs JSON

JSON

```json
{
"name":"saravan"
}
```

YAML

```yaml
name: saravan
```

YAML is cleaner and easier to read.

---

# Single Line YAML

Inline format

```yaml
employee: {name: saravan, age: 21}
```

---

# Comments in YAML

```yaml
# this is comment
name: saravan
```

---

# YAML Datatypes

## String

```yaml
name: saravan
```

## Integer

```yaml
age: 21
```

## Boolean

```yaml
active: true
```

## Float

```yaml
price: 10.5
```

## Null

```yaml
value: null
```

---

# Multi Line String

Literal style

```yaml
message: |
  hello
  this is yaml
```

---

# Folded Style

```yaml
message: >
  hello
  this is yaml
```

---

# Sequence Datatype

```yaml
fruits:
  - apple
  - mango
  - orange
```

---

# Nested Sequence

```yaml
employees:
  - name: saravan
    age: 21
  - name: kumar
    age: 22
```

---

# Map Datatype

```yaml
person:
  name: saravan
  age: 21
```

---

# Dictionary Datatype

```yaml
employee:
  name: saravan
  skills:
    devops: true
    docker: true
```

---

# Set Datatype

```yaml
skills: !!set
  docker: null
  kubernetes: null
```

---

# Pairs Datatype

```yaml
pairs: !!pairs
  - job: devops
  - city: chennai
```

---

# Sparse Sequence

```yaml
sparse:
  - apple
  -
  - mango
```

---

# Anchors and Aliases

Reuse properties

```yaml
defaults: &defaults
  name: saravan
  role: devops

user1:
  <<: *defaults
```

---

# Real World Example

Docker Compose

```yaml
version: "3"

services:
  nginx:
    image: nginx
    ports:
      - "80:80"
```

---

# Kubernetes Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx
```

---

# XML vs JSON vs YAML

XML
- Verbose
- Hard to read

JSON
- Compact
- Less readable

YAML
- Clean
- Human readable
- Best for DevOps

---

# YAML Validation

You can validate YAML using:

```
yamllint file.yaml
```

or online YAML validator

---

# Learning Resource

Kunal Kushwaha YAML Course

---

# DevOps Journey

Linux Basics ✅  
Networking Basics ✅  
YAML Basics ✅  
Shell Scripting  
Docker  
Kubernetes  
CI/CD