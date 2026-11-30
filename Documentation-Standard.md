# Documentation standard

Keep the [README](https://github.com/Kennatris/weight-space-programming/blob/main/README.md) short and visual. Use [PROJECT.md](https://github.com/Kennatris/weight-space-programming/blob/main/PROJECT.md) for the public research overview, [Index.md](https://github.com/Kennatris/weight-space-programming/blob/main/Index.md) for navigation and [docs/README.md](https://github.com/Kennatris/weight-space-programming/wiki/Home) for technical references. Record decisions in [DECISIONS.md](https://github.com/Kennatris/weight-space-programming/blob/main/DECISIONS.md), planned work in [Todo/Tasks.md](https://github.com/Kennatris/weight-space-programming/issues) and completed checks in [docs/Testing/Evidence.md](https://github.com/Kennatris/weight-space-programming/wiki/Evidence).

Add the project YAML fields `date`, `updated`, `project_id`, `project_title`, `title`, `topic`, `type`, `tags` and `status` to new project and research notes. Preserve creation dates and update `updated` on substantive edits. The landing README, gallery and GitHub templates keep their reader-facing format.

Record what was planned, what ran on synthetic fixtures and what was measured with a real checkpoint. Cite source revisions for reproducible experiments. Describe the affected decision and evidence when a research assumption changes.

Run the documentation check from the repository root with Python 3.10 or later.

```bash
python3 .github/scripts/check-project-docs.py
```

The check covers required files and local links, including relative media paths. GitHub Actions also runs it for pull requests into `main`. [Project standard](https://github.com/Kennatris/weight-space-programming/blob/main/.github/project-standards.json)
