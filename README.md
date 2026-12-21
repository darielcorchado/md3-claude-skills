# MD3 Claude Skills

A curated library of Claude AI skills for **MD3 Digital Solutions Inc**.

## Skills

| Skill | Description |
|-------|-------------|
| [wordpress-theme](./wordpress-theme/SKILL.md) | Complete WordPress theme development — Block themes (FSE), Classic themes, Child themes, WooCommerce, CPTs |
| [humanize-writing](./humanize-writing/SKILL.md) | Drafts or rewrites client content so it reads like a person wrote it, in English and Spanish — rhythm, stock phrases, voice, and fact/link checks |

## How to Install a Skill

1. Download the `.skill` file from the [Releases](../../releases) page
2. In Claude.ai, go to **Settings → Skills**
3. Click **Upload Skill** and select the file

## Contact

- **Agency**: MD3 Digital Solutions Inc
- **Email**: darielcorchado@gmail.com

## Publishing a Release

Every merge (or push) to `master` creates a new patch release automatically, for example `v1.1.0` → `v1.1.1`, with one `.skill` file per skill attached. This is done by the **Auto release on merge** workflow.

- To merge without creating a release, include `[skip release]` in the merge commit message.
- For a minor or major version (`v1.2.0`, `v2.0.0`), publish that release by hand. The **Package skills for release** workflow attaches the `.skill` files to it, and later merges continue counting from that version.
- To add the files to an existing release, go to **Actions → Package skills for release → Run workflow** and enter the release tag.
