# OCSID repository skills

This repository distributes the skill files installed by the OCSID CLI. The published collection contains 109 repository skills across 10 families in 2 areas. Some skills belong to several families, giving 127 memberships.

- [Browse the router](skills/repositories/repo-skills-router/SKILL.md) to navigate by subject.
- [Read the repository index](skills/repositories/repo-skills/repository-index.jsonl) for the skill IDs, upstream repositories and directory names.
- [Build the OCSID CLI](https://github.com/YitiAnz127/AREX-OCSID) if you need the `ocsid` command.

## Install the published repository collection

With Git and the OCSID CLI installed, run these commands from any directory.

```sh
ocsid repo-skills install
ocsid repo-skills status
```

For a fresh managed install, the status should show `Managed by ocsid: yes`, `Routed repositories: 109`, and `Drift: none`. Start a new Researcher session to load the index. To fetch a later revision, run `ocsid repo-skills update` and check the status again.

### Manual installation without Git

1. Download the [collection ZIP](https://github.com/YitiAnz127/ocsid-repo-skill/archive/refs/heads/main.zip) and extract it.
2. For a fresh installation, copy the extracted `skills/repositories` directory to `~/.ocsid/agent/skills/repositories`. For a custom agent directory, place it under `$OCSID_CODING_AGENT_DIR/skills/`. Keep both `repo-skills` and `repo-skills-router` together. Choose an empty destination to preserve any local skills.
3. Run `ocsid repo-skills status` in that profile. A manual copy shows `Installed: yes` and `Managed by ocsid: no`. When Git is available, `ocsid repo-skills install` can adopt a matching copy for future updates.

## What ships

| Path under [skills/repositories](skills/repositories) | Contents |
| --- | --- |
| `repo-skills/<skill-id>/SKILL.md` | Entry point for one repository, with its references alongside it |
| `repo-skills/repository-index.jsonl` | One JSON record per repository skill |
| [Router build metadata](skills/repositories/repo-skills-router/references/index/build-metadata.json) | Collection counts and checksums for the taxonomy and routing indexes |
| [Family assignments](skills/repositories/repo-skills-router/references/index/assignments.jsonl) | The membership rows connecting repositories to families |

The CLI fetches only `skills/repositories` from this repository. The upstream generator and its source tree live in [AREX-OCSID](https://github.com/YitiAnz127/AREX-OCSID/blob/main/scripts/rebuild_router.py). Use this repository's Git commit to identify the collection you installed. The current published index leaves the individual upstream `source_commit` fields empty.

The repository license is available in [LICENSE](LICENSE).
