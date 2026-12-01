# 30 Days of Networking & Telecom: your course website

LinkedIn only allows one attachment per post. Attach the video to the post, and put everything else on this website: PowerPoint, PDF, Excel, Word, pictures, extra videos, any file. Then paste the day's link into the post.

**What visitors get:** a page for each day where they can preview the files in the browser (PDF, PowerPoint, Word, Excel, pictures, videos, 3D animations) and download each file, or all of them at once as one ZIP. They don't need an account.

**What you get:** an **Upload** page on your own website. You pick the day, drop in files, press Upload, and copy the link.

**Cost:** free. The site runs on GitHub Pages.

---

## Part 1: Put the website online (one time, about 10 minutes)

1. **Create a free GitHub account** at https://github.com/signup.
2. **Create a repository.** Click **+** (top right) → **New repository**.
   - Repository name: `30-days-networking`
   - Choose **Public** (visitors need this to download your files)
   - Click **Create repository**
3. **Upload the website.** On the new repository page, click **uploading an existing file**.
   - Unzip the package on your computer first.
   - Drag in `index.html`, `og-image.png`, `README.md` and the `files` folder.
   - Click **Commit changes**.
4. **Switch on the website.** Go to **Settings** → **Pages** (left menu).
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)** → **Save**
5. Wait 1 to 2 minutes and refresh. Your address appears at the top:
   `https://your-username.github.io/30-days-networking/`

---

## Part 2: Create your upload key (one time, about 3 minutes)

The Upload page needs a key that lets it save files into your repository. Only you have it.

1. On GitHub, click your profile picture → **Settings**.
2. At the bottom of the left menu: **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
3. Fill in:
   - **Token name:** `course website upload`
   - **Expiration:** choose **90 days** (it covers the whole series)
   - **Repository access:** **Only select repositories** → choose `30-days-networking`
   - **Permissions** → **Repository permissions** → **Contents** → **Read and write**
4. Click **Generate token** and **copy it** (it starts with `github_pat_`). GitHub shows it only once.

## Part 3: Connect the Upload page (one time per device)

1. Open `https://your-username.github.io/30-days-networking/#upload`
   **Bookmark this address.** It's your private upload page.
2. Paste your key. Your username and repository name fill in by themselves.
3. Press **Connect**.

The key is saved only in that browser on that device. Visitors never see it, and the Upload page does nothing for anyone without a key. You can connect from your phone and your laptop, and press **Disconnect this device** at any time.

---

## Every day (about 1 minute)

1. Open your bookmarked **Upload page**.
2. Choose the **Day**.
3. Drop in the day's files: PowerPoint, PDF, Excel, pictures, the 3D animation .html, anything.
4. Press **Upload**.
5. Press **Copy link for your post** and paste it into LinkedIn:

```
📂 Slides, notes and all files for today (free download):
https://your-username.github.io/30-days-networking/#day-03
```

The files show on the site about 1 minute after uploading.

> **Reach tip:** Many creators find that LinkedIn shows posts with outside links to fewer people. To play it safe, post with the video only, then add the link as the **first comment** right away, and write "All slides and files in the first comment 👇" in the post.

### Tips
- **Upload a PDF of your slides as well as the .pptx.** A PDF opens instantly on every phone, and most LinkedIn readers are on mobile. In PowerPoint: **File → Export → PDF**.
- **File size:** up to 50 MB per file. For bigger videos, compress them first (for example with HandBrake, preset "Fast 1080p30"), or upload them to YouTube and share that link.
- **Replacing a file:** upload a file with the same name to the same day, and it replaces the old one.
- **Deleting a file:** on the Upload page, tap the bin icon next to it twice.
- **File names:** spaces and special characters become dashes (`Day 3 deck.pptx` → `Day-3-deck.pptx`).
- **Online preview of Office files:** Microsoft's free viewer shows PowerPoint and Word files up to 10 MB and Excel files up to 5 MB. Larger files can still be downloaded.

---

## Two optional settings
To change these, open `index.html` on GitHub and click the pencil icon ✏️:

- **"Follow on LinkedIn" button:** find `linkedin: "",` and put your profile URL between the quotes.
- **Link-preview image:** find `<meta property="og:image" content="og-image.png">` and change it to
  `https://your-username.github.io/30-days-networking/og-image.png`

Click **Commit changes** after editing.

---

## Problems?
- **"The key is wrong or has expired"**: create a new key (Part 2) and connect again.
- **"Repository not found"**: check the username and repository name, and that the key has access to this repository.
- **Upload failed**: check that the key has **Contents: Read and write** permission.
- **Files not showing yet**: wait one more minute, then refresh the page.
