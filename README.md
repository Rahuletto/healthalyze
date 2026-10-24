# Healthalyze

Healthalyze is an AI-powered tool designed to assess your stroke risk using deep learning. With just a few inputs—such as age, blood pressure, glucose levels, and lifestyle habits—our advanced CNN model provides an accurate probability of stroke occurrence.

## Flowchart
![image](/public/screenshots/flowchart.png)



## Setup
1. Install requirements
```
pip install -r api/requirements.txt
```

2. Run frontend and backend
```
bun --bun run dev
```

> [!WARNING]
> Bun is required to run as this project uses `bun:sqlite` package from bun. So make sure you run with bun.

This concurrently starts FastAPI and NextJS server together, tho you need to run the saved CNN model first.

## Linting, formatting and type checking

Install the linter/type-checker toolchain:

```sh
pip install -e '.[dev]'
```

Then use the Makefile targets (or the underlying commands):

```sh
make lint        # ruff check .
make format      # ruff format .
make typecheck   # ty check
```

These are local developer commands only; no CI workflow was changed.

## Screenshots
![image](/public/screenshots/home.png)
![image](/public/screenshots/risk.png)
![image](/public/screenshots/graph.png)

## CNN Model
![image](/public/screenshots/accuracy.png)


