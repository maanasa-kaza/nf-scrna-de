# Local setup (macOS, Apple Silicon)

How this machine was prepared to run the Nextflow pipelines in this repo. Follow these steps to repeat it on a fresh Mac.

Versions used: Homebrew 7.0.20, OpenJDK 21.0.13.1, Nextflow 26.10.7, GitHub CLI 2.106.1, Docker Engine 29.10.1 (Docker Desktop), Git 2.50.1.

## 1. Install Docker Desktop

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and start it. Check the engine is running:

```bash
docker info | grep "Server Version"
```

Docker Desktop's default memory limit was about 7.7 GB. Raise it (Settings > Resources) if later steps such as Scanpy or DESeq2 run out of memory.

## 2. Install Homebrew

Run the official installer from <https://brew.sh>. It asks for your Mac password, so it has to be run in your own terminal:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

At the end it prints "Next steps" commands that add Homebrew to your PATH. Run those, then open a new terminal and check:

```bash
brew --version
```

## 3. Install Java, Nextflow and the GitHub CLI

```bash
brew install openjdk@21 nextflow gh
```

Notes:

- `brew install --cask temurin@21` failed because the macOS installer needs `sudo`, which an automated shell can't provide. The `openjdk@21` formula installs without `sudo`.
- Nextflow 26.10 needs no `NXF_SYNTAX_PARSER` setting. That variable is only needed on versions before 26.04.

Check the install:

```bash
nextflow -version
```

## 4. Smoke-test Nextflow and Docker

```bash
mkdir -p /tmp/nf-hello && cd /tmp/nf-hello

# Nextflow and Java only
nextflow run hello

# Nextflow and Docker together
nextflow run hello -with-docker ubuntu:22.04
```

Both runs should end with `[SUCCESS] completed=4 failed=0`.

## 5. Log in to GitHub

Add your SSH key to GitHub first (Settings > SSH and GPG keys). Test it:

```bash
ssh -T git@github.com
```

Then log in with the CLI, which is needed to create repositories:

```bash
gh auth login
```

Choose: GitHub.com, SSH, then **Login with a web browser**. The other option, "Paste an authentication token", asks for a personal access token and isn't needed.

## 6. Create the project and push it to GitHub

```bash
mkdir nf-scrna-de && cd nf-scrna-de
mkdir -p workflows modules/local bin conf assets containers tests .github/workflows
touch main.nf nextflow.config workflows/scrna_de.nf conf/base.config conf/test.config \
      assets/samplesheet.csv .github/workflows/ci.yml
touch modules/local/{qc_filter,merge,normalise_integrate,cluster_annotate,pseudobulk,deseq2,report}.nf
touch bin/.gitkeep containers/.gitkeep tests/.gitkeep
printf 'work/\n.nextflow*\nresults/\n.DS_Store\n' > .gitignore
# write a README.md, then:
git init -b main
git add -A
git commit -m "Initial project structure and placeholder README"
gh repo create nf-scrna-de --public --source=. --remote=origin --push
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `docker: Cannot connect to the Docker daemon` | Start Docker Desktop and wait for it to say it is running. |
| `nextflow: command not found` | Open a new terminal, or run the PATH commands from the Homebrew installer. |
| `sudo: a password is required` during `brew install --cask ...` | Use the formula version of the package, or run the command in your own terminal where you can type the password. |
| `gh auth login` asks for a token | You picked the token option. Press Ctrl+C and rerun, choosing the web browser option. |
