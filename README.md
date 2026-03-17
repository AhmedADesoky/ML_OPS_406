# ML_OPS_406 - Assignment 4

This repository contains the CI pipeline.

## Pipeline behavior

- Runs on push to all branches except main.
- Runs on pull requests.
- Installs dependencies.
- Runs a linter check.
- Runs a model dry test by importing torch.
- Uploads README.md as an artifact named project-doc.
