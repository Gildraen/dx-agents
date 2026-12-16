# dx-agents

`Gildraen/dx-agents` is the canonical producer of shared, client-neutral
instructions, agents and skills for Gildraen repositories. Resources are
consumed from a local Git checkout at a fixed commit SHA, tracked by a SemVer
tag. The repository does not install tools or require the DX Dev Container Feature.

## Resources

- [AGENTS.md](AGENTS.md) is the shared bootstrap. It loads the baseline and Git
  instructions and defines hierarchy, resource selection and delegation.
- [instructions/base.md](instructions/base.md) and
  [instructions/git.md](instructions/git.md) contain the cross-role rules;
  `instructions/base.md` is also the canonical source for shared repository
  conventions.
- `agents/*.agent.md` contains roles with client-neutral `name` and
  `description` metadata.
- `skills/*/SKILL.md` contains bounded workflows. Each skill links to its
  owning role, which links back to the skill. See [skills/README.md](skills/README.md).

Project-specific resources remain in the consumer's `.agents/agents/` and
`.agents/skills/`. They are additive to the shared resources, not copies of
them. The `dx-*` role names and relative links are stable within the checkout.

## Worktrees

Use a task-specific worktree under `<main-worktree>/tmp/worktree/<task-slug>`
for repository changes. The root `.gitignore` excludes this directory; see
[instructions/git.md](instructions/git.md) for the creation and cleanup rules.

## Portable Agent Plugin

