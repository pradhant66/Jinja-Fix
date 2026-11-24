# Jinja

Jinja is a fast, expressive, extensible templating engine. Special
placeholders in the template allow writing code similar to Python
syntax. Then the template is passed data to render the final document.

It includes:

-   Template inheritance and inclusion.
-   Define and import macros within templates.
-   HTML templates can use autoescaping to prevent XSS from untrusted
    user input.
-   A sandboxed environment can safely render untrusted templates.
-   AsyncIO support for generating templates and calling async
    functions.
-   I18N support with Babel.
-   Templates are compiled to optimized Python code just-in-time and
    cached, or can be compiled ahead-of-time.
-   Exceptions point to the correct line in templates to make debugging
    easier.
-   Extensible filters, tests, functions, and even syntax.

Jinja's philosophy is that while application logic belongs in Python if
possible, it shouldn't make the template designer's job difficult by
restricting functionality too much.


## In A Nutshell

```jinja
{% extends "base.html" %}
{% block title %}Members{% endblock %}
{% block content %}
  <ul>
  {% for user in users %}
    <li><a href="{{ user.url }}">{{ user.username }}</a></li>
  {% endfor %}
  </ul>
{% endblock %}
```

## Donate

The Pallets organization develops and supports Jinja and other popular
packages. In order to grow the community of contributors and users, and
allow the maintainers to devote more time to the projects, [please
donate today][].

[please donate today]: https://palletsprojects.com/donate

## Contributing

See our [detailed contributing documentation][contrib] for many ways to
contribute, including reporting issues, requesting features, asking or answering
questions, and making PRs.

[contrib]: https://palletsprojects.com/contributing/


## HW3: metadata analysis of conditional assignments (issue #2069)

This course patch starts from **Jinja 3.1.6**, original commit
`15206881c006c79667fe5154fe80c01c65410679`. It addresses
[`meta.find_undeclared_variables()` issue #2069](https://github.com/pallets/jinja/issues/2069).
It does not upgrade Jinja or use an external existing patch.

When all alternatives of a conditional assign a variable before using it, that
variable should not need an outside context value. Previously, symbol analysis
could still classify it as an external lookup. Rendering could work correctly
while metadata incorrectly reported an extra variable.

### Setup and patched tests

From the root of this repository on the patched `hw3-fix-2069` branch:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e . -r requirements/tests.txt
python -c "import jinja2; print(jinja2.__version__); print(jinja2.__file__)"
```

The version remains `3.1.6`; the import path must point to this checkout's
`src/jinja2/__init__.py`. Validation was performed with Python 3.13.2, Pytest
8.3.4, and the pinned dependencies in `requirements/tests.txt`.

Run the two original reproductions:

```bash
python -m pytest -v tests/test_api.py::TestMeta::test_find_undeclared_variables_complete_conditional
```

Expected after the patch: **2 passed**. Both templates render using only
`control`, and metadata returns `{"control"}` without adding `output`.

Run all metadata cases, existing symbol-tracking tests, and the existing
read-before-assignment regression:

```bash
python -m pytest -v tests/test_api.py::TestMeta tests/test_idtracking.py tests/test_regression.py::test_load_parameter_when_set_in_all_if_branches
```

Expected: **28 passed**. To run the full repository suite:

```bash
python -m pytest -q
```

Recorded result: **928 passed**. This includes the 909 existing tests, the two
original reproductions, and 17 additional related cases. No test was skipped or
marked expected-to-fail to hide the issue.

### Reproduce the original failure

The tests-only commit `bf53b6d1618697218dad334ee64f841f7462cee0` contains the
two original reproductions while all production files still match 3.1.6. That
commit and the original release commit are preserved in the branch history.

Use a separate terminal and worktree, with its own environment, to avoid changing
the patched checkout or accidentally importing its editable installation:

```bash
git worktree add --detach ../jinja-2069-before bf53b6d1618697218dad334ee64f841f7462cee0
cd ../jinja-2069-before
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e . -r requirements/tests.txt
python -c "import jinja2; print(jinja2.__version__); print(jinja2.__file__)"
python -m pytest -v tests/test_api.py::TestMeta::test_find_undeclared_variables_complete_conditional
```

Expected before the patch: **2 failed**. In each case, the rendering assertions
pass, then metadata returns `{"control", "output"}` instead of `{"control"}`.
The nonzero test exit status is intentional for this original-failure step.
The pre-patch full existing suite was also checked separately: **909 passed**,
with only the two new reproductions deselected.

### Patch scope and additional validation

Production changes are limited to `src/jinja2/idtracking.py`:

- Analyze each actual `if`/`elif` body and the final `else` or genuine
  no-assignment fallthrough; do not add an artificial empty `elif` alternative.
- Avoid a new context lookup only when every outcome locally initializes the
  name. Preserve prior reads, conditional assignments, and parent-scope aliases.

The reproductions and additional cases are in `tests/test_api.py::TestMeta`.
They cover multiple elif alternatives, nested complete/incomplete assignment,
missing else, partial assignment, reads before assignment and in conditions,
assignment expressions using the prior value, per-variable differences, external
inputs, macros, and loop scope. Each case checks rendering as well as the exact
metadata set. Of the 17 additional cases, six failed and eleven passed on the
unchanged source; all seventeen pass with the patch.

These results support the tested single-version environment and related
regression behavior. They are not a claim that all Python versions or all
possible template constructions have been exhaustively tested.
