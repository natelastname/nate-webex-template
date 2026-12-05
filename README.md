# WebExtension Copier template

Generate a WXT + TypeScript browser extension for Chromium and Firefox. The starter includes a vanilla popup, typed background RPC, a command dispatcher, on-demand script injection, local storage, and example keyboard and context-menu commands. It intentionally starts with broad permissions for private productivity extensions; narrow them before public distribution.

## Generate a project

Install Copier with `uv tool install copier`, then run:

```sh
copier copy --defaults --data name=my-extension --vcs-ref main \
  gh:natelastname/nate-webex-template ./my-extension
cd my-extension
pnpm install
pnpm dev
```

The required `name` becomes the npm package and extension name. Pass `--data 'description=My browser tool'` to override the default description. Omit `--defaults` to answer the questions interactively. Node.js and pnpm must already be installed. See the generated README for development, builds, architecture, and permission guidance.

Commit the generated `.copier-answers.yml` with the project. From a clean working tree, run `copier update --vcs-ref main` to apply later template changes.

Add this entry to `proj-dumper-templates` to create a project from Emacs:

```emacs-lisp
("WebExtension" "gh:natelastname/nate-webex-template" "main")
```

The template only renders project files. `proj-dumper` handles Git initialization, the first commit, and optional GitHub publication.
