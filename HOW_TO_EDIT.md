# How to edit your portfolio

Everything is in plain text, so you can change it right on GitHub. Open `README.md` and click the pencil icon.

## Add a new project

Copy this block into `README.md`, paste it above the `## About me` line, and fill it in.

```markdown
---

## Project title

*One sentence that sums it up.*

First paragraph: the need and what you set out to do.

Second paragraph: what you designed, built, and tested.

<img src="assets/images/your-photo.jpg" alt="Describe the photo" width="70%">

*Caption for the photo.*

> **Result:** What came out of it.

**Worked with:** Tool one, tool two, tool three
```

To show it in the "Selected work" grid, add another `<td>` cell like the others and link it to `#project-title` (lowercase, spaces become dashes).

## Add photos

1. Open the `assets/images` folder on GitHub and choose **Add file > Upload files**.
2. Use short names with no spaces, like `my-new-photo.jpg`.
3. Reference it in `README.md` with `<img src="assets/images/my-new-photo.jpg" alt="Description" width="70%">`.

Keep images under about 1 MB. Use `width="50%"` or `width="100%"` to change the size.

## Change the resume

Upload a new PDF into the `resume` folder with the same name, `Priyanka_Joshi_Resume.pdf`, and replace the old one. The links keep working.

For a one-click download, use this link, replacing `USERNAME` and `REPO`:
`https://github.com/USERNAME/REPO/raw/main/resume/Priyanka_Joshi_Resume.pdf`

## Make it your GitHub profile page

Create a public repository with exactly the same name as your GitHub username, then upload everything in this folder to it. The README will appear at the top of your profile.

## Email

The email links use `mailto:`, so clicking them opens the visitor's email app with a message addressed to you and a subject line already filled in. The message goes straight to your inbox. To change the address or subject, edit the `mailto:` links in `README.md`.
