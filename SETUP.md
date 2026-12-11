# Local setup (macOS)

How to prepare a Mac to run the Nextflow pipelines in this repo, starting from a new machine. Written from the setup done on an Apple Silicon Mac (macOS 26, 16 GB RAM).

Versions used: Homebrew 7.0.20, OpenJDK 21.0.13.1, Nextflow 26.10.7, GitHub CLI 2.106.1, Docker Engine 29.10.1 (Docker Desktop), Git 2.50.1.

Allow about 30 minutes and 10 GB of free disk space (more once pipeline container images are pulled). You need an administrator account, because Homebrew and Docker Desktop ask for your Mac password.

## What runs where

| Work | Where | Why |
| --- | --- | --- |
| Test profile and small subsets | Your Mac | Uses a tiny reference and small FASTQ files. |
| Kang data (Cell Ranger on the full human reference) | AWS virtual machine | Cell Ranger needs at least 64 GB of RAM (128 GB recommended) with a human reference. A 16 GB Mac can't run it. |
| Notebooks (Part B) | Your Mac | They start from the merged `.h5ad` file the pipeline writes. |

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

Only needed if you are starting a new repo. This is the current layout of `nf-scrna-de`. Later days add files generated by the nf-core tools (`nextflow_schema.json`, `modules.json`, `assets/schema_input.json`).

```bash
mkdir nf-scrna-de && cd nf-scrna-de
mkdir -p workflows modules/nf-core assets conf bin tests docs analysis/figures .github/workflows
mkdir -p modules/local/{soupx,scdblfinder,assign_donors,qc_metrics,merge_h5ad}
touch main.nf nextflow.config workflows/scrna_preprocess.nf conf/base.config conf/modules.config \
      conf/test.config .github/workflows/ci.yml analysis/environment.yml
touch modules/local/{soupx,scdblfinder,assign_donors,qc_metrics,merge_h5ad}/main.nf
touch modules/nf-core/.gitkeep bin/.gitkeep tests/.gitkeep docs/.gitkeep analysis/figures/.gitkeep
printf 'library,fastq_1,fastq_2,condition\n' > assets/samplesheet.csv
printf 'work/\n.nextflow*\nresults/\n.DS_Store\n' > .gitignore
# write a README.md, then:
git init -b main
git add -A
git commit -m "Initial project structure and placeholder README"
gh repo create nf-scrna-de --public --source=. --remote=origin --push
```

## Tools later days need

Not needed for Day 1. Install each when its day comes, and add the exact commands you used here.

| Tool | Needed from | Used for |
| --- | --- | --- |
| nf-core tools | Day 5 | `nf-core pipelines create`, installing nf-core modules |
| `seqtk` | Day 3 | Making a small subset of the FASTQ files |
| FastQC | Day 3 | Running read QC by hand before using it in the pipeline |
| `samtools` | Day 6 | Looking inside Cell Ranger's BAM output |
| Cell Ranger | Day 2 download, Day 6 use | Download from 10x after accepting their licence. Don't publish the image or files. |
| conda or mamba | Day 13 | Building the notebook environment in `analysis/environment.yml` |
| nf-test | Day 11 | Testing modules and the pipeline |

## Running on an AWS virtual machine

The full Kang data needs more memory than a laptop has, so Day 7 (the Kang subset) and Day 12 (the full run) use a cloud virtual machine. A virtual machine is billed for every hour it exists in a running state, and its disk is billed until you delete it, so the last step below matters.

The sizes and settings here are starting points from the plan's requirements (at least 64 GB of RAM). Check current prices and instance types on the AWS pricing pages before you launch anything.

### 1. Account and cost safety (do this first)

1. Create an AWS account at <https://aws.amazon.com>. This needs a payment card.
2. Turn on multi-factor authentication for the root user, then create a normal IAM user for daily work and sign in with that instead of root.
3. Create a budget alert: Billing and Cost Management > Budgets > Create budget. Pick a monthly cost budget with an amount you're comfortable with, and add an email alert at 50% and 100%.

