# D2L Notes

These are my notes from the d2l course. See <https://d2l.ai/> for source. 

Source is at <https://github.com/smolix/d2l-neu>.

## Setup

    uv venv --python 3.12
    uv pip sync pylock.cpu.toml
    uv pip sync pylock.gpu.toml # only w/ nvidia gpu
    
Run with 

    uv run --no-sync jupyter lab

Or setup ipykernel with

    python -m ipykernel install --user --name=d2l-notes

For language model chapters, use`pylock.lm-cpu.toml` (or `pylock.lm-gpu.toml`)
in a separate venv, e.g. `uv venv --python 3.12 .venv-lm`, then
`VIRTUAL_ENV=.venv-lm uv pip sync pylock.lm-cpu.toml`.
