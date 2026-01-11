
# murli_langchain — LangChain Course Examples

Brief example project for following along the LangChain course. Contains a minimal runner in `main.py` and project metadata in `pyproject.toml`.

**Prerequisites**
- Python 3.10 or newer
- Git (optional)

**Setup (Windows)**
1. Create and activate a virtual environment:

	 PowerShell:

	 ```powershell
	 python -m venv .venv
	 .\.venv\Scripts\Activate.ps1
	 ```

	 Command Prompt:

	 ```cmd
	 python -m venv .venv
	 .venv\Scripts\activate.bat
	 ```

2. Upgrade pip:

	 ```powershell
	 python -m pip install --upgrade pip
	 ```

3. Install dependencies:

- If this project provides a `requirements.txt` (optional):

	```powershell
	pip install -r requirements.txt
	```

- If this project uses `pyproject.toml` (PEP 517/518):

	```powershell
	pip install .
	```

**Run the project**

From the project root directory run:

```powershell
python main.py
```

This will execute the example runner located in `main.py`. If `main.py` expects any environment variables or command-line arguments, pass them as needed (check the file for details).

**Troubleshooting**
- If you see missing-package errors, install the missing package with `pip install <package>`.
- On Windows PowerShell, if activation fails due to execution policy, run as Administrator and allow script execution or use Command Prompt activation.

**Files of interest**
- `main.py` — program entrypoint
- `pyproject.toml` — project metadata / dependencies
- `README.md` — this file

If you want, I can also run the project or create a `requirements.txt` from `pyproject.toml` for easier installs. 

