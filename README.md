# Pipeline Integrity and AI Research Group: website and demo

The website is in this folder. The SpillMark demo app is in `demo/`. Both are plain files, so GitHub Pages hosts them for free.

## Put it online

1. On GitHub, create a new **public** repository, for example `pipeline-ai-group`.
2. Unzip the download. On the repository page choose **Add file**, then **Upload files**. Drag in everything inside the unzipped folder, not the folder itself. Commit.
3. Open **Settings**, then **Pages**. Under **Branch** choose `main` and `/ (root)`, then **Save**.
4. After a few minutes the site is at `https://YOUR-NAME.github.io/pipeline-ai-group/` and the app is at `/demo/`.

If the upload skips the hidden file `.nojekyll`, the site still works.

## Change people, partners and contact

Edit `js/content.js`. It holds the group email, team members and partners. Add square photos to `img/`. Add signed letters to a `letters/` folder and list them under `partners`.

The group name also appears in the four HTML pages. Use find and replace to change it.

## Licence

`demo/` is AGPL-3.0. Team photos belong to the people shown and may not be reused.
