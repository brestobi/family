# Mogofe Family Heritage

A static genealogy website built with HTML, CSS, JavaScript and JSON. No database, server, paid backend or build step is required.

## Privacy first — do not publish yet without family approval

This repository is intended to be reviewed privately first. **GitHub Pages publishes a public website for a public repository on the free GitHub plan.** Do not enable Pages or make the repository public until the family has explicitly decided which names, relationships, statuses and photographs may be published. Consider removing sensitive records or using a private repository for source storage; note that GitHub Pages availability for private repositories depends on the GitHub plan and organization settings.

The current data includes living relatives, a deceased relative, an unborn child and unknown placeholders. Obtain appropriate consent before public publication. Avoid adding dates of birth, addresses, phone numbers or other sensitive details unless truly needed and approved.

## Included

- Interactive generation view
- Searchable family directory with branch and status filters
- Individual profile dialog
- Summary statistics
- Add/update form in the browser
- JSON import/export workflow
- Structured `data/people.json` and `data/relationships.json`

## Run locally

From this folder, start a local static server (fetch() does not work reliably from `file://`):

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Edit and export

1. Use the form in **Manage the family data** to add or update a person.
2. Export `people.json` (and `relationships.json` if relationship data changed).
3. Replace the matching file(s) in the repository's `data/` folder.
4. Review the JSON diff carefully, then commit the changes.
5. Reload the site to see the committed data.

The form currently edits person records only. Marriage records are maintained in `data/relationships.json` and can be edited directly in a JSON editor.

## GitHub Pages deployment

1. Create a GitHub repository named `mogofe-family-heritage`.
2. Keep it private while the family reviews the content and decides on publication.
3. Upload the contents of this folder to the repository root.
4. Commit the files.
5. Only after an explicit family privacy decision, make the repository public if required by your plan.
6. In GitHub, open **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**.
8. Select `main` and `/ (root)`, then save.
9. Wait for the Pages deployment and open the URL GitHub provides.

## Data model

Each person has a stable ID, name, generation, optional parent and spouse IDs, status, notes and family branch. Unknown names use explicit pending placeholders; do not interpret placeholders as confirmed legal names.

## Data notes / verify before relying on the tree

- The spelling `Exectly` is retained as supplied.
- `Ntetete` is used consistently; the user also typed `Nteete`.
- The name `Motsatsi` appears twice as two different people: Titose's spouse (M042) and Dikeledi's child (M060).
- The first name of Daniel's spouse is unknown; surname Ramoshaba was supplied.
- Hlogi is recorded as unborn.
- Bonolo is recorded as deceased.
- Rebotile has three unnamed children; Thobia has two; Mahlatse has two; Hellen has one; Pontsho has three; Matome has one.
- Ishmael and Thabo have no children recorded yet; this does not mean they have no children.
- Ntetete was reported as having no children.
- Birth order, dates and many parent/spouse details have not been supplied and are intentionally not invented.

## Stable IDs

Existing IDs M001–M063 are preserved. Placeholder IDs are also retained for unnamed descendants. If correcting a record, update the existing ID rather than creating a duplicate.
