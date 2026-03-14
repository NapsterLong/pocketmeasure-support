# PocketMeasure Support Site

This folder contains a static support page for App Store Connect `Support URL`.

## Files

- `index.html`: public support page
- `styles.css`: page styles
- `.nojekyll`: optional GitHub Pages compatibility marker

## Before publishing

Review these fields in `index.html` and change them if needed:

- support email: `longnapster@gmail.com`
- team name: `Praxis Team`
- response time text

If your App Store seller name is different, update the team name so the support page matches your App Store Connect information.

## Free publishing with GitHub Pages

1. Create a new GitHub repository, for example `pocketmeasure-support`.
2. Upload the files from this folder to the repository root.
3. Open the repository on GitHub.
4. Go to `Settings` -> `Pages`.
5. Under `Build and deployment`, choose `Deploy from a branch`.
6. Select branch `main` and folder `/ (root)`.
7. Save and wait for GitHub to publish the site.
8. Copy the generated URL, usually:
   `https://<your-github-name>.github.io/pocketmeasure-support/`
9. Paste that URL into App Store Connect `Support URL`.

## Optional custom domain

If you later buy a domain, you can bind it in GitHub Pages without changing the page files.
