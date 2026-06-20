#  Monster Hunter Calculations

Small Python notebooks for Monster Hunter math — things like [how much damage you take at different defence values](notebooks/damage_taken_chart.ipynb).

Built with [uv](https://docs.astral.sh/uv/), Jupyter, and ipywidgets.

## View on GitHub

You do not need to install anything to read the charts and tables. Open a notebook on GitHub and scroll through the rendered output.

Start here: [damage_taken_chart.ipynb](notebooks/damage_taken_chart.ipynb)

## Run locally

Set up the project only if you want to change inputs, tweak charts, or use the interactive widgets.

### Requirements

- Python 3.12+
- [uv](https://docs.astral.sh/uv/getting-started/installation/)

### Setup

Install dependencies into a local virtual environment:

```bash
uv sync
```

### Run the notebooks

Pick whichever option you prefer.

**Jupyter Notebook (classic UI)**

```bash
uv run jupyter notebook
```

Then open a notebook from the `notebooks/` folder in your browser.

**JupyterLab**

```bash
uv run jupyter lab
```

**VS Code or Cursor**

1. Install the [Jupyter extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter).
2. Open a `.ipynb` file under `notebooks/`.
3. When prompted, choose the Python interpreter from `.venv` (created by `uv sync`).

## Notebooks

| Notebook | Description |
| --- | --- |
| [damage_taken_chart.ipynb](notebooks/damage_taken_chart.ipynb) | Damage taken vs defence |
