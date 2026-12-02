# IronBack

IronBack is a lightweight Python web framework built from scratch using WSGI. It provides a simple foundation for building web applications and understanding how backend frameworks work internally.

## Features

- Decorator-based URL routing
- GET, POST and DELETE methods
- Dynamic URL parameters
- Custom HTTP response handling
- WSGI-compatible architecture

## Installation

```bash
git clone https://github.com/Hutej/IronBack.git
cd IronBack
pip install parse waitress
```

## Usage

```python
from IronBack import IronBack

app = IronBack()

@app.get("/hello")
def hello(request, response):
    response.send("Hello, World!")
```

## Run the Server

```bash
waitress-serve --listen=127.0.0.1:8000 main:app
```

Visit `http://localhost:8000/hello`.

## Project Status

An experimental framework built for learning and exploring the internals of Python web frameworks.
