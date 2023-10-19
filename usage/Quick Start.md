# Quick Start

## Installation

You can install the API using pip:
<div class="termy" data-termynal data-ty-macos data-ty-title="shell">
    <span data-ty="input" data-ty-prompt="$">pip install unipoll-api</span>
    <span data-ty="progress"></span>
    <span data-ty>Done!<br></span>
</div>


[Check Deployment](../Deployment) section for more information.

## Launching the API

Use `run` command to launch the API server:

You can specify server address and port using `--host` and `--port` options:

<div class="termy" data-termynal data-ty-macos data-ty-title="shell">
    <span data-ty="input" data-ty-prompt="$">unipoll-api run --port 9000</span>
    <span data-ty>INFO:     University Polling API v0.11.3</span>
    <span data-ty>INFO:     Started server process [1842018]</span>
    <span data-ty>INFO:     Waiting for application startup.</span>
    <span data-ty>INFO:     Application startup complete.</span>
    <span data-ty>INFO:     Uvicorn running on http://0.0.0.0:9000 (Press CTRL+C to quit)</span>
</div>

For more help use `-h` or `--help` option:

```bash
$ unipoll-api -h
```

```bash
$ unipoll-api run -h
```

Learn more about the available options in the [Configuration](../Configuration.md) section.


<!-- <div class="termy" data-termynal data-ty-macos data-ty-title="shell">
    <span data-ty="input" data-ty-prompt="$">unipoll-api -h</span>
    <span data-ty>usage: unipoll-api [-h] {run,setup,get-openapi} ...

University Polling API

options:
  -h, --help            show this help message and exit

Available commands:
  {run,setup,get-openapi}
    run                 Run the API server
    setup               Setup the API server
    get-openapi         Get the OpenAPI schema</span>
</div>


<br>

 <div class="termy" data-termynal data-ty-macos data-ty-title="shell">
    <span data-ty="input" data-ty-prompt="$">unipoll-api run -h</span>
    <span data-ty>usage: unipoll-api run [-h] [--reload] [--host HOST] [--port PORT]

Run University Polling API
--------------------------------
Examples:

    python main.py --reload --host=127.0.0.1 --port=8000
    python main.py --reload

options:
  -h, --help   show this help message and exit
  --reload     Enable auto-reload
  --host HOST  Host IP address
  --port PORT  Host port number</span>
</div> -->


## Access API Reference

Now you can connect your client application to the API server at `http://localhost:9000`.

Once the server is running you can access the API reference at `http://localhost:9000/docs` or `http://localhost:9000/redoc`.