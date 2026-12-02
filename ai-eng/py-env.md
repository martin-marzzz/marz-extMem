# Python Environments

**Problem**
`PyTorch 2.4` for a fine-tuning project. Then next week, needing `PyTorch 2.1` because its CUDA build is pinned. Upgrade globally -> first proj break, Downgrade -> second break 

**Dependency Issue** -> sth you code needs in order to work. constantly happen in AI/ML work 

- PyTorch, JAX and TensorFlow each ship their own CUDA bindings
- Model libraries pin specific framework versions
- a global `pip install` overwrites whatever was there before
- CUDA 11.8 build don't work with CUDA 12.x driver (and vice versa)

**The Fix:** every proj get its own isolated environment with its own packages

**Lockfile** of Python dependency management -> the file record the exact version of every package (including transitive dependencies) so anyone installing from it gets identical packages, ensuring reproducibility

## With Virtual Environment 
![With VEnvironment](./img/have_venv.png)

## Without Virtual Environment
![Without VEnvironment](./img/without_venv.png)

`Python` -> the interpreter

`PyTorch` -> a library can use in Python 

`CUDA` -> the NVIDIA Group tech that can call by PyTorch

**Pre-project** virtual environment gives each its own site-packages, so diff version can coexist on the same machine without ever meeting. 

`uv venv` -> handles virtual environments, Python versions and dependency resolution in one tool.

`pyproject.toml` -> written list of what project needs: proj name, py version, packages. keep it with proj dir, other machine can rebuild the up.

**Each Project** create new .venv. Each project should have a new environment for the development. They need diff dependencies.

`lockfile` -> it pins every dependency  to exact versions. Guarantees reproducibility: anyone who installs from the lockfile gets exactly the same packages. 

## pyproject.toml Basics

`.toml` -> Tom's Obvious, Minimal Language

**Each Python project** should have a pyproject.toml -> replace setup.py, setup.cfg, requirements.txt into one file

## Complete Virtual Environment Workflow

```bash
# Install the uv tool
# Can skip if already installed
curl -LsSf https://astral.sh/uv/install.sh | sh

# A new proj needs a new dir
# Also it needs a new vene
# Here, use uv init to create one: new dir & venv
uv init new_project_name
cd new_project_name

# In the dir, now choose the python version
uv venv --python 3.12

# To activate the picked venv
source .venv/bin/activate

# To verify the version
# Check the python source
which python
# Check actual python version
python --version

# Adding dependencies to the venv
# There are three dependencies
uv add torch numpy matplotlib
# It auto creates a lockfile

# to recreate the exact environment
uv sync

# If the dependencies are not installed
# To install
uv pip install -e ".[torch]"
uv pip install -e ".[llm]"
uv pip install -e ".[torch,llm]"


```

