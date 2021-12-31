- [Python Best Practices for a New Project in 2021](https://mitelman.engineering/blog/automating-python-best-practices-for-a-new-project/)

# `pyenv` Installation 

## Homebrew (macOS)

```shell
brew update && brew install pyenv
```

If you're using pyenv with pipenv and encountering the same issue, you can add the following lines to your **~/.zshrc** or **~/.zprofile** file:

```shell
export PYENV_ROOT="$HOME/.pyenv/shims"
export PATH="$PYENV_ROOT:$PATH"
export PIPENV_PYTHON="$PYENV_ROOT/python"
```

Restart your terminal after making these changes.

Referencing `pyenv`'s `/shims` folder helps to keep it more general and to allow you to easily switch between different Python versions, should you have more than one installed. The `pipenv` tool will then always reference the version of Python that is currently set as global by `pyenv`.

# Using `pyenv`

## Show Python runtimes

```shell
pyenv versions
```

## Install a new Python runtime

```shell
pyenv install 3.10.1
pyenv local 3.10.1
python -V
```

## Other commands

Some useful pyenv commands are as follows.

- `--version`: Display the version of pyenvcommands List all available pyenv commands
- `exec`: Run an executable with the selected Python version
- `global`:  Set or show the global Python version(s)
- `help`:  Display help for a command
- `hooks`: List hook scripts for a given pyenv command
- `init`: Configure the shell environment for pyenv
- `install`: Install a Python version using python-build
- `local`: Set or show the local application-specific Python version(s)
- `prefix`: Display prefix for a Python version
- `rehash`: Rehash pyenv shims (run this after installing executables)
- `root`: Display the root directory where versions and shims are kept
- `shell`: Set or show the shell-specific Python version
- `shims`: List existing pyenv shims
- `uninstall`: Uninstall a specific Python version
- `version`: Show the current Python version(s) and its origin
- `version-file`: Detect the file that sets the current pyenv version
- `version-name`: Show the current Python version
- `version-origin`: Explain how the current Python version is set
- `versions`: List all Python versions available to pyenv
- `whence`: List all Python versions that contain the given executable
- `which`: Display the full path to an executable

See the `pyenv help <command>` for information on a specific command. The full documentation for pyenv can be found at GitHub.