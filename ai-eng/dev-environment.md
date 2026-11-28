# DEV Environment
**source:** https://aiengineeringfromscratch.com/learn/setup-and-tooling/dev-environment

- set up Python 3.11+, Node.js 20+, and Rust toolchains from scratch
- Configure virtual environments and package managers for reproducible builds
- Verify GPU access with CUDA/MPs and run a test tensor operation
- Understand the four -layer stack: **System, Package, Runtimes, AI libraries**

## Contents

**Separate virtual environment** isolates dependencies(lib, packages, modules), so diff AI proj do not conflict each others. Virtual environment isolate **package versions** per proj. Without them, upgrading PyTorch for one proj can break another that depends on an older version.

**CUSA (Compute Unified Device Architecture)** is **NVIDIA** parallel computing platform that lets you run matrix operations on thousands of GPU cores simultaneously. PyTorch and TensorFlow use it under the hood.

**AI engineering environment** four layers
Each layer is depending on lower layer/s
Top layer: 
AI/ML Libraries: PyTorch, JAX, Transformers
|
Language Runtimes: Python 3.11+, Node 20+, Rust, Julia
|
Package Managers: uv, pnpm, cargo, juliaup
|
System Foundation: OS, shell, git, editor, GPU drivers

**uv** - extremely fast Python package and project manager in Rust. Using it instead of pip and handles virtual environments automatically.

**Step 7: Verify the route you want to start**
It checks the machine is ready for the learning path -> route.

Keep the python3 with the version 3.9.6. Instead, when using uv then python 3.12 is the clean and safe approach. 

### How to work through a lesson 

**Read: Motto, Problem, Concept**
- explain the idea 
- read them with code closed 
- finished, say the idea in two sentences in own words, what prob it solves and how 
- if unclear, read the concept part again before coding 

**Build it: write the small version myself**
- make the idea from plain code, without framework
1. make own file in a folder of my own. Type the code from the lesson step by step. No cp and paste 
2. run my file after each step. Compare its output with the output in the lesson
### How to work through a lesson 

**Read: Motto, Problem, Concept**
- explain the idea 
- read them with code closed 
- finished, say the idea in two sentences in own words, what prob it solves and how 
- if unclear, read the concept part again before coding 

**Build it: write the small version myself**
- make the idea from plain code, without framework
1. make own file in a folder of my own. Type the code from the lesson step by step. No cp and paste 
2. run my file after each step. Compare its output with the output in the lesson
### How to work through a lesson 

**Read: Motto, Problem, Concept**
- explain the idea 
- read them with code closed 
- finished, say the idea in two sentences in own words, what prob it solves and how 
- if unclear, read the concept part again before coding 

**Build it: write the small version myself**
- make the idea from plain code, without framework
1. make own file in a folder of my own. Type the code from the lesson step by step. No cp and paste 
2. run my file after each step. Compare its output with the output in the lesson
### How to work through a lesson 

**Read: Motto, Problem, Concept**
- explain the idea 
- read them with code closed 
- finished, say the idea in two sentences in own words, what prob it solves and how 
- if unclear, read the concept part again before coding 

**Build it: write the small version myself**
- make the idea from plain code, without framework
1. make own file in a folder of my own. Type the code from the lesson step by step. No cp and paste 
2. run my file after each step. Compare its output with the output in the lesson
### How to work through a lesson 

**Read: Motto, Problem, Concept**
- explain the idea 
- read them with code closed 
- finished, say the idea in two sentences in own words, what prob it solves and how 
- if unclear, read the concept part again before coding 

**Build it: write the small version myself**
- make the idea from plain code, without framework
1. make own file in a folder of my own. Type the code from the lesson step by step. No cp and paste 
2. run my file after each step. Compare its output with the output in the lesson
### How to work through a lesson 

**Read: Motto, Problem, Concept**
- explain the idea 
- read them with code closed 
- finished, say the idea in two sentences in own words, what prob it solves and how 
- if unclear, read the concept part again before coding 

**Build it: write the small version myself**
- make the idea from plain code, without framework
1. make own file in a folder of my own. Type the code from the lesson step by step. No cp and paste 
2. run my file after each step. Compare its output with the output in the lesson
### How to work through a lesson 

**Read: Motto, Problem, Concept**
- explain the idea 
- read them with code closed 
- finished, say the idea in two sentences in own words, what prob it solves and how 
- if unclear, read the concept part again before coding 

**Build it: write the small version myself**
- make the idea from plain code, without framework
1. make own file in a folder of my own. Type the code from the lesson step by step. No cp and paste 
2. run my file after each step. Compare its output with the output in the lesson
3. run the finished file in code/ to see the correct result when yours is diff 
4. change one value, predict the new output, then tun the code again. If your prediction is wrong, find the line that causes the diff.

**Use it: Do the same thing with a real library**
Use it does the same work with the lib that people use in practicem like NumPy, scikit-learn, or PyTorch. You see the lib does for you because you wrote the small version first. 
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt 
```

**Ship it: keep a tool you can use again**
There are three kinds of tool
- **A prompt** (prompt_*.md): ready-made instructions for an AI assistant. Can cp and paste into the chat 
- **Skill** (skill-*.md / skill.md): install it in a coding agent that reads skills. 
- **Agent or a MCP server**: to build in later sections
-> open the output file the lesson just create -> read it -> change one line so it fits my own work better -> use it at least a few time 

**Exercises: A routine for each one**
1. say the task again
2. predict 
3. start from the lesson code 
4. wrtie the smallest version 
5. check 

`uv venv` -> create a virtual environment that separate from the system Python. It owns cp of Python interpreter, site package. -> avoid the permission errors and version conflicts -> private playground.
`source .venv/bin/activate` -> to make the current terminal use that .venv
**uv** is a fast Python package installer written in Rust. It replaces pip with much faster decpen resolution and installation.
