# `git-hypocrite` — Packaged Python CLI Guide

A native Git subcommand that audits your repository's stated engineering principles (`README.md`, `CONTRIBUTING.md`, `ARCHITECTURE.md`, `AGENTS.md`) against recent git commits and diffs to flag cognitive dissonance.

---

## 1. Project Directory Structure

Organize the project using the standard `src` layout so it can be cleanly packaged and installed globally (e.g., via `pipx` or `uv tool install`):

```text
git-hypocrite/
├── pyproject.toml
├── README.md
└── src/
    └── git_hypocrite/
        ├── __init__.py
        └── cli.py
```

---

## 2. `pyproject.toml`

This configuration uses `hatchling` as the build backend and registers the `git-hypocrite` console script entry point. Because Git automatically recognizes any executable on your `$PATH` prefixed with `git-`, installing this package allows you to run `git hypocrite` directly as a native Git subcommand.

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "git-hypocrite"
version = "0.1.0"
description = "A CLI linter that audits your git commits against your repository's stated ideals."
readme = "README.md"
requires-python = ">=3.10"
license = { text = "MIT" }
authors = [
    { name = "Your Name", email = "you@example.com" }
]
keywords = ["git", "cli", "linter", "llm", "cognitive-dissonance", "developer-tools"]
classifiers = [
    "Development Status :: 3 - Alpha",
    "Environment :: Console",
    "Intended Audience :: Developers",
    "License :: OSI Approved :: MIT License",
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3.10",
    "Programming Language :: Python :: 3.11",
    "Programming Language :: Python :: 3.12",
    "Topic :: Software Development :: Quality Assurance",
    "Topic :: Software Development :: Version Control :: Git",
]
dependencies = [
    "typer>=0.12.0",
    "rich>=13.7.0",
    "litellm>=1.40.0",
    "pydantic>=2.7.0",
]

[project.scripts]
git-hypocrite = "git_hypocrite.cli:app"

[tool.hatch.build.targets.wheel]
packages = ["src/git_hypocrite"]
```

---

## 3. Package Code

### `src/git_hypocrite/__init__.py`

```python
"""git-hypocrite: Audit your git commits against your repo's stated ideals."""

__version__ = "0.1.0"
```

### `src/git_hypocrite/cli.py`

```python
import subprocess
from pathlib import Path
import typer
from rich.console import Console
from rich.panel import Panel
from rich.table import Table
from pydantic import BaseModel, Field
from litellm import completion
from git_hypocrite import __version__

app = typer.Typer(
    name="git-hypocrite",
    help="Audit your git commits against your repo's stated ideals.",
    add_completion=False,
)
console = Console()


class Contradiction(BaseModel):
    stated_principle: str = Field(description="Quote or summary from the docs")
    actual_behavior: str = Field(description="What the recent commits/diffs actually did")
    commit_hash: str = Field(description="Relevant commit hash")
    severity: str = Field(description="Low, Medium, or High")
    roast: str = Field(description="Short, sharp observation on the cognitive dissonance")


class AuditReport(BaseModel):
    hypocrisy_score: int = Field(description="0 to 100 score of cognitive dissonance")
    contradictions: list[Contradiction]


def version_callback(value: bool) -> None:
    if value:
        console.print(f"git-hypocrite v{__version__}")
        raise typer.Exit()


def run_git(args: list[str], repo_path: Path) -> str:
    result = subprocess.run(
        ["git", *args],
        cwd=repo_path,
        capture_output=True,
        text=True,
        check=True,
    )
    return result.stdout.strip()


def gather_context(repo_path: Path, commit_count: int) -> tuple[str, str]:
    doc_candidates = ["README.md", "CONTRIBUTING.md", "ARCHITECTURE.md", "AGENTS.md"]
    docs_text = []
    for doc in doc_candidates:
        doc_file = repo_path / doc
        if doc_file.exists():
            content = doc_file.read_text(encoding="utf-8", errors="ignore")[:4000]
            docs_text.append(f"--- {doc} ---\n{content}")

    if not docs_text:
        raise FileNotFoundError(
            "No documentation files (README.md, CONTRIBUTING.md, etc.) found to extract principles."
        )

    git_log = run_git(
        ["log", f"-n {commit_count}", "--stat", "--pretty=format:%h | %an | %s"],
        repo_path,
    )

    # Safely handle repos with fewer commits than commit_count
    total_commits = int(run_git(["rev-list", "--count", "HEAD"], repo_path))
    diff_depth = min(commit_count, 5, max(total_commits - 1, 0))
    if diff_depth > 0:
        git_diff = run_git(["diff", f"HEAD~{diff_depth}..HEAD", "--unified=1"], repo_path)[:8000]
    else:
        git_diff = run_git(["show", "HEAD", "--unified=1"], repo_path)[:8000]

    return "\n\n".join(docs_text), f"RECENT COMMITS:\n{git_log}\n\nRECENT DIFF SAMPLE:\n{git_diff}"


