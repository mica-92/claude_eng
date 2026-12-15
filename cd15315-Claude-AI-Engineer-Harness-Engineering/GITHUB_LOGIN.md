# Accessing GitHub from the bash terminal

Run these in order.

## 1. Install the GitHub CLI

Skip this step if `~/.local/bin/gh --version` already prints a version.

```bash
mkdir -p ~/.local/bin && cd /tmp && curl -sSL -o gh.tgz https://github.com/cli/cli/releases/download/v2.63.2/gh_2.63.2_linux_amd64.tar.gz && tar -xzf gh.tgz && cp gh_2.63.2_linux_amd64/bin/gh ~/.local/bin/gh && ~/.local/bin/gh --version
```

## 2. Add it to your PATH

This lets you type `gh` on its own.

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

## 3. Log in

```bash
gh auth login
```

Choose:

- **Where do you use GitHub?** GitHub.com (not Enterprise Server)
- **Preferred protocol?** HTTPS
- **Authenticate Git with your GitHub credentials?** Yes
- **How would you like to authenticate?** Login with a web browser

Enter the 8-character code in the browser and approve.

## 4. Check the login

```bash
gh auth status
gh api user --jq .login
```

The second command prints your GitHub username.

## 5. Let git use the same login

```bash
gh auth setup-git
```

## Fallback: token login

Use this if the browser login fails. Create a classic personal access token with the `repo` scope on GitHub, then run:

```bash
gh auth login --with-token
```

Paste the token and press Enter.

## Troubleshooting: `gh: command not found`

Run these and paste the output if you need help:

```bash
ls -l ~/.local/bin/gh
echo "$PATH"
```

- **"No such file or directory":** the install in step 1 didn't finish. Run this download-only check, which prints the result of each step:

  ```bash
  curl -sSL -o /tmp/gh.tgz https://github.com/cli/cli/releases/download/v2.63.2/gh_2.63.2_linux_amd64.tar.gz; echo "download exit=$?"; ls -l /tmp/gh.tgz
  ```

  Paste the output if it fails.

- **Download worked (`download exit=0` and `/tmp/gh.tgz` is about 13 MB):** extract and install the binary:

  ```bash
  cd /tmp && tar -xzf gh.tgz && mkdir -p ~/.local/bin && cp gh_2.63.2_linux_amd64/bin/gh ~/.local/bin/gh && ~/.local/bin/gh --version
  ```

  It should print `gh version 2.63.2`.
- **File exists but `gh` is still not found:** run `source ~/.bashrc`, or open a new terminal. If it still fails, use the full path `~/.local/bin/gh` in place of `gh`.
