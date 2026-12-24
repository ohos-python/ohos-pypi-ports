<div align="center">
<p>English | <a href="README.zh-CN.md">简体中文</a></p>
</div>

# ohos-pypi-ports

PyPI native packages for OpenHarmony.

PyPI does not publish ohos wheels, so packages with C extensions cannot be installed on OpenHarmony via pip. This project provides them.

## Usage

The wheels are served as a PEP 503 index at `https://ohos-python.com/pypi/simple`.

This is an *extra* index alongside PyPI — the same pattern as other platform-specific wheel providers such as [piwheels](https://www.piwheels.org) (Raspberry Pi) and [PyTorch](https://download.pytorch.org/whl): they don't mirror PyPI either, they just add the wheels PyPI doesn't have.

### pip

Keep PyPI (or a mirror of your choice) as the main index and add ours as `--extra-index-url`. Ported packages come from our index; everything else falls back to PyPI:

```sh
pip install --index-url https://pypi.org/simple \
    --extra-index-url https://ohos-python.com/pypi/simple \
    --prefer-binary numpy
```

Or write it once into `~/.config/pip/pip.conf`:

```ini
[global]
index-url = https://pypi.org/simple
extra-index-url = https://ohos-python.com/pypi/simple
prefer-binary = true
```

Notes for pip:

- Do **not** point `--index-url` at our index alone — nothing but ported packages would install (not even pure-Python ones); always keep PyPI in the mix as shown above.
- `--prefer-binary` matters: when upstream publishes a newer version we have not ported yet, pip would otherwise prefer the newer sdist from PyPI and try to build it on the device. For a stricter guard use `--only-binary :all:` (a "No matching distribution" error means the package needs a port — PR welcome).

### uv

Keep PyPI (or a mirror of your choice) as the main index and add ours as `--extra-index-url`. Ported packages come from our index; everything else falls back to PyPI:

```sh
uv pip install --default-index https://pypi.org/simple \
    --extra-index-url https://ohos-python.com/pypi/simple numpy
```

For `uv pip` the index can also be set via environment variable:

```sh
export UV_DEFAULT_INDEX=https://pypi.org/simple
export UV_EXTRA_INDEX_URL=https://ohos-python.com/pypi/simple
```

For project workflows (`uv add` / `uv sync`), declare it in `pyproject.toml`:

```toml
[[tool.uv.index]]
url = "https://ohos-python.com/pypi/simple"
```

Notes for uv:

- Do **not** point `--index-url` at our index alone — nothing but ported packages would install (not even pure-Python ones); always keep PyPI in the mix as shown above.


## License

Code and patches developed by this project are licensed under the BSD Zero Clause License.

Repackaged wheels remain under their upstream licenses.
