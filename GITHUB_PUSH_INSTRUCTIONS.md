# GitHub Push Authentication Instructions

This document provides instructions on how to solve authentication issues when pushing to GitHub in a non-interactive environment.

## The Problem

When you try to push to a GitHub repository using an HTTPS remote URL in a non-interactive environment, you might encounter an authentication error like this:

```
fatal: could not read Username for 'https://github.com': No such device or address
```

This happens because `git` is trying to prompt for a username and password, but it can't in a non-interactive shell.

## The Solution: Use SSH Authentication

The recommended solution is to use SSH authentication instead of HTTPS. SSH uses a key pair to authenticate you with GitHub, which is more secure and avoids the need for passwords.

### Steps to Switch to SSH Authentication

1.  **Check for an existing SSH key:**
    You can check for an existing SSH key by running:
    ```bash
    ls -al ~/.ssh
    ```
    If you see files named `id_rsa.pub` or `id_ed25519.pub`, you already have an SSH key.

2.  **Generate a new SSH key (if you don't have one):**
    If you don't have an SSH key, you can generate one by following the instructions in the [GitHub documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

3.  **Add your SSH key to your GitHub account:**
    You need to add your SSH public key to your GitHub account. You can find instructions on how to do this in the [GitHub documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

4.  **Change the remote URL to use SSH:**
    Once you have an SSH key set up and added to your GitHub account, you can change the remote URL of your repository to use SSH.

    The command to do this is:
    ```bash
    git remote set-url origin git@github.com:YOUR_USERNAME/YOUR_REPOSITORY.git
    ```
    For this project, the command is:
    ```bash
    git remote set-url origin git@github.com:hernad/gemini_playground.git
    ```

5.  **Push your changes:**
    After changing the remote URL, you can push your changes using the standard `git push` command:
    ```bash
    git push -u origin main
    ```
