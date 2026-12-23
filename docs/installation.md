---
title: Install fastapi-inspector
description: Install fastapi-inspector from PyPI with pip, or set up a development install with the test and docs extras.
---

# Installation

## Runtime install

```bash
pip install fastapi-inspector
```

## Development install

```bash
pip install -e ".[test,docs,dev]"
```

## Run tests locally

```bash
pytest -q --cov=fastapi_inspector --cov-report=term-missing --cov-report=xml
```

## Run multi-version tests with tox

```bash
tox
```

## Build docs

```bash
mkdocs build --strict
mkdocs serve
```