@app.command()
def audit(
    repo: Path = typer.Argument(Path("."), help="Path to the git repository"),
    commits: int = typer.Option(10, "--commits", "-n", help="Number of recent commits to inspect"),
    model: str = typer.Option(
        "gpt-4o-mini",
        "--model",
        "-m",
        help="LiteLLM model string (e.g. ollama/llama3.1, claude-3-5-sonnet-20240620)",
    ),
    fail_above: int | None = typer.Option(
        None,
        "--fail-above",
        help="Exit with code 1 if hypocrisy score exceeds this threshold (useful for CI)",
    ),
    version: bool = typer.Option(
        None,
        "--version",
        "-v",
        callback=version_callback,
        is_eager=True,
        help="Show version and exit.",
    ),
) -> None:
    """Compare your repository's stated engineering values against recent git activity."""
    repo = repo.resolve()
    if not (repo / ".git").exists():
        console.print(f"[bold red]Error:[/bold red] {repo} is not a git repository.")
        raise typer.Exit(code=1)

    with console.status("[bold cyan]Reading your noble intentions and messy git history...[/bold cyan]"):
        try:
            principles, evidence = gather_context(repo, commits)
        except Exception as e:
            console.print(f"[bold red]Failed to gather repo data:[/bold red] {e}")
            raise typer.Exit(code=1)

        prompt = f"""
You are a cynical senior staff engineer auditing a repository for cognitive dissonance.
Compare the repository's STATED PRINCIPLES (from its documentation) against its ACTUAL RECENT ACTIVITY (commits and diffs).

Look for contradictions such as:
- Claiming "zero dependencies" or "minimalism" while adding heavy libraries.
- Preaching "100% test coverage" or "TDD" while committing code with zero test changes.
- Claiming "clean architecture" or "strict typing" while introducing `# type: ignore`, `any`, or giant monolithic functions.
- Violating their own commit message guidelines or style rules.

STATED PRINCIPLES:
{principles}

ACTUAL RECENT ACTIVITY:
{evidence}
"""
        try:
            response = completion(
                model=model,
                messages=[{"role": "user", "content": prompt}],
                response_format=AuditReport,
            )
            report = AuditReport.model_validate_json(response.choices[0].message.content)
        except Exception as e:
            console.print(f"[bold red]LLM audit failed:[/bold red] {e}")
            raise typer.Exit(code=1)

    color = "green" if report.hypocrisy_score < 30 else "yellow" if report.hypocrisy_score < 70 else "red"
    console.print(
        Panel(
            f"[bold {color}]Hypocrisy Score: {report.hypocrisy_score}/100[/bold {color}]",
            title="[bold]git-hypocrite Audit[/bold]",
            expand=False,
        )
    )

    if not report.contradictions:
        console.print("[green]Impressive. Your commits actually match your documentation.[/green]")
    else:
        table = Table(show_header=True, header_style="bold magenta", show_lines=True)
        table.add_column("Commit", style="cyan", width=10)
        table.add_column("Stated Principle", style="green")
        table.add_column("Actual Behavior", style="red")
        table.add_column("The Verdict", style="italic")

        for item in report.contradictions:
            table.add_row(
                item.commit_hash,
                item.stated_principle,
                item.actual_behavior,
                f"[{item.severity}] {item.roast}",
            )

        console.print(table)

    if fail_above is not None and report.hypocrisy_score > fail_above:
        console.print(
            f"[bold red]CI Gate Failed:[/bold red] Hypocrisy score ({report.hypocrisy_score}) exceeded threshold ({fail_above})."
        )
        raise typer.Exit(code=1)


if __name__ == "__main__":
    app()
```

---

## 4. `README.md` (For Your Repository)

```markdown
# git-hypocrite

A native Git subcommand that audits your repository's stated engineering values (`README.md`, `CONTRIBUTING.md`, etc.) against your actual git commits and diffs—exposing developer cognitive dissonance in your terminal.

## Installation

Install globally in an isolated environment using `pipx` or `uv`:

```bash
# Using uv
uv tool install .

# Or using pipx
pipx install .

# Or editable install during local development
pip install -e .
```

## Usage

Once installed on your `$PATH`, Git automatically recognizes `git-hypocrite` as a native subcommand:

```bash
# Audit the current repository (defaults to OpenAI gpt-4o-mini)
export OPENAI_API_KEY="sk-..."
git hypocrite

# Audit a specific repository and inspect the last 20 commits
git hypocrite /path/to/repo --commits 20

# Use a 100% local LLM via Ollama (no API key required)
git hypocrite --model ollama/llama3.1

# Fail CI if hypocrisy score exceeds 50
git hypocrite --fail-above 50
```
```

---

## 5. Quick Setup Commands

Run these commands to scaffold and install the packaged tool locally:

```bash
mkdir -p git-hypocrite/src/git_hypocrite
cd git-hypocrite
touch pyproject.toml README.md src/git_hypocrite/__init__.py src/git_hypocrite/cli.py
# (Populate the files above, then install in editable mode)
python -m venv .venv
source .venv/bin/activate
pip install -e .

# Verify it works as a native git subcommand
git hypocrite --version
```
