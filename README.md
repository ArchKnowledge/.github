# .github

Deployment, organisation profile and default community files for ArchKnowledge.

- `.github/workflows/deploy-site.yml`: reusable workflow that builds the website from Architecture-Knowledge-Graph and pushes it to [archknowledge.github.io](https://github.com/ArchKnowledge/archknowledge.github.io). Started by the workflow `publish-site` in Architecture-Knowledge-Graph, after every change of its `main` branch or by hand. It receives that repository's site token, so change it only through a reviewed pull request.
- `profile/README.md` is shown on https://github.com/ArchKnowledge.
- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md` and `SECURITY.md` apply to every ArchKnowledge repository that has no file of its own.

Structure of the organisation: `00-system/governance/organisation-structure.md` in Architecture-Knowledge-Graph.
