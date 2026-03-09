# Contributing

Testing Locally:

```shell
asdf plugin test <plugin-name> <plugin-url> [--asdf-tool-version <version>] [--asdf-plugin-gitref <git-ref>] [test-command*]

# TODO: adapt this
asdf plugin test helm-secrets-post-renderer https://github.com/moveaxlab/asdf-helm-secrets-post-renderer.git "helm secrets --help"
```

Tests are automatically run in GitHub Actions on push and PR.
