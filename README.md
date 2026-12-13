# ast-py

Export Python syntax trees as JSON for [degra](https://github.com/gennadyterekhov/degra). The parser uses the running Python 3 interpreter and its standard library.

```sh
python3 ast-py.py /path/to/main.py
python3 ast-py.py /path/to/project > ast.json
python3 ast-py.py --include-venv /path/to/project > ast-with-venv.json
```

A file produces one AST object. A directory produces an object keyed by slash-separated paths relative to that directory. The walk includes regular `.py` files and skips `.venv` subdirectories by default. Source files are read using Python's encoding detection. AST nodes and literals such as bytes and complex numbers are represented with `_type` tags.

`--files-from-stdin` reads a JSON array of paths and returns a path-to-AST object. `--project-files` reads the same manifest and returns `trees` and per-file `errors`. Relative manifest paths are resolved from the working directory. Command errors go to stderr with exit code 2.
