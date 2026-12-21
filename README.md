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

When a release is published, the **Package skills for release** workflow zips every top-level folder that has a `SKILL.md` into a `.skill` file and attaches it to the release automatically.

To add the files to a release that already exists, go to **Actions → Package skills for release → Run workflow** and enter the release tag (for example `v1.1.0`).
