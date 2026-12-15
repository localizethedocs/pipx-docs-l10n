# pipx

`pipx` installs and runs end-user Python applications in isolated environments. It fills the same role as macOS's
`brew`, JavaScript's [npx](https://docs.npmjs.com/cli/commands/npx), and Linux's `apt`. Under the hood it uses
uv when available and pip otherwise, but unlike either it creates a separate virtual environment for each application,
so their dependencies never collide and an uninstall leaves nothing behind.

``

## Start here

```rst
Tutorials
```

Install your first application and run one in a throwaway environment, one step at a time.

```rst
tutorial/index

Tutorials
```

```rst
How-to guides
```

Task recipes for installing pipx, injecting packages, pinning versions, configuring paths, and more.

```rst
how-to/index

How-to guides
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
```

How pipx works, what it manages on disk, and how it compares to other tools.

```rst
explanation/index

Explanation
```

## pip vs pipx

pip installs both libraries and applications into whatever environment is active, with no isolation. pipx installs
only applications, each in its own virtual environment, and exposes their commands on your `PATH`. You get clean
uninstalls, zero dependency conflicts between tools, and no `sudo pip install` — pipx runs with regular user
permissions.

## Where apps come from

pipx pulls packages from [PyPI](https://pypi.org/) by default, but accepts any source pip supports: local
directories, wheels, and git URLs. Any package that declares [console script entry points](https://packaging.python.org/en/latest/specifications/entry-points/) works with pipx.
[Poetry](https://python-poetry.org/docs/pyproject/#scripts) and [Hatch](https://hatch.pypa.io/latest/config/metadata/#cli) users can add entry points the same way.

## Highlights

- Install CLI apps into isolated environments with `pipx install`, so there are no dependency conflicts and uninstalls
  are clean.
- List, upgrade, and uninstall managed apps in one command.
- Run the latest version of any app in a temporary environment with `pipx run`, without installing it first.

## Testimonials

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
> "I'm a big fan of pipx. I think pipx is super cool."

> ```rst
> *Michael Kennedy, co-host of the PythonBytes podcast, in* `episode 139
> <https://pythonbytes.fm/episodes/transcript/139/f-yes-for-the-f-strings>`_

> <https://pythonbytes.fm/episodes/transcript/139/f-yes-for-the-f-strings>
> ```

## Credits

pipx was inspired by [pipsi](https://github.com/mitsuhiko/pipsi) and [npx](https://github.com/npm/npx). It was
created by [Chad Smith](https://github.com/cs01/) and has had lots of help from [contributors](https://github.com/pypa/pipx/graphs/contributors). The logo was created by [Ase Morales](https://github.com/asemorales).

pipx is maintained by a team of volunteers (in alphabetical order):

- [Bernát Gábor](https://github.com/gaborbernat)
- [Henry Schreiner](https://github.com/henryiii)
- [Jason Lam](https://github.com/dukecat0)
- [Tzu-ping Chung](https://github.com/uranusjr)
- [Xuan Hu](https://github.com/huxuan)

Emeritus maintainers, who shaped earlier releases:

- [Chad Smith](https://github.com/cs01)
- [Chrysle](https://github.com/chrysle)
- [Matthew Clapp](https://github.com/itsayellow)
- [Robert Offner](https://github.com/gitznik)

The documentation follows the [Diátaxis](https://diataxis.fr) framework.
