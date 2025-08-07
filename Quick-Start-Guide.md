# Quick Start Guide

## Installation

You can install the API using pip:

```bash
pip install unipoll-api
```

For more deployment options, check the [Deployment](Deployment) section.

## Launching the API

Use the `run` command to launch the API server:

```bash
unipoll-api run
```

You can specify server address and port using `--host` and `--port` options:

```bash
unipoll-api run --port 9000
```

**Expected output:**
```
INFO:     University Polling API v0.11.3
INFO:     Started server process [1842018]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:9000 (Press CTRL+C to quit)
```

For more help use `-h` or `--help` option:

```bash
unipoll-api -h
```

```bash
unipoll-api run -h
```

Learn more about the available options in the [Configuration](Configuration) section.

## Access API Reference

Now you can connect your client application to the API server at `http://localhost:9000`.

Once the server is running you can access the API reference at:
- Interactive documentation: `http://localhost:9000/docs`
- Alternative documentation: `http://localhost:9000/redoc`