The repository root is an [Agent Plugins 1.0](https://agent-plugins.org/)
package. Compatible clients discover the existing `skills/` directory through
the root [plugin.json](plugin.json); the skill files remain canonical here and
are not copied into a client-specific package. Install this Git repository as
a plugin using the client’s plugin workflow. The package format is portable,
but installation and marketplace setup remain client-specific. Pin a full
commit SHA or SemVer tag for reproducible installs. The plugin version is
tracked separately from
repository tags. Use `<plugin-version>` for the manifest's SemVer and
`<repository-tag>` for a repository ref that contains the plugin.

### GitHub Copilot catalog

Agent Plugins 1.0 does not define installation sources or marketplaces, so this
repository publishes a catalog for GitHub Copilot clients:
[.plugin/marketplace.json](.plugin/marketplace.json). It lists the
root plugin through a relative `source`, so the catalog and the plugin always
come from the same revision. A consumer declares the catalog and enables the
plugin in its `.github/copilot/settings.json`, pinning the catalog by `ref`:

```json
{
  "extraKnownMarketplaces": {
    "dx-agents": {
      "source": { "source": "github", "repo": "Gildraen/dx-agents", "ref": "<full-commit-sha>" }
    }
  },
  "enabledPlugins": { "dx-agents@dx-agents": true }
}
```

The `ref` must be a full commit SHA of a revision that contains the catalog.
The catalog name `dx-agents` is part of every consumer's settings; do not rename
it. Limits:

- The plugin provides skills only. `instructions/` and `agents/` are not plugin
  components, so the shared bootstrap still needs a local checkout through
  `DX_AGENTS_HOME`.
- Repository defaults apply in the Copilot harness. The Local harness only
  recommends the plugin and requires a manual install.
- The catalog location and the settings keys are conventions read by GitHub
  Copilot clients, not part of Agent Plugins 1.0; other clients look in other
  locations. This adapter is experimental until a consumer validates it.

The repository's `agents/*.agent.md` also serve as an experimental Agent
Profile draft based on [incubation #70](https://github.com/agentplugins/agent-plugins-spec/discussions/70):
a stable `name` and persistent Markdown instructions, with an optional
`description`. This profile convention is not part of Agent Plugins 1.0, and
clients may ignore it. Structured `skills`, `plugins`, `model.requires` and
`subagents` fields are not declared yet; workflow profiles are out of scope.
Agent roles refer to skills by their declared names, not local `SKILL.md` paths;
clients must expose those names for the workflows to be available.
Consumers needing the complete shared bootstrap and rules must still use the
pinned submodule and `DX_AGENTS_HOME` setup below.

## Git consumption

Select a release tag and its corresponding commit SHA. Add the component to
the consumer repository as a submodule at the shared component path:

```sh
version_tag='<full-semver-tag>'
version_commit='<commit-sha>'
git submodule add https://github.com/Gildraen/dx-agents.git .devcontainer/components/agents && \
  git -C .devcontainer/components/agents fetch --depth=1 origin "refs/tags/$version_tag" && \
  test "$(git -C .devcontainer/components/agents rev-parse 'FETCH_HEAD^{commit}')" = "$version_commit" && \
  git -C .devcontainer/components/agents checkout --detach "$version_commit" && \
  git submodule set-branch --branch "$version_tag" -- .devcontainer/components/agents && \
  git add .gitmodules .devcontainer/components/agents
```

The submodule gitlink records the exact commit SHA. The `branch` value in
`.gitmodules` is the SemVer tag. With a matching Renovate configuration,
Renovate updates the tag and gitlink together. Do not move or replace a
published tag.

`DX_AGENTS_HOME` is the absolute path to the checkout root containing
`AGENTS.md`, `instructions/`, `agents/` and `skills/`. Make it available in the
agent process environment; an interactive shell export only affects that
shell and its child processes. In a Dev Container, the consumer can set
`remoteEnv.DX_AGENTS_HOME` to `${containerWorkspaceFolder}/.devcontainer/components/agents`.
The checkout must already be present when the agent starts.

The consumer's root `AGENTS.md` explicitly loads the shared bootstrap before
selecting a role or workflow. For example:

```md
Before any task, read the shared bootstrap at $DX_AGENTS_HOME/AGENTS.md.
Report a missing environment variable or resource instead of continuing
without the shared rules. Apply this project's constraints alongside them.
```

If the client does not read the consumer's `AGENTS.md`, provide it in the
initial context. Load resources from local files; this contract does not
assume direct URL loading, environment substitution in Markdown links, or
automatic execution of instructions by an editor.

## VS Code discovery

For VS Code Local sessions supporting custom search locations, the consumer
can configure its native location settings with literal workspace-relative
paths to the checkout:

```json
{
  "chat.agentFilesLocations": {
    ".agents/agents": true,
    ".devcontainer/components/agents/agents": true
  },
  "chat.agentSkillsLocations": {
    ".agents/skills": true,
    ".devcontainer/components/agents/skills": true
  }
}
```

Keep the complete location objects when overriding existing settings.
`DX_AGENTS_HOME` does not configure these settings, and this example does not
depend on environment variable expansion by VS Code. Agents use `.agent.md`
for custom search locations; skills retain their directory and `SKILL.md`.
The plain Markdown files in `instructions/` are explicitly loaded by the
bootstrap, not automatically discovered as `*.instructions.md` files.

These location settings are deprecated in current VS Code documentation and
depend on the selected harness and version. They are not inherited by
independent clients. Use explicit local loading where custom locations are
unsupported. Picker visibility and actual role selection need verification
in the intended client; filesystem tests alone do not establish them.

See the VS Code documentation for
[custom agents](https://code.visualstudio.com/docs/agent-customization/custom-agents)
and [Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills).

## Releases

After `validate` succeeds on a push to `main`, Release Please opens or updates
a release PR from Conventional Commits. Merge that PR to create the GitHub
Release and its `<release-version>` tag, without a `v` prefix. Existing tags
are not renamed. A `feat` requests a minor bump, a
`fix` a patch bump, and a `!` breaking-change marker a major bump; commits such
as `docs` and `chore` do not request a release.

The initial no-prefix release is anchored at the commit currently tagged
`v0.2.0`, so its release notes start after that baseline. Release Please ignores
this bootstrap SHA after its first release PR is merged.

The repository release baseline is kept in `version.txt` and
`.release-please-manifest.json`; tests require them to match. The plugin
manifest's version remains separately managed.

Release Please runs through the shared `ci-workflows` workflow and uses the
repository's installed Gildraen Release Please GitHub App. Configure repository
variable `RELEASE_PLEASE_APP_CLIENT_ID` and secret
`RELEASE_PLEASE_APP_PRIVATE_KEY`. The App needs Contents, Issues and Pull
requests write permissions. Its token allows the generated release PR to run
the normal validation workflow; no `GITHUB_TOKEN` pull-request creation setting
or separate `RELEASE_PLEASE_TOKEN` is required.

## Checks

Repository checks require Bash, Node.js and Go Task v3 on `PATH`, with no npm
dependencies, container runtime or network access:

```sh
task validate
task test
```

[Taskfile.yml](Taskfile.yml) checks shell and task syntax, then runs the
resource-discovery and hierarchy tests in [tests/test-resource-discovery.sh](tests/test-resource-discovery.sh)
and [tests/test-runtime-hierarchy.sh](tests/test-runtime-hierarchy.sh).
The tests cover metadata, naming, the shared bootstrap, local links, skill
ownership and backlinks, including rejected hierarchy regressions. They do
not invoke an AI client or install resources into a consumer.
