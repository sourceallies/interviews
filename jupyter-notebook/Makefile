init:
	curl -LsSf https://astral.sh/uv/install.sh | sh;
	uv sync;

verify:
	uv run jupyter nbconvert --execute --to notebook --inplace main.ipynb

run:
	uv run jupyter nbconvert --execute --to notebook --inplace main.ipynb

.PHONY: verify init run

