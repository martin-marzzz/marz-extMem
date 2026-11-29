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


