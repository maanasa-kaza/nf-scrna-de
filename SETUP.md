# Local setup (macOS)

How to prepare a Mac to run the Nextflow pipelines in this repo, starting from a new machine. Written from the setup done on an Apple Silicon Mac (macOS 26, 16 GB RAM).

Versions used: Homebrew 7.0.20, OpenJDK 21.0.13.1, Nextflow 26.10.7, GitHub CLI 2.106.1, Docker Engine 29.10.1 (Docker Desktop), Git 2.50.1.

Allow about 30 minutes and 10 GB of free disk space (more once pipeline container images are pulled). You need an administrator account, because Homebrew and Docker Desktop ask for your Mac password.

## 1. Install Homebrew

Homebrew is the package manager used for the next steps. Run the official installer from <https://brew.sh> in your own terminal, because it asks for your Mac password:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

On a new Mac the installer also installs the Xcode Command Line Tools, which include `git`. This can take several minutes.

At the end it prints "Next steps" commands that add Homebrew to your PATH. Run them, then open a new terminal and check:

```bash
brew --version
git --version
```

On Apple Silicon, Homebrew lives in `/opt/homebrew`. On an Intel Mac it lives in `/usr/local`.

## 2. Install Docker Desktop

Docker runs each pipeline step in a container.

1. Download Docker Desktop from <https://www.docker.com/products/docker-desktop/>. Choose **Apple Silicon** or **Intel** to match your Mac (Apple menu > About This Mac shows the chip).
2. Open the downloaded `.dmg` and drag Docker into Applications.
3. Open Docker from Applications. Accept the terms, and enter your Mac password when it asks to install its helper tools. Skipping the sign-in is fine.
4. Wait until Docker Desktop reports that the engine is running.

Check it from the terminal:

```bash
docker --version
docker info | grep "Server Version"
```

If `docker info` says it cannot connect to the daemon, Docker Desktop is not running yet.

Docker Desktop's default memory limit was about 7.7 GB. Raise it in Settings > Resources if later steps, such as Scanpy or DESeq2, run out of memory.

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
gh --version
```

## 4. Smoke-test Nextflow and Docker

Docker Desktop must be running.

```bash
mkdir -p /tmp/nf-hello && cd /tmp/nf-hello

# Nextflow and Java only
nextflow run hello

# Nextflow and Docker together
nextflow run hello -with-docker ubuntu:22.04
```

Both runs should end with `[SUCCESS] completed=4 failed=0`. The first run downloads the `hello` pipeline from GitHub, and the second pulls the `ubuntu:22.04` image, so both need an internet connection.

## 5. Set up GitHub access

### 5a. Create an SSH key (skip if the machine already has one)

Check for an existing key:

```bash
ls ~/.ssh/*.pub
```

If nothing is listed, create one (press Enter to accept the default location, and set a passphrase if you want one):

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

### 5b. Add the key to GitHub

Print the public key, copy it, and paste it at <https://github.com/settings/keys> (New SSH key):

```bash
cat ~/.ssh/id_ed25519.pub
```

Test the connection. The first time, answer `yes` to the host fingerprint question:

```bash
ssh -T git@github.com
```

You should see "Hi <username>! You've successfully authenticated".

### 5c. Log in with the GitHub CLI

The SSH key lets you push code. The CLI is also needed to create repositories:

```bash
gh auth login
```

Choose: GitHub.com, SSH, then **Login with a web browser**. Copy the one-time code it shows, paste it on the page that opens, and approve. The other option, "Paste an authentication token", asks for a personal access token and isn't needed.

Check:

```bash
gh auth status
```

### 5d. Tell Git who you are (once per machine)

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

## 6. Get the project

If the repo already exists on GitHub (the usual case on a new machine), clone it:

```bash
git clone git@github.com:maanasa-kaza/nf-scrna-de.git
cd nf-scrna-de
```

Then check the pipeline runs once it has been built:

```bash
nextflow run . -profile test,docker
```

### Creating the project from scratch

Only needed if you are starting a new repo. This is how `nf-scrna-de` was first created:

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
| `docker: Cannot connect to the Docker daemon` | Start Docker Desktop and wait until it says the engine is running. |
| `nextflow: command not found` | Open a new terminal, or run the PATH commands from the Homebrew installer. |
| `brew: command not found` after installing | Run the "Next steps" commands the Homebrew installer printed, then open a new terminal. |
| `sudo: a password is required` during `brew install --cask ...` | Use the formula version of the package, or run the command in your own terminal where you can type the password. |
| `ssh -T git@github.com` says `Permission denied (publickey)` | The key isn't added to GitHub, or ssh isn't using it. Repeat step 5b. |
| `gh auth login` asks for a token | You picked the token option. Press Ctrl+C and rerun, choosing the web browser option. |
| Container steps crash or are killed | Docker ran out of memory. Raise the limit in Docker Desktop > Settings > Resources. |
