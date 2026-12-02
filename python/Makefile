verify:
	uv run coverage run --source app -m pytest tests;
	uv run coverage report;

run:
	uv run python app/main.py

init:
	curl -LsSf https://astral.sh/uv/install.sh | sh;
	uv sync;

.PHONY: verify run init