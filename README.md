# `git-hypocrite`

> *"We value clean, well-tested, zero-dependency code."* — `README.md`  
> *"wip: quick hack, fix tests later, added 3 packages"* — `git log -n 1`

**`git-hypocrite`** is a native Git subcommand that exposes developer cognitive dissonance. It compares your repository's stated engineering principles (`README.md`, `CONTRIBUTING.md`, `ARCHITECTURE.md`, `AGENTS.md`) against your actual commit history and code diffs, delivering a blunt terminal audit of where your actions contradict your ideals.

---

## Why Cognitive Dissonance?

In psychology, **cognitive dissonance** is the mental friction caused by holding two conflicting beliefs, or acting in a way that contradicts your stated values. Software teams experience this daily:

* **Aspirational Documentation vs. Deadline Reality:** Writing *"100% test coverage required"* in `CONTRIBUTING.md` while merging hotfixes with zero tests at 4:55 PM on a Friday.
* **Minimalism vs. Dependency Bloat:** Advertising *"lightweight, zero-dependency architecture"* while silently adding heavy third-party libraries for trivial utilities.
* **Rationalized Technical Debt:** Leaving `# TODO: temporary workaround` comments that quietly survive across dozens of releases.

Rather than quietly letting documentation rot into fiction, `git-hypocrite` surfaces the contradiction directly in your CLI—creating just enough productive discomfort to either fix the code or update the docs to tell the truth.

---

## Installation

Because Git automatically treats any executable on your `$PATH` prefixed with `git-` as a native subcommand, installing `git-hypocrite` lets you invoke it as `git hypocrite`.

```bash
# Recommended: Install globally in an isolated environment via uv
uv tool install git-hypocrite

# Or via pipx
pipx install git-hypocrite

# Or install from local source in editable mode
git clone https://github.com/yourusername/git-hypocrite.git
cd git-hypocrite
pip install -e .
```

---

## Usage

### 1. Configure an LLM Provider
`git-hypocrite` uses [LiteLLM](https://docs.litellm.ai/), supporting OpenAI, Anthropic, Gemini, or 100% local models via Ollama:

```bash
# Option A: OpenAI (default: gpt-4o-mini)
export OPENAI_API_KEY="sk-..."

# Option B: Anthropic
export ANTHROPIC_API_KEY="sk-ant-..."

# Option C: 100% Local via Ollama (no API key required)
ollama pull llama3.1
```

### 2. Run an Audit

```bash
# Audit the current repository (inspects last 10 commits by default)
git hypocrite

# Audit a specific repo and look deeper into commit history
git hypocrite /path/to/repo --commits 25

# Use a specific cloud or local model
git hypocrite --model claude-3-5-sonnet-20240620
git hypocrite --model ollama/llama3.1

# Enforce a hypocrisy threshold in CI/CD pipelines (exits with code 1 if exceeded)
git hypocrite --fail-above 40
```

---

## Roadmap & Future Cognitive Dissonance Ideas

Want to push the psychological mirror even further? Here are concrete features and extensions planned or open for contribution:

### 1. Rationalization & Excuse Detection (`git-blame` Archaeology)
* **Temporal Dissonance:** Scan code comments (`TODO`, `FIXME`, `HACK`, `temporary`, `quick fix`) paired with `git blame` timestamps. Flag "temporary" workarounds that have remained untouched for 6+ months.
* **Commit Message Rationalization:** Detect defensive or self-justifying commit patterns (e.g., *"minor cleanup"*, *"just formatting"*) attached to massive 800-line behavioral diffs.

### 2. Custom Personal & Team Manifestos (`.hypocrite.toml`)
Allow developers or teams to define private engineering vows that aren't necessarily in a public `README.md`:
```toml
[principles]
max_function_lines = 40
never_push_to_main = true
require_tests_on_feature_commits = true
personal_vows = [
    "I will not introduce new dependencies without removing an old one.",
    "I will write meaningful commit messages instead of 'fix' or 'wip'."
]
```

### 3. Deterministic Offline Heuristics (`--offline` Mode)
Run fast, zero-LLM checks using pure local repository metrics before or alongside AI analysis:
* **Test-to-Code Ratio Drift:** Compare the ratio of lines changed in `tests/` vs. `src/` against claims of "TDD" or "strict testing."
* **Dependency Delta Check:** Flag additions to `pyproject.toml`, `package.json`, or `Cargo.toml` when docs mention "zero-dependency" or "minimal."
* **Type-Escape Hatch Counter:** Track spikes in `# type: ignore`, `Any`, `@ts-ignore`, or `unsafe` blocks.

### 4. Dual-Resolution Output ("Fix Code" vs. "Admit It")
In psychology, people resolve cognitive dissonance in one of two ways: **changing their behavior** or **changing their beliefs**. Add an interactive `--resolve` flag that offers two concrete patches:
1. **The Integrity Fix:** Actionable tasks to bring the code back in line with the docs.
2. **The Honesty Patch:** A generated `git diff` for `README.md` that rewrites your aspirational claims to match how you actually code (e.g., changing *"Production-grade, strictly typed"* to *"Move-fast prototype held together by `# type: ignore`"*).

### 5. Author-Level Dissonance Profiles (`--author`)
Compare an individual contributor's PR review comments (where they preach best practices to teammates) against their own committed code—surfacing the gap between the rules we enforce on others and the shortcuts we grant ourselves.

---

## Contributing

Contributions are welcome! Just make sure to run `git hypocrite` on your branch before opening a pull request—and be prepared to explain yourself.

## License

MIT
