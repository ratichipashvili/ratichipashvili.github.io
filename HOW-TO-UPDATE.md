# How to update my website

Live site: https://ratichipashvili.github.io
Folder on my computer: `Documents\GitHub\github.io`

---

## The golden rule

| Action | Where it happens |
|---|---|
| **Save (Ctrl+S)** | Only on my computer. Nobody else sees it. |
| **Commit + Push** | Goes to the real website, which everyone sees. |

Nothing goes online until I **Push**. I can experiment freely before that.

---

## The routine (every update, same 6 steps)

1. **Open the folder in VS Code.**
   GitHub Desktop → *Repository → Open in Visual Studio Code*

2. **Make the change.**
   Edit text in VS Code, or copy new files/photos into the folder.

3. **Preview.**
   Right-click `index.html` → *Open with Live Server* (or click **Go Live**, bottom right).
   The browser updates every time I press **Ctrl+S**.

4. **Check what changed.**
   GitHub Desktop → left list shows changed files.
   Click a file: **green** = added, **red** = removed.

5. **Commit.**
   Bottom left: write a short **Summary** (e.g. `Add hackathon X`) → **Commit to main**.

6. **Push.**
   Top bar: **Push origin ↑**. Wait 1–2 minutes, open the site, press **Ctrl+F5**.

---

## Common tasks

### Change some text
- In VS Code press **Ctrl+F** and type a few words of the sentence to find it.
- Change only the words *between* the tags. Example:
  `<p>`**change only this part**`</p>`
- Don't delete the `<` `>` tags themselves.

### Add a photo
1. Make it smaller first. Photos from a phone are huge; aim for about 1600 px wide, under 500 KB.
   (Free tool: https://squoosh.app)
2. Name it simply: lowercase, no spaces, e.g. `agar-dispenser-v2.jpg`
3. Put it in the `assets` folder.
4. In the HTML: `<img src="assets/agar-dispenser-v2.jpg" alt="Short description of the photo">`

### Get updated files from Claude (a zip)
1. Extract the zip.
2. Copy everything into `Documents\GitHub\github.io` and choose **Replace**.
3. Continue from step 3 of the routine (Preview).

---

## When something goes wrong

**I broke something but haven't committed yet:**
GitHub Desktop → right-click the file → **Discard changes**. It goes back to the last saved version.

**I already pushed a mistake:**
GitHub Desktop → **History** tab → right-click the bad commit → **Revert changes in commit** → **Push origin**.

**Push gives an error:**
Click **Fetch origin**, then **Pull origin** if it appears, then **Push** again.
(This happens if I edited something on github.com in the browser.)

**The site doesn't show my change:**
Wait 2 minutes, then **Ctrl+F5**. Check the **Actions** tab on github.com:
yellow = still building, green = done, red = error (click it to read what's wrong).

---

## Quick edits from any computer or phone
1. Open https://github.com/ratichipashvili/ratichipashvili.github.io
2. Click the file → ✏️ pencil icon → edit → **Commit changes**.
3. **Important:** back on my own computer, click **Fetch origin → Pull origin** in GitHub Desktop *before* editing anything, so both copies match.

---

## Never do this
- Don't rename or move the `Documents\GitHub\github.io` folder. (A shortcut is fine.)
- Don't make the repository private, or the site goes offline.
- Never put my home address, phone number or date of birth on the site.
