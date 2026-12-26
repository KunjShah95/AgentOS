# Contributing to AgentOS

Welcome! Thanks for helping improve **AgentOS** (`agentos-context`).

AgentOS is intentionally small, modular, and easy to navigate — making it a great codebase for both experienced maintainers and **first-time open-source / WOCS (Winter of Code) contributors**. The most valuable contributions include:

- Bug fixes with a regression test
- New `ContextSource` adapter examples or tests
- Policy engine edge cases and security tests
- Documentation improvements and clearer examples
- Reproducible benchmark tasks

If this is your first open-source contribution, follow each step below and ask questions on the issue if anything is unclear.

---

## 1. Requirements & Dependencies

Before starting, make sure you have:

- **Python 3.10+** (CI tests Python `3.10`, `3.11`, `3.12`, and `3.13`)
- **Git**

### Project Dependencies

- **Runtime dependency:** `pydantic>=2.5,<3`
- **Optional YAML extra:** `pyyaml>=6`
- **Development dependencies (`[dev]`):** `pytest>=8`, `ruff>=0.5`, `mypy>=1.10`, `pyyaml>=6`, `types-PyYAML`

---

## 2. Local Setup Instructions

1. **Fork the repository** on GitHub: [`aspathak2705/AgentOS`](https://github.com/aspathak2705/AgentOS).
2. **Clone your fork** and add the upstream remote:

   ```bash
   git clone https://github.com/<your-username>/AgentOS.git
   cd AgentOS
   git remote add upstream https://github.com/aspathak2705/AgentOS.git
   ```

3. **Create a virtual environment and install dev dependencies:**

   **Windows (PowerShell):**
   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   py -m pip install -e ".[dev]"
   ```
   *(If PowerShell blocks script activation, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` or invoke `.venv\Scripts\python.exe` directly.)*

   **macOS / Linux:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python3 -m pip install -e ".[dev]"
   ```

4. **Verify everything works locally:**

   ```bash
   pytest
   python examples/quickstart.py
   agentos demo --budget 200
   ```

---

## 3. Finding & Claiming Issues

1. Browse open tasks in [GitHub Issues](https://github.com/aspathak2705/AgentOS/issues).
   - First-time / WOCS contributors should look for **`good first issue`** or **`help wanted`** labels.
2. **Claim an issue before coding:**
   - Leave a comment on the issue stating you would like to work on it and briefly describing your planned approach.
   - Wait for a maintainer to assign the issue to you so two contributors do not work on the same task simultaneously.
3. **Opening a new issue:**
   - Search existing issues first to avoid duplicates.
   - For bugs, include the policy, the sources (or a minimal fake), the query, and `result.explain()` output.
   - **Security issues:** Do **not** open a public issue. Follow [SECURITY.md](SECURITY.md).

---

## 4. Contribution Process & Creating Pull Requests

Follow this workflow for every change:

1. **Sync your `main` branch** with upstream:
   ```bash
   git checkout main
   git pull upstream main
   ```

2. **Create a new branch** for your task (never commit directly to `main`):
   ```bash
   git checkout -b fix/short-description
   # Examples: feat/add-source-docs, fix/policy-edge-case, test/optimizer-bounds
   ```

3. **Implement your changes** cleanly and add focused tests in `tests/`.

4. **Run all quality checks before committing or opening a PR:**
   ```bash
   ruff format .
   ruff check .
   mypy
   pytest
   ```
   CI runs these exact checks on Python `3.10` through `3.13` (plus `examples/quickstart.py` and `agentos benchmark --budgets 300`).

5. **Commit your changes** with a clear, concise message (Conventional Commits recommended):
   ```bash
   git add <changed-files>
   git commit -m "fix: handle empty query in InMemorySource"
   ```

6. **Push your branch to your fork and open a Pull Request:**
   ```bash
   git push -u origin fix/short-description
   ```
   - Open a PR on GitHub targeting `aspathak2705/AgentOS` (`main`).
   - Reference the issue in the PR description (e.g., `Closes #12`).
   - Describe **what** changed, **why** it changed, and **what checks you ran**.

---

## 5. Code Style & Project Conventions

Configured in [pyproject.toml](pyproject.toml):

- **Formatting (`ruff format`):** 100-character line length, Python 3.10+ target.
- **Linting (`ruff check`):** Rules `E`, `F`, `I` (import sorting), `UP`, `B`, `SIM`, `RUF`.
- **Typing (`mypy`):** `strict = true` on `src/agentos/` with the `pydantic.mypy` plugin. All public functions, methods, and classes must have complete type annotations.
- **Tests (`pytest`):** Place tests in `tests/test_*.py`. Tests must be deterministic, fast, and completely offline.
- **Documentation:** Keep docstrings concise on public symbols and update `README.md` or `docs/` when user-facing behavior changes.

---

## 6. Project-Specific Ground Rules

* **Policy changes need tests for the failure direction.** Show that a denied item stays denied, and that errors deny rather than allow (fail closed).
* **No new runtime dependencies** without prior discussion. The core depends only on `pydantic`.
* **No network or LLM calls in the core package or in tests.**
* **Public models are a contract.** Additive changes are fine; renaming or removing fields requires discussion and a note in [CHANGELOG.md](CHANGELOG.md).
* **Benchmark claims must be reproducible.** If you add numbers to the docs, include the command that produced them and describe the dataset.

---

## 7. Adding a Source Adapter

Subclass `ContextSource` (or wrap a function with `CallableSource`), return `ContextItem` objects with scores in `[0, 1]` when available, and add a test using a fake client rather than a live service. Third-party integrations that require heavy dependencies should live behind an optional extra.
