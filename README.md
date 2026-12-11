# homebrew-tap

Homebrew casks for my command-line tools. They are published here by each
tool's release workflow, so don't edit them by hand.

```sh
brew install leeclarkuk/tap/stevedore
brew install leeclarkuk/tap/lift
brew install leeclarkuk/tap/kubectl-lift
```

| Tool | What it does |
| --- | --- |
| [Stevedore](https://github.com/leeclarkuk/Stevedore) | Converts Docker Compose files into Kubernetes manifests |
| [Lift](https://github.com/leeclarkuk/Lift) | Finds risky Kubernetes RBAC and who can effectively do what |
| kubectl-lift | Lift as a kubectl plugin, run as `kubectl lift` |

Casks are for macOS. On Linux, download a binary from each tool's
releases page.
