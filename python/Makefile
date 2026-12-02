verify:
	uv run coverage run --source app -m pytest tests;
	uv run coverage report;

run:
	uv run python app/main.py

init:
	uv sync;

.PHONY: verify run init