# Book filters in Python

A small exercise in test-driven development. [The filter](main.py) selects books from an in-memory [catalog](lista_livros.py) by genre, publication year or both. A genre must match the stored spelling and case. Years are integers.

## Run the tests

From the repository root, use Python 3 in a virtual environment with pytest installed.

```sh
python -m pip install pytest
python -m pytest -q
```

[Five tests](test_livros.py) cover genre, year, combined filters, an unfiltered catalog and an empty result.

## Example

```python
from lista_livros import livros
from main import filtrar_livros

matches = filtrar_livros(livros, genero="Romance", ano=1899)
print([book["titulo"] for book in matches])
```

The result includes *Dom Casmurro*. The exercise uses plain Python data and needs no database or web server.