### 2. Launch the machine

In the EC2 console, choose a region close to you and select Launch instance:

- **Image:** Ubuntu Server 24.04 LTS.
- **Instance type:** a memory-optimised type with at least 64 GB of RAM, such as `r6i.2xlarge` (64 GB), or `r6i.4xlarge` (128 GB, the 10x recommendation). Use the smaller one for the Day 7 subset and the larger one if the full run is slow or runs out of memory.
- **Key pair:** create a new one, download the `.pem` file and keep it safe. Then run `chmod 400 ~/Downloads/your-key.pem`.
- **Network:** allow SSH (port 22) from **My IP** only, not from anywhere.
- **Storage:** start with a 300 GB `gp3` volume and check it against the size of your downloaded FASTQ files, the reference and the work directory. Nextflow's `work/` folder can be several times larger than the inputs.

### 3. Connect

Copy the instance's public IP address from the console, then:

```bash
ssh -i ~/Downloads/your-key.pem ubuntu@<public-ip>
```

The public IP changes each time you stop and start the machine.

### 4. Install the tools on the VM

```bash
sudo apt-get update
sudo apt-get install -y openjdk-21-jre-headless git tmux unzip

# Docker
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker ubuntu
# log out and back in so the group change applies, then check:
docker run hello-world

# Nextflow
curl -s https://get.nextflow.io | bash
sudo mv nextflow /usr/local/bin/
nextflow -version
```

### 5. Get the pipeline and the data onto the VM

```bash
git clone https://github.com/maanasa-kaza/nf-scrna-de.git
cd nf-scrna-de
```

For the 10x reference and FASTQ files, either download them directly on the VM (fastest, because the VM's connection is faster than yours), or copy them from your Mac:

```bash
rsync -avP -e "ssh -i ~/Downloads/your-key.pem" local_folder/ ubuntu@<public-ip>:~/data/
```

### 6. Run with `tmux` and `-resume`

Run inside `tmux` so the job keeps going if your connection drops:

```bash
tmux new -s nf
nextflow run . -profile docker -resume   # add your own --input, --outdir and reference parameters
```

Detach with Ctrl+B then D, and reattach later with `tmux attach -t nf`. If a run fails, run the same command again. `-resume` reuses the steps that already finished.

Add `-with-report -with-timeline -with-dag` to record run times, which the plan asks you to quote in the README.

### 7. Copy the results back

From your Mac:

```bash
rsync -avP -e "ssh -i ~/Downloads/your-key.pem" ubuntu@<public-ip>:~/nf-scrna-de/results/ ./results/
```

### 8. Stop the bill

- **Stop** the instance in the EC2 console to pause compute charges. The disk keeps its data but is still billed.
- **Terminate** the instance when you're done with it. This deletes the machine and, by default, its root disk. Check the Volumes page afterwards for any leftover volumes, and delete them.
- Write down the instance type, the run time and the cost for the README.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `docker: Cannot connect to the Docker daemon` | Start Docker Desktop and wait until it says the engine is running. |
| `nextflow: command not found` | Open a new terminal, or run the PATH commands from the Homebrew installer. |
| `brew: command not found` after installing | Run the "Next steps" commands the Homebrew installer printed, then open a new terminal. |
| `sudo: a password is required` during `brew install --cask ...` | Use the formula version of the package, or run the command in your own terminal where you can type the password. |
| `ssh -T git@github.com` says `Permission denied (publickey)` | The key isn't added to GitHub, or ssh isn't using it. Repeat step 5b. |
| `gh auth login` asks for a token | You picked the token option. Press Ctrl+C and rerun, choosing the web browser option. |
| Container steps crash or are killed | Docker ran out of memory. Raise the limit in Docker Desktop > Settings > Resources. On the VM, use a larger instance. |
| `Permission denied (publickey)` when connecting to the VM | Use `chmod 400` on the `.pem` file, the username `ubuntu`, and the current public IP. |
| `docker: permission denied` on the VM | Log out and back in after `usermod -aG docker ubuntu`. |
