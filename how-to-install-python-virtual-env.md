# Python Environment Setup Guide
**Ubuntu / Pop!_OS | Python 3 | Virtual Environments | IPython | Jupyter Kernel**

This guide documents how to install Python development tools, create an isolated Python environment, install dependencies, and configure a Jupyter kernel on Ubuntu-based Linux distributions such as Pop!_OS.

The goal is to keep project dependencies isolated from the system Python installation.

---

## 1. Check Python Installation

First, check whether Python 3 is installed.

```bash
python3 --version
```

Check whether pip is installed:

```bash
python3 -m pip --version
```

If pip is not installed, proceed to Step 2.

## 2. Install Python and pip

Update the package lists:

```bash
sudo apt update
```

Install Python 3 and pip:

```bash
sudo apt install python3 python3-pip
```

Verify the installation:

```bash
python3 --version
python3 -m pip --version
```

**Note:** On Ubuntu/Pop!_OS, the `pip` command may initially be unavailable. Using `python3 -m pip` is a reliable alternative.

## 3. Install the Virtual Environment Package

Ubuntu-based distributions may not include the components required to create Python virtual environments by default.

Install the appropriate package:

```bash
sudo apt install python3-venv
```

Alternatively, if using a specific Python version:

```bash
sudo apt install python3.12-venv
```

For Python 3.12, this installs the components needed to create virtual environments.

## 4. Navigate to Your Project Directory

Move into your project directory.

Example:

```bash
cd ~/ATF-AI-SCHOOL
```

Replace `ATF-AI-SCHOOL` with your actual project directory.

Check your current location:

```bash
pwd
```

## 5. Create a Virtual Environment

Create an isolated Python environment inside your project directory:

```bash
python3 -m venv .venv
```

**What does this do?**

- `python3`: Uses the installed Python interpreter.
- `-m venv`: Runs Python's built-in virtual environment module.
- `.venv`: Creates an isolated environment in a hidden directory named `.venv`.

Your project structure will look something like this:

```text
ATF-AI-SCHOOL/
│
├── .venv/
├── notebooks/
├── scripts/
└── README.md
```

You only need to create the virtual environment once per project.

## 6. Activate the Virtual Environment

Activate the environment:

```bash
source .venv/bin/activate
```

After activation, your terminal prompt should look similar to:

```bash
(.venv) user@pop-os:~/ATF-AI-SCHOOL$
```

The `(.venv)` prefix indicates that the virtual environment is active.

Verify that Python is using the environment:

```bash
which python
```

Expected output:

```text
/home/user/ATF-AI-SCHOOL/.venv/bin/python
```

Check the Python version:

```bash
python --version
```

## 7. Upgrade pip

With the virtual environment activated, upgrade pip:

```bash
python -m pip install --upgrade pip
```

This ensures you're using an up-to-date package installer inside your environment.

## 8. Install Development Packages

Install IPython and IPykernel:

```bash
python -m pip install ipython ipykernel
```

Other commonly used packages for AI, machine learning, and data science include:

```bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

You can install additional packages as your project requirements evolve.

## 9. Register the Jupyter Kernel

If you intend to use Jupyter Notebook, JupyterLab, or VS Code notebooks, register your virtual environment as a Jupyter kernel.

Run:

```bash
python -m ipykernel install --user \
    --name atf-ai-school \
    --display-name "Python (ATF AI School)"
```

Explanation:

- `--user`: Registers the kernel for your Linux user account.
- `--name`: Sets the internal kernel identifier.
- `--display-name`: Sets the name displayed in Jupyter.

You can now select **Python (ATF AI School)** as your notebook kernel.

To list available kernels:

```bash
jupyter kernelspec list
```

## 10. Save Project Dependencies

Once you've installed your required packages, generate a requirements file:

```bash
python -m pip freeze > requirements.txt
```

This records the installed package versions.

Your project can now include:

```text
ATF-AI-SCHOOL/
│
├── .venv/
├── notebooks/
├── scripts/
├── requirements.txt
├── .gitignore
└── README.md
```

If you clone this project onto another machine, you can recreate its dependencies using:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## 11. Configure Git to Ignore the Virtual Environment

Never commit the `.venv` directory to GitHub.

Add it to `.gitignore`:

```bash
echo ".venv/" >> .gitignore
```

You can also include other common exclusions:

```gitignore
# Python virtual environments
.venv/
venv/
env/

