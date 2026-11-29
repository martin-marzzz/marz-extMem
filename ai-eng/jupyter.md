# Jupyter Notebook

The Jupyter Notebook is used in board AI topic, paper, tutorial and Kaggle competitions. It allows run code in **pieces**, and see outputs inline, mix code wit hexplanations and iterate fast. 

It has real traps. People use it for everything which leading terrible happen. Knowing when to use a notebook and when to use a script will save you from debugging nightmares later.

`.ipynb` -> the file naming. An interactive document that mixes executable code cells with markdown text and inline outputs

**Jupyter kernal** -> runs the code in cells and keeps variables in mem between execution

`cells` -> the blocks of content in a notebook
1. code cell -> contains Python code can run
2. markdown cell -> contains text, explanations, heading 

`kernel` -> running Python process behind the notebook. It execute the code in the cells. It keeps variables and state in mem between cells. All variables reset if restarting kernel. The back bone of the program. 

![Jupyter Notebook Kernal Works](./img/jupyter_kernal_work.png)

To call for the jupyter lab notebook
```bash
jupyter lab 
```

**Cell type**

`Code Cell` -> run Python and show the output 

`Markdown Cell` -> render formatted text. It used for documenting what is doing on the code and why. Supports headers, bold, italic, LaTex math, table, images 

**Magic Commands**

Timing the Code -> `%` for statistical average, run many times

Training runs, just once -> `%%` for reporting the wall time 

Jupyter Notebook dominate AI work since it see the data, the plot and the code together.

![The difference of using notebook and script](./img/diff_nb_script.png)

## Explore in Notebook, ship in Script 

**Workflow**

1. Explore data in a notebook
2. Prototype your model in the notebook
3. Once it works, move the code to `.py` file
4. Import those `.py` files back into the notebook for further experiments

**Common Traps**

- Out-of-order execution -> run cell 5, then cell 2 then cell 7. It work in the own machine, but it gonna break from top to bottom **Fix with:** Kernel -> Restart & Run All before sharing 

- Hidden state -> The variable still in the memory that created by the deleted cell. The notebook looks clear but depends on the ghost cell. **Fix with:** Restart the kernel regularly.

- Memory Leaks -> Nothing gets freed from the training model, loading dataset and another dataset. **Fix with:** `del varibale_name`, `gc.collect()`, or restart kernel 




