<div align="center">
<p><a href="README.md">English</a> | 简体中文</p>
</div>

# ohos-pypi-ports

面向 OpenHarmony 的 PyPI 原生包移植。

PyPI 官方不提供 ohos 平台的 wheel，含 C 扩展的包在 OpenHarmony 上无法直接通过 pip 安装。本项目提供这类 wheel。

## 使用方法

wheel 以 PEP 503 索引对外提供，地址：`https://ohos-python.com/pypi/simple`。

本索引是 PyPI 的**附加源**——与 [piwheels](https://www.piwheels.org)（树莓派）、[PyTorch](https://download.pytorch.org/whl) 等平台特定 wheel 提供方用法相同：它们也不镜像 PyPI，只补充 PyPI 没有的 wheel。

### pip

把 PyPI（或你常用的镜像站）留作主源，本索引加为 `--extra-index-url`。port 过的原生包从本索引拿到 ohos wheel；其余自动回退 PyPI：

```sh
pip install --index-url https://pypi.org/simple \
    --extra-index-url https://ohos-python.com/pypi/simple \
    --prefer-binary numpy
```

或写入 `~/.config/pip/pip.conf` 一次配好：

```ini
[global]
index-url = https://pypi.org/simple
extra-index-url = https://ohos-python.com/pypi/simple
prefer-binary = true
```

pip 侧注意事项：

- **不要**只把 `--index-url` 指向本索引——那样除 port 过的包之外什么都装不了（包括纯 Python 包）；务必像上面那样与 PyPI 混用。
- `--prefer-binary` 的作用：某原生包上游发了我们还没跟上的新版本时，pip 默认会优先选 PyPI 的新版 sdist 并在设备上尝试源码编译；加上它后 pip 优先选旧版 wheel。更严格的护栏是 `--only-binary :all:`（报 "No matching distribution" 就等同提示该包需要 port——欢迎提 PR）。

### uv

把 PyPI（或你常用的镜像站）留作主源，本索引加为 `--extra-index-url`。port 过的原生包从本索引拿到 ohos wheel；其余自动回退 PyPI：

```sh
uv pip install --default-index https://pypi.org/simple \
    --extra-index-url https://ohos-python.com/pypi/simple numpy
```

`uv pip` 也可以用环境变量配置：

```sh
export UV_DEFAULT_INDEX=https://pypi.org/simple
export UV_EXTRA_INDEX_URL=https://ohos-python.com/pypi/simple
```

项目工作流（`uv add` / `uv sync`）在 `pyproject.toml` 里声明：

```toml
[[tool.uv.index]]
url = "https://ohos-python.com/pypi/simple"
```

uv 侧注意事项：

- **不要**只把 `--index-url` 指向本索引——那样除 port 过的包之外什么都装不了（包括纯 Python 包）；务必像上面那样与 PyPI 混用。

## License

本项目自身编写的代码及自研补丁采用 BSD Zero Clause License。

重打包后的 wheel 仍遵循原包各自的许可证。
