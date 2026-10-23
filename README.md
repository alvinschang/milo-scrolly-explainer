## Getting started (no coding experience needed)

Setup takes about 20 minutes and you only do it once. After that, running the project is two short commands.

### Before you start

Ask Alvin for:

- **An invitation to this GitHub repo.** It's private, so Alvin has to add your GitHub username as a collaborator. You'll get an email from GitHub — click **Accept invitation**. No GitHub account? Make a free one at [github.com](https://github.com) and send Alvin the username.
- **Edit access to the Google Doc** that holds the story text (only if you'll be changing copy).

You'll install two free programs: **Node.js 24** (the engine that runs the project) and **GitHub Desktop** (downloads the code and keeps it up to date, so you never type git commands).

You'll also use **Terminal**, already on your Mac (Applications → Utilities, or Cmd+Space and type *Terminal*). You type a command, press Return, and wait. Lines containing `WARN` or `deprecated` are fine; `ERR!` is the thing to read. *On Windows, use PowerShell instead; the commands are the same unless noted.*

### Step 1 — Install Node.js 24

You want version **24** (labeled **LTS** on the site), not the newer v26.

1. Go to [nodejs.org/en/download](https://nodejs.org/en/download).
2. Make sure the **v24** button (labeled *LTS*) is selected, not v26 (*Latest Release*).
3. Click **macOS Installer (.pkg)** (Windows: **Windows Installer (.msi)**).
4. Open the downloaded file and click **Continue / Agree / Install** until it finishes. Your Mac will ask for your login password — that's normal.
5. Check it worked. Open Terminal, type this, press Return:

   ```bash
   node -v
   ```

   You should see `v24.` followed by more numbers, like `v24.22.1`.

- `command not found: node`? Quit Terminal completely (Cmd+Q), reopen it, try again.
- Shows a version that doesn't start with `v24`? Another copy of Node is in the way — send Alvin a screenshot.

### Step 2 — Get the code onto your computer

1. Download [GitHub Desktop](https://desktop.github.com), open it, and sign in with your GitHub account.
2. **File → Clone Repository…** → click the **URL** tab.
3. Paste this into the top box:

   ```
   https://github.com/alvinschang/milo-scrolly-explainer.git
   ```

4. Under **Local Path**, click **Choose…** and pick where the project should live (Documents is fine). GitHub Desktop creates a folder named `milo-scrolly-explainer` inside it.
5. Click **Clone**.

If it says **Repository not found**, you don't have access yet: accept the invitation email and check you're signed in to the right GitHub account.

To get Alvin's updates later: click **Fetch origin** at the top of GitHub Desktop, then **Pull origin** if it offers it.

### Step 3 — Open Terminal inside the project and install

Every command from here on must be typed from *inside* the project folder.

1. In GitHub Desktop: **Repository → Open in Terminal** (Windows: **Open in Command Prompt**). A Terminal window opens already inside the project folder.
2. Check you're in the right place — type `ls` (Windows: `dir`) and press Return. You should see `package.json` in the list.
3. Install the project's building blocks:

   ```bash
   npm install
   ```

   Text scrolls by for one to three minutes. `WARN` and `deprecated` lines are normal. You only do this once (again only if Alvin changes dependencies, or the site breaks after an update).

*Another way into the folder:* open Terminal, type `cd ` (with a space), drag the `milo-scrolly-explainer` folder from Finder onto the Terminal window, press Return.

### Step 4 — Run the site

1. In the same Terminal window:

   ```bash
   npm run dev
   ```

2. After a few seconds it prints something like:

   ```
   ➜  Local:   http://localhost:5173/
   ```

3. Cmd-click that link (or copy it into your browser). If the number after `localhost:` is different, use whatever it printed.
4. **Leave this Terminal window open** — it's the engine running the site. The page refreshes itself when files change.
5. To stop: click into that window and press **Ctrl+C** (Control, not Cmd).

### Step 5 — Pull the latest text from the Google Doc

The words on the page live in a Google Doc, not in the code. `npm run gdoc` copies the doc's current text into the project. The project already knows which doc to read (`google.config.js`) — you don't need to change anything.

1. Edit the Google Doc. Keep the structure: lines like `headline: Your text` and markers like `[+body]` / `[]` are signposts the code looks for. Change the words, not the labels.
2. Open a second Terminal tab inside the project (click the `npm run dev` window and press **Cmd+T**, or use **Repository → Open in Terminal** again).
3. In the new tab:

   ```bash
   npm run gdoc
   ```

4. It prints `fetching...` plus a long ID, then returns to the prompt. There is no "Done" message — quiet means it worked.
5. Switch to the browser; the page updates on its own, or refresh it.

You never need to restart `npm run dev` for this. Afterwards GitHub Desktop will show a changed data file — ask Alvin whether he wants you to **Commit** and **Push** it.

### Step 6 — Add the video (MP4)

The scrolly drives two MP4s that live inside the project at `static/assets/explainer`. Put the videos there and the site picks them up on its own — no command needed.

1. Name the files exactly like this — lowercase, underscores, no spaces:
   - `detention_scrolly.mp4`
   - `due_process_scrolly.mp4`

   The code looks for these exact names, so rename your files in Finder before moving them.
2. Open the project folder in Finder: GitHub Desktop → **Repository → Show in Finder** (Windows: **Show in Explorer**).
3. Open `static`, then `assets`, then `explainer`. If there's no `explainer` folder yet, make one inside `assets` (**File → New Folder**) and name it exactly `explainer`.
4. Drag both MP4s into the `explainer` folder. Replace any files with the same names.
5. Refresh the browser. If `npm run dev` is running, the new videos play.
6. To send them to Alvin: in GitHub Desktop the files appear in the left column. Type a short note in the **Summary** box (e.g. *add scrolly videos*), click **Commit to main**, then **Push origin**.

Two things to watch:

- GitHub refuses files over 100 MB and complains above 50 MB. If either MP4 is bigger, skip step 6 and send it to Alvin another way (Google Drive, AirDrop) — he'll handle it.
- Video not showing? Check it's really at `static/assets/explainer` inside the project folder (not the Desktop, not `src`), and that the name is exactly `detention_scrolly.mp4` or `due_process_scrolly.mp4` — a capital letter, a space, or a `(1)` from a re-download will break it.

### If something goes wrong

| What you see | What it means | What to do |
| --- | --- | --- |
| `command not found: node` / `npm` | Terminal doesn't see Node yet | Quit Terminal (Cmd+Q), reopen, retry. Still failing? Redo Step 1. |
| `node -v` shows `v22`, `v20`, `v26`… | A different Node is being used | Send Alvin a screenshot of `node -v`. |
| `npm ERR! enoent … Could not read package.json` | You're not inside the project folder | Redo Step 3; `ls` should show `package.json`. |
| `Cannot find module` | Building blocks missing or out of date | Run `npm install` again, then `npm run dev`. |
| `Port 5173 is in use`, picks `5174` | The site is already running in another window | Use the link it printed, or Ctrl+C in the other window. |
| Browser can't connect to `localhost` | The `npm run dev` window was closed | Redo Step 4. |
| Page blank or garbled right after `npm run gdoc` | The Google Doc isn't shared *Anyone with the link can view*, so an error page got saved instead of your text | Tell Alvin to fix sharing. Undo: GitHub Desktop → right-click the changed data file → **Discard Changes**. |
| `Repository not found` in GitHub Desktop | No access to the private repo yet | Accept the invite email; check the account you're signed in to. |

Anything else: copy the last ~10 lines from Terminal (or screenshot them) and send them to Alvin.

### Quick reference

1. GitHub Desktop → **Fetch origin** / **Pull origin**.
2. **Repository → Open in Terminal.**
3. `npm run dev` → Cmd-click the `localhost` link.
4. Edit the Google Doc → second tab (Cmd+T) → `npm run gdoc` → refresh.
5. Finished: Ctrl+C in the `npm run dev` window.

| Command | What it does | How often |
| --- | --- | --- |
| `npm install` | Downloads the project's building blocks | Once; again only after dependency changes |
| `npm run dev` | Starts the site at `http://localhost:5173` | Every session |
| `npm run gdoc` | Copies the latest Google Doc text into the project | Whenever the doc changes |
| `Ctrl+C` | Stops what's running in that Terminal window | When you're done |
