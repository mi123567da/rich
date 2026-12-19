# Rich 中文指南

Rich 是一个 Python 库，可以在终端中显示彩色文字、表格和进度条。下面用一份 10 页的报表演示如何从第 9 页继续处理。

**这个分支修复了自动刷新时的进度回退。** 假设上次已经处理了 8 页，处理完最后 2 页后，原来的进度条可能只显示本次完成的 20%。现在 `track()` 和 `Progress.track()` 都会保留前 8 页的进度，最后显示 100%。

[项目首页](README.md) · [更多 Rich 功能的中文介绍](README.cn.md)

## 安装含修复的版本

需要 Python 3.10 或更高版本，并带有 `pip` 和 `venv`。`pip install rich` 默认安装 PyPI 上的上游发行版。要使用这里的修复，请下载本分支的源码。

1. [下载源码 ZIP（提交 7c3959c）](https://github.com/mi123567da/rich/archive/7c3959c452ba328f4a435c56f2d853ed3e346e82.zip)，在新文件夹中另存为 `rich.zip`，无需解压。
2. 在这个文件夹打开 Windows PowerShell，运行下面两条命令。安装依赖时需要联网。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -X utf8 -m pip install .\rich.zip
```

以下命令直接使用虚拟环境里的 Python，无需激活环境。macOS 和 Linux 上通常用 `python3` 创建虚拟环境，之后将 `.\.venv\Scripts\python.exe` 换成 `.venv/bin/python`，文件名前的 `.\` 换成 `./`。

## 显示中文进度条

在同一文件夹新建 `进度.py`，按 UTF-8 保存。这里用短暂的等待模拟每一章的处理时间。

```python
from time import sleep

from rich.progress import track

for chapter in track(["封面", "目录", "正文"], description="检查报表"):
    sleep(0.3)
```

```powershell
.\.venv\Scripts\python.exe -X utf8 .\进度.py
```

终端会显示“检查报表”，处理完第三项后进度达到 `100%`。

## 从第 9 页继续处理

把下面的代码按 UTF-8 保存为 `续跑.py`。示例用 `done = 8` 代表上次已成功处理的页数。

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

换成自己的任务时，需要同时指定总量、起始进度和剩余输入。

- `total` 填完整任务的总量，这里是 10。省略它时，Rich 可能只看到剩下的 2 页。
- `completed` 填已经成功处理的数量，这里是 8。它只设置起始进度，不会跳过输入。
- `pages[done:]` 只传入剩余的页。把 `done` 改成 0 就从头开始，改成 10 则本次没有新页，累计仍是 `10/10`。

Rich 只负责显示进度。若要关掉程序后再继续，请在每一页处理成功后自行保存已完成的页数。下次运行时把这个数赋给 `done`，并确保报表的页序没有改变。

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