# Python cache files
__pycache__/
*.py[cod]

# Jupyter checkpoints
.ipynb_checkpoints/

# Environment variables and secrets
.env
```

## 12. Daily Workflow: Activating and Deactivating

Whenever you return to the project, activate the environment:

```bash
cd ~/ATF-AI-SCHOOL
source .venv/bin/activate
```

When you're finished working, deactivate it:

```bash
deactivate
```

**Important:** Deactivating the environment does not delete it. Your installed packages and configurations remain available the next time you activate it.

---

# Troubleshooting Common Errors

### Error 1: `Command 'pip' not found`

**Cause:** pip is not installed or is not available through your PATH.

**Solution:**

```bash
sudo apt update
sudo apt install python3-pip
```

You can also use:

```bash
python3 -m pip --version
```

### Error 2: `externally-managed-environment`

**Cause:** Ubuntu/Pop!_OS protects its system-managed Python installation through PEP 668.

This prevents pip from installing packages directly into the system Python environment.

**Solution:** Create and activate a virtual environment:

```bash
sudo apt install python3-venv

python3 -m venv .venv

source .venv/bin/activate
```

Then install packages normally:

```bash
python -m pip install ipython ipykernel
```

Avoid using:

```bash
pip install --break-system-packages
```

This bypasses the operating system's protection and can interfere with system-managed Python packages.

### Error 3: `ensurepip is not available`

**Cause:** The virtual environment support package for your Python version is missing.

**Solution:**

```bash
sudo apt install python3.12-venv
```

Recreate your virtual environment:

```bash
python3 -m venv .venv
```

If a previous incomplete `.venv` directory exists, remove it first:

```bash
rm -rf .venv
```

Only do this if `.venv` is the environment directory you intend to replace.

### Error 4: Jupyter Cannot Find Your Virtual Environment

**Cause:** The environment has not been registered as a Jupyter kernel.

**Solution:**

Activate the environment and run:

```bash
python -m pip install ipykernel

python -m ipykernel install --user \
    --name atf-ai-school \
    --display-name "Python (ATF AI School)"
```

---

# Quick Reference: Commands to Remember

| Task | Command |
|---|---|
| Check Python | `python3 --version` |
| Check pip | `python3 -m pip --version` |
| Install pip | `sudo apt install python3-pip` |
| Install venv | `sudo apt install python3-venv` |
| Create environment | `python3 -m venv .venv` |
| Activate environment | `source .venv/bin/activate` |
| Upgrade pip | `python -m pip install --upgrade pip` |
| Install packages | `python -m pip install package_name` |
| Save dependencies | `python -m pip freeze > requirements.txt` |
| Install dependencies | `python -m pip install -r requirements.txt` |
| Register Jupyter kernel | `python -m ipykernel install --user --name project-name --display-name "Python (Project)"` |
| List Jupyter kernels | `jupyter kernelspec list` |
| Deactivate environment | `deactivate` |

---

## Best Practices

1. Create a separate virtual environment for every Python project.
2. Activate the environment before installing packages or running project scripts.
3. Use `python -m pip` instead of relying on the standalone `pip` command.
4. Keep a `requirements.txt` file to document dependencies.
5. Add `.venv/` to `.gitignore`.
6. Never install project-specific packages directly into system Python.
7. Register a separate Jupyter kernel for each project that needs notebook support.
8. Document your Python version and important dependencies in your project README.

**Key takeaway:** Your operating system manages system Python. Your project manages its own virtual environment and dependencies. Keeping these separate makes Python development safer, reproducible, and easier to maintain.