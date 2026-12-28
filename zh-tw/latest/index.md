# pipx

`pipx` 會在隔離環境中安裝並執行 Python 終端使用者應用程式。它扮演著和 macOS 的 `brew`、JavaScript 的 [npx](https://docs.npmjs.com/cli/commands/npx)，以及 Linux 的 `apt` 相同的角色。它在幕後會在 uv 可用時使用 uv，否則使用 pip；但不同於這兩者，它會為每個應用程式建立獨立的虛擬環境，因此應用程式之間的依賴不會互相衝突，解除安裝後也不會留下任何檔案。

``

## Start here

```rst
Tutorials
```

Install your first application and run one in a throwaway environment, one step at a time.

```rst
tutorial/index

教學課程
```

```rst
How-to guides

操作指南
```

Task recipes for installing pipx, injecting packages, pinning versions, configuring paths, and more.

```rst
how-to/index

操作指南
```

```rst
Reference
```

The full CLI, environment variables, exit codes, the JSON envelope, and worked examples.

```rst
reference/index

Reference
```

```rst
Explanation

解釋說明
```

How pipx works, what it manages on disk, and how it compares to other tools.

```rst
explanation/index

解釋說明
```

## pip vs pipx

pip 會將程式庫和應用程式都安裝到目前激活的環境中，不會隔離。pipx 只會安裝應用程式，每個應用程式各自使用一個虛擬環境，並將其命令加入到您的 `PATH`。您可以乾淨地解除安裝、避免工具之間的依賴衝突，而且不需要 `sudo pip install` — pipx 以一般使用者權限執行。

## Where apps come from

pipx 默認會從 [PyPI](https://pypi.org/) 取得軟體包，但也接受 pip 支援的任何來源：本機目錄、wheel 檔案和 Git 網址。任何有宣告[主控台腳本進入點](https://packaging.python.org/en/latest/specifications/entry-points/)的軟體包都能搭配 pipx 使用。[Poetry](https://python-poetry.org/docs/pyproject/#scripts) 和 [Hatch](https://hatch.pypa.io/latest/config/metadata/#cli) 使用者也能以相同方式增添進入點。

## Highlights

- 使用 `pipx install` 將 CLI 應用程式安裝在隔離的環境中，避免依賴衝突，解除安裝時也能清除乾淨。
- 一個命令即可列出、升級和解除安裝受管理的應用程式。
- 使用 `pipx run` 在臨時環境中執行任何應用程式的最新版本，無須事先安裝。

## 感謝語

> "Thanks for improving the workflow that pipsi has covered in the past. Nicely done!"

> ```rst
> *Jannis Leidel, PSF fellow, former pip and Django core developer, and founder of the Python Packaging Authority
> (PyPA)*
> ```
> "My setup pieces together pyenv, poetry, and pipx. [...] For the things I need, it's perfect."

> ```rst
> *Jacob Kaplan-Moss, co-creator of Django, in* `My Python Development Environment, 2020 Edition
> <https://jacobian.org/2019/nov/11/python-environment-2020/>`_

> <https://jacobian.org/2019/nov/11/python-environment-2020/>
> ```
> 「我是 pipx 的忠實粉絲。我覺得 pipx 超酷。」

> ```rst
> *Michael Kennedy, co-host of the PythonBytes podcast, in* `episode 139
> <https://pythonbytes.fm/episodes/transcript/139/f-yes-for-the-f-strings>`_

> <https://pythonbytes.fm/episodes/transcript/139/f-yes-for-the-f-strings>
> ```

## Credits

pipx was inspired by [pipsi](https://github.com/mitsuhiko/pipsi) and [npx](https://github.com/npm/npx). It was
created by [Chad Smith](https://github.com/cs01/) and has had lots of help from [contributors](https://github.com/pypa/pipx/graphs/contributors). The logo was created by [Ase Morales](https://github.com/asemorales).

pipx 由一群志願者共同維護（依字母順序排列）：

- [Bernát Gábor](https://github.com/gaborbernat)
- [Henry Schreiner](https://github.com/henryiii)
- [Jason Lam](https://github.com/dukecat0)
- [Tzu-ping Chung](https://github.com/uranusjr)
- [Xuan Hu](https://github.com/huxuan)

曾參與打造早期發行版的榮譽維護者：

- [Chad Smith](https://github.com/cs01)
- [Chrysle](https://github.com/chrysle)
- [Matthew Clapp](https://github.com/itsayellow)
- [Robert Offner](https://github.com/gitznik)

The documentation follows the [Diátaxis](https://diataxis.fr) framework.
