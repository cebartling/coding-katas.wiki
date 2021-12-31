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


```shell
pyenv install --list | grep " 3\."
```

