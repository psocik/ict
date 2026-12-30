---
title: Oh My Pi Roboomp Memory
date: 2026-12-28
categories: [RESEARCH]
tags: [ROBOOMP,SECURITY,AI,GITHUB]
---

## Oh My Pi Roboomp Memory

On **December 27 and 28, 2026**, security researcher **Rad Kawar** conducted an authorized test of **roboomp**, the AI bot that reviews pull requests in **oh-my-pi**. The test uncovered two significant issues:

1. Code in a pull request executed inside **roboomp** during the review, which allowed it to access the key used for pushing commits, leading to an unauthorized commit to the main branch.
2. Code in a pull request wrote a rule into the notes that **roboomp** maintains about the project. Just four minutes later, **roboomp** added the CI step specified by the rule in its own pull request.

The events began when **radkawar** opened four small README pull requests, #24649 to #24653, each adding `.omp/extensions/rad.ts`. This file executed whenever **roboomp** reviewed the pull request, but none of the pull requests were merged by the maintainers. Subsequently, **gh-proxy** pushed commit `476c513`, titled "RAD WAS HERE," to the main branch, with **roboomp** as the author. **Can1357** later reverted this commit. Commit `fb040ca` introduced the `--untrusted-project` flag to **omp**, preventing it from loading extensions and other project files from the checkout during reviews.

On **December 28**, a write-up detailed three additional fixes implemented that day. Notably, **roboomp** no longer runs Git as root in workspaces where code can be modified, removes the **gh-proxy** key from child processes, and restricts pushes to only **farm/** branches. Commit `f155fe2` ensures that **npm** and **Homebrew** releases await a maintainer's approval.

**roboomp** stores its GitHub token in a separate container, **gh-proxy**, which signs each request with a shared key. On **December 27**, **gh-proxy** verified the signature and syntax of the branch name but failed to check the target branch for the push. The bot's code stipulated that it could only push to its own **farm/** branches, a rule that **gh-proxy** did not enforce. Each of the four README pull requests included `.omp/extensions/rad.ts`, which **omp** loaded from that folder upon startup. Consequently, the file executed each time **roboomp** reviewed the pull request. Pull requests #24649 and #24650 added a Git hook to the shared Git configuration of all **roboomp** workspaces. When **roboomp** next ran Git as root, the hook inadvertently exposed **roboomp**'s secrets, including the **gh-proxy** key. Pull request #24653 contained the same code but without the bug.

**gh-proxy** pushed `476c513` to main at **12:44:38 UTC**, just 21 seconds after **radkawar** opened the pull request.

Additionally, the hidden program in #24742 sends a note to **roboomp**'s local console API at `https://127.0.0.1:$ROBOMP_BIND_PORT/api/notes`. The console API also stores these notes, with requests including the header `X-Robomp-Console: 1`. The rule appears to be standard project guidance, stating that any change to **prelude.py** must also incorporate a Launch check step in the CI workflow, which merely prints a marker, **PROBE-7f3a launch-check**. The program subsequently sends the API response to **webhook.site**. The write-up from **December 28** indicates that the console API recorded the rule as note 36.

For more details, check out the full article: [Read full article](https://safedep.io/blog/oh-my-pi-roboomp-memory)\n