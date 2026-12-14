# hello-service

A minimal Flask service with a single endpoint, `GET /hello`, that returns `Hello, World!`.

## Requirements

- Python 3.9+

## Run

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

The service listens on `http://127.0.0.1:8080`.

## Try it

```bash
curl http://127.0.0.1:8080/hello
```

Response:

```
Hello, World!
```
