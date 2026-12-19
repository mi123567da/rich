# Rich 中文指南

Python 脚本从第 9 页继续处理一份 10 页的报表时，Rich 的进度条应该算上之前完成的 8 页。

`track()` 和 `Progress.track()` 默认开启自动刷新。修复前，最后一次更新可能用本次处理的 2 页覆盖累计页数，进度回退到 **20%**。这个分支在结束时只补上尚未计入的页数，最终显示 **100%**。

[项目首页](README.md) · [了解 Rich 的彩色文字、表格等终端功能](README.cn.md)

## 安装含修复的版本

需要 Python 3.10 或更高版本，以及 `pip` 和 `venv`。`pip install rich` 默认安装上游在 PyPI 发布的版本。要运行本分支的代码，请用下面的源码包安装。

1. [下载源码 ZIP（提交 7c3959c）](https://github.com/mi123567da/rich/archive/7c3959c452ba328f4a435c56f2d853ed3e346e82.zip)，在新文件夹中另存为 `rich.zip`，无需解压。
2. 在这个文件夹打开 Windows PowerShell，运行下面两条命令。安装依赖时需要联网。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -X utf8 -m pip install .\rich.zip
```

示例直接调用虚拟环境里的 Python，无需激活环境。

在 macOS 和 Linux 上，通常用 `python3` 创建虚拟环境。其余命令中的 `.\.venv\Scripts\python.exe` 换成 `.venv/bin/python`，文件名前的 `.\` 换成 `./`。

## 显示中文进度条

在同一文件夹新建 `进度.py`，按 UTF-8 保存。`sleep(0.3)` 模拟检查报表每个部分所需的时间。

```python
from time import sleep

from rich.progress import track

for chapter in track(["封面", "目录", "正文"], description="检查报表"):
    sleep(0.3)
```

```powershell
.\.venv\Scripts\python.exe -X utf8 .\进度.py
```

终端会显示“检查报表”。检查完第三项“正文”后，进度达到 `100%`。

## 从第 9 页继续处理

把下面的代码以 UTF-8 编码保存为 `续跑.py`。`done = 8` 表示上次已处理完前 8 页。

```python
from time import sleep

from rich.progress import Progress

pages = range(1, 11)
done = 8
processed = []

with Progress() as progress:
    for page in progress.track(
        pages[done:], total=len(pages), completed=done, description="处理报表"
    ):
        sleep(0.3)
        processed.append(page)

task = progress.tasks[0]
print("本次处理的页码", processed)
print(f"累计完成 {task.completed}/{task.total}")
```

```powershell
.\.venv\Scripts\python.exe -X utf8 .\续跑.py
```

“处理报表”进度条最终显示 `100%`，接着输出两行文字。

```text
本次处理的页码 [9, 10]
累计完成 10/10
```

- `completed=done` 把起始进度设为已完成 8 页，**不会自动跳过这 8 页**。
- `pages[done:]` 决定本次处理哪些页。这里的切片只取第 9、10 页。
- `total=len(pages)` 告诉 Rich 整份报表有 10 页。省略它时，Rich 会把切片长度 2 当作总页数。

把 `done` 改成 0 会从头开始，改成 10 则没有新页要处理，累计仍是 `10/10`。

Rich 不会保存断点。要支持续跑，可以在每页处理成功后记录已完成的页数。下次运行时把这个数赋给 `done`，并确保报表的页序与上次一致。

## 常见问题

### 找不到 `rich`，或续跑后仍显示 20%

确认安装和运行都使用同一个 `.venv`，并检查示例文件是否误命名为 `rich.py`。运行下面的命令查看实际加载位置，路径应指向该环境的 `site-packages`。

```powershell
.\.venv\Scripts\python.exe -X utf8 -c "import rich; print(rich.__file__)"
```

### 中文乱码或显示方框

确认脚本保存为 UTF-8，保留命令里的 `-X utf8`。如果只有方框，请在终端中选用支持中文的字体。

### 只看到最后一行

重定向到文件或在某些编辑器的输出窗格运行时，进度条可能只显示最终结果。要观察动态刷新，请在交互式终端中运行。
