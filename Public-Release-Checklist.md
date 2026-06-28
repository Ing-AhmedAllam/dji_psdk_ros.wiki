# Public Release Checklist

Use this before pushing the repository to a public remote.

## Secrets

- Remove real DJI app credentials from `config/psdk_app_info.yaml`.
- Rotate any DJI credentials that were ever pushed to a public repository.
- Search for keys, tokens, licenses, certificates, and private account names.

## Data

Do not publish:

- Flight logs that reveal private sites or customers.
- ROS bag files.
- Analysis outputs.
- Private experiment notes.
- Customer or institution-private data.

## Git

- Push only the intended branch to the public remote.
- Do not use `git push --all`.
- Do not use `git push --mirror`.
- Do not push tags until you have checked them.
- Remember that the full history of the pushed branch becomes public.

## Suggested Public Setup

Keep the private development repo as `origin` and add a separate public remote:

```bash
git remote add public git@github.com:Ing-AhmedAllam/dji_psdk_ros.git
git checkout main
git push public main:main
```

If the old repository name redirects to the private repo, create the new public
repository first or choose a different public repo name.

## Wiki Publishing

GitHub wikis are separate git repositories. After enabling the wiki on GitHub,
you can clone it:

```bash
git clone git@github.com:Ing-AhmedAllam/dji_psdk_ros.wiki.git
```

Then copy the files from this repository's `wiki/` directory into the cloned
wiki repo, commit, and push.
