# Building Evals for AI Agents

## What you are building

An eval suite for `boutique`, a simple AI shopping assistant with two tools: price lookup and arithmetic. The agent works — mostly. Your job is to find exactly where it breaks, why, and how to fix it using a systematic, number-driven approach.

**The point:** move from "try it and see" to a repeatable pass rate you can point to with evidence before shipping.

---

## The agent under test

`boutique` has two tools and a 12-item catalog.

| Tool | Signature | Notes |
|------|-----------|-------|
| `get_product` | `(product)` → price | exact lowercase keys only |
| `calculate` | `(op, input1, input2)` → number | `+ - * / **` |

Catalog: `jeans 49.99 · shirt 29.99 · dress 59.99 · jacket 89.99 · sneakers 74.99 · hat 19.99 · socks 9.99 · hoodie 44.99 · shorts 34.99 · t-shirt 24.99 · sweater 54.99 · belt 24.99`

---

## Lab structure

| Part | Goal | Time |
|------|------|------|
| 1 — Write a task | Copy the worked example, point it at a new product | 5 min |
| 2 — Build the suite | Five tasks, right grader for each, run 5× for a stable baseline | 10 min |
| 3 — LLM-as-judge | Implement a model-graded check for open-ended queries | 8 min |
| 4 — Fix and prove | Apply targeted fixes, re-run the same suite, record the lift | 7 min |

---

## How to run

### Option 1 — GitHub Codespaces (no install needed)

1. Click the green **Code** button on the repo, select **Codespaces**, click **Create codespace on main**.
2. Wait about a minute for the environment to load.
3. Open `Building_an_Eval.ipynb`.
4. Select **Python 3** as the kernel when prompted.
5. Run cells with **Shift+Enter** or **Run All** from the top menu.

Your API key is already configured in the environment — no key cell to fill in.

---

### Option 2 — VS Code locally

1. Open this folder in VS Code (**File → Open Folder**).
2. Install the **Python** and **Jupyter** extensions if prompted.
3. Open `Building_an_Eval.ipynb` and select your Python environment as the kernel.
4. Open a terminal (**Terminal → New Terminal**) and set your API key:
   ```bash
   export ANTHROPIC_API_KEY=your_key_here
   ```
5. Run cells with **Shift+Enter** or click **Run All**.

---

### Option 3 — Jupyter locally

1. Install Jupyter if needed: `pip install notebook`
2. Set your key and launch:
   ```bash
   export ANTHROPIC_API_KEY=your_key_here
   jupyter notebook Building_an_Eval.ipynb
   ```
3. Run cells with **Shift+Enter** or **Cell → Run All**.

---

### Option 4 — Plain Python (if the notebook won't open)

Use `Building_an_Eval.py` instead. It contains the same code as the notebook in a single script.

1. Install the dependency:
   ```bash
   pip install anthropic
   ```
2. Set your API key:
   ```bash
   export ANTHROPIC_API_KEY=your_key_here   # Mac / Linux
   set ANTHROPIC_API_KEY=your_key_here      # Windows Command Prompt
   $env:ANTHROPIC_API_KEY="your_key_here"  # Windows PowerShell
   ```
3. Open `Building_an_Eval.py` in any editor (VS Code, PyCharm, or a plain text editor).
4. Work through the file top to bottom — each section is labelled with the Part it belongs to.
5. Run the whole file at any point to see the current output:
   ```bash
   python Building_an_Eval.py
   ```
   Or run a section at a time by selecting it and using your editor's **Run Selection** feature (VS Code: `Shift+Enter` with the Python extension).

> **Tip:** Comment out the `while True: input(...)` interactive loop near the top once you're done testing the agent manually — otherwise the script blocks there before reaching the eval runner.

---

## Grader reference

| Grader | Passes when | Use it when |
|--------|-------------|-------------|
| `response_contains` | substring appears in the reply | exact price or string must show up |
| `response_numeric` | number within tolerance appears | answer is a computed number |
| `tool_use` | named tool was called, optionally with matching args | the *path* matters, not just the text |
| `llm_judge` | model rules PASS on a criterion | answer is open-ended |

**A task passes only when every grader returns 1.0.** One miss fails the task.

---

## What you should be able to say when done

- boutique's pass rate before fixes: `______ %`
- boutique's pass rate after fixes: `______ %`
- For each task: why that grader
- Which fix repaired which failing task
- How to point this same loop at a different agent tomorrow
