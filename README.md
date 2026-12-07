# CSCI183_FinalProject

## Reproducibility

### 1. Clone the repository

```bash
git clone <repo-url>
cd CSCI183_FinalProject
```

### 2. Create a virtual environment

Requires Python 3. From the project root:

```bash
python3 -m venv .venv
```

### 3. Activate the virtual environment

macOS / Linux:

```bash
source .venv/bin/activate
```

Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

Windows (Command Prompt):

```cmd
.venv\Scripts\activate.bat
```

Once it is active, your terminal prompt shows `(.venv)`.

### 4. Install the requirements

With the virtual environment active, install the packages listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

This installs pandas, numpy, matplotlib, scikit-learn and ipykernel.

### 5. Run the notebook

Open `CSCI_183_FinalProject.ipynb` in VS Code or Jupyter and select the `.venv` interpreter as the kernel.

When you are done, leave the virtual environment with:

```bash
deactivate
```

### 6. Data and Sources

Dataset:
- U.S. Department of Education, College Scorecard (https://collegescorecard.ed.gov/data/)
- File: MERGED2024_25_PP.csv

Libraries:

- pandas, NumPy, Matplotlib and scikit-learn (https://scikit-learn.org/)

