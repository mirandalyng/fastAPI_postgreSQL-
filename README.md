# Installation

**Uv intit and uv sync**

- uv init → ceates a project (pyproject.toml etc)

- uv sync → automatically creates an venv env (stanard in .venv) and installs dependencies there

```
$ uv init
```

```
$ uv sync
```

**Install packages**

```
$ uv add "fastapi[standard]"
$ uv add requests
$ uv add "psycopg[binary]"
$ uv add "psycopg[pool]"
```

**Activate the .venv**

```
$ source source .venv/bin/activate
```
