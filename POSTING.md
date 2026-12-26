# How to post an article

This repository is public. Anything saved here can be read by anyone, including future-dated and unpublished articles. Keep drafts somewhere private until they are approved.

## Post

1. On GitHub, open the `_posts` folder and choose **Add file**, then **Create new file**.
2. Name it with the date and a short web address, such as `2027-01-12-too-many-spreadsheets.md`. The article will live at `insightsinmind.com/insights/too-many-spreadsheets/`.
3. Paste in the contents of `article-template.md` and replace the text. Pick one topic: `reporting`, `operations`, `data` or `leadership`.
4. Choose **Commit changes** on the `main` branch. GitHub rebuilds the site, which usually takes a few minutes.

The new article takes the home page banner. The previous one moves into "Earlier insights", and every article stays on the Insights page, grouped by year and filtered by topic. There is nothing to archive by hand.

## Change

- **Correct or revise:** edit the file and commit. Add `updated: 2027-03-01` for a real revision.
- **Keep the web address:** don't change the file name after posting, or links people have saved will break.
- **Remove:** delete the file. It leaves the site, but the repository's history still shows it.
- **Add a picture:** put it in `img/articles`, then write `![What it shows](/img/articles/name.jpg)`. Use pictures you have the right to publish.

## If a post doesn't appear

- The date in the file name must be today or earlier. Future-dated articles wait for the first rebuild after that date, and GitHub doesn't rebuild on its own.
- The top of the file needs both `---` lines, and any headline containing a colon needs quotation marks.
- The **Actions** tab shows whether the last build failed and why.
