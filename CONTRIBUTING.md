# Contributing to BRL-CAD

Thank you for your interest in contributing to BRL-CAD! This project is a **3D CAD & computational geometry** system developed under **Google Summer of Code**.

## Getting Started

1. **Fork** the repository
2. **Clone** your fork: `git clone https://github.com/YOUR_USERNAME/brlcad.git`
3. **Create a branch**: `git checkout -b feature/your-feature-name`
4. **Install dependencies**: Follow platform-specific setup below
5. **Make your changes**
6. **Run tests** and verification
7. **Push** and open a **Pull Request**

## Development Setup

### Linux/macOS
```bash
# Clone the repo
git clone https://github.com/BRL-CAD/brlcad.git
cd brlcad

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate  # Windows

# Install Python dependencies (if any)
pip install -r requirements.txt 2>/dev/null || echo "No Python requirements"

# Run Python tests (if applicable)
pytest tests/ -v --tb=short

# Run linting (if Python files exist)
ruff check .
black --check .
```

### Windows
```powershell
git clone https://github.com/BRL-CAD/brlcad.git
cd brlcad

# Create virtual environment
python -m venv venv
.\venv\Scripts\activate

# Install Python dependencies
pip install -r requirements.txt 2>/dev/null || echo "No Python requirements"

# Run tests
pytest tests/ -v --tb=short

# Linting
ruff check .
black --check .
```

## Dependency Updates (Dependabot)

This repository uses **Dependabot** for automated dependency updates. The configuration is in `.github/dependabot.yml`.

### How It Works

- **Weekly checks** (Mondays) for Python, GitHub Actions, and Docker dependencies
- **Grouped updates** to reduce PR noise:
  - `numpy-stack`: numpy, scipy, scikit-*, pandas, matplotlib
  - `ml-frameworks`: tensorflow*
  - `dev-tools`: pytest, ruff, black, pydantic, pyyaml
- **Auto-merge** for patch/minor updates that pass CI
- **Manual review** required for major version updates

### Reviewing Dependabot PRs

When a Dependabot PR is opened:

1. **Check CI status** — all checks must pass (Linux, Windows, macOS builds)
2. **Review changelog** — look for breaking changes
3. **Test locally** if uncertain:
   ```bash
   git fetch origin pull/PR_NUMBER/head:dependabot-test
   git checkout dependabot-test
   pip install -e ".[dev]"
   pytest tests/
   ```
4. **Merge** if safe, or **request changes** if breaking

### Handling Major Updates

For semver-major updates (e.g., `numpy 1.x → 2.x`):
- Dependabot will **not** auto-merge
- Maintainers must **manually review** and test
- Update any incompatible code
- Consider pinning to last compatible version if needed

## Code Style

- **Python Formatter**: Black (line length 88)
- **Python Linter**: Ruff (with standard rules)
- **C/C++ Formatting**: astyle or clang-format (project-standard)
- **Docstrings**: Doxygen style for C/C++; NumPy style for Python

## Commit Messages

Follow conventional commits:
```
type(scope): short description

Longer description if needed.

Fixes #ISSUE_NUMBER
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `deps`

## Pull Request Process

1. **Fill out the PR template** (if available)
2. **Link related issues** (e.g., `Fixes #123`)
3. **Ensure CI passes** on all platforms (Linux, Windows, macOS)
4. **At least one maintainer** must approve
5. **Squash and merge** (or merge commit) after review