The Federated Node supports a few DB engines to compile a connection string to then pass the analytics code container:
- PostgreSQL
- Microsoft SQL
- MariaDB
- MySQL
- Oracle

To help researchers, we do provide two base images with built-in odbc drivers:
- `ghcr.io/aridhia-open-source/r-base:0.0.1`
- `ghcr.io/aridhia-open-source/python-base:0.0.1`

The code used to build these images can be found [here](https://github.com/Aridhia-Open-Source/Federated-Node-Task-Base-Images).

## Example
To develop your own task container in python:
```dockerfile
FROM ghcr.io/aridhia-open-source/python-base:0.0.1

COPY . /app
.
.
.
```