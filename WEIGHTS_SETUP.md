# Model Weights — Sharing and Verification

The notebook loads a pre-trained checkpoint (`neural_tag_cnn.pt`, ~6.8 MB) from Google
Drive rather than committing it to the repository. This keeps the clone small, but it
means **the Drive link must be publicly readable or a grader gets nothing** and the
notebook will halt at the model-loading cell.

Current link (set in the notebook's configuration cell as `MODEL_WEIGHTS_URL`):

```
https://drive.google.com/file/d/1frCaCBiytt5kHjzS6IlzPcobQBfTqGr9/view?usp=drive_link
```

## Step 1 — Make the file public

1. Open Google Drive and find `neural_tag_cnn.pt`.
2. Right-click the file → **Share**.
3. Under **General access**, change *Restricted* to **Anyone with the link**.
4. Confirm the role on the right is **Viewer**.
5. Click **Done**.

## Step 2 — Verify it actually works (do not skip this)

A link that looks shared can still fail for someone outside your organization. Verify
from a session that is not signed in to your Google account:

**Quick check:** open a private/incognito browser window, paste the link, and confirm
the file preview or download starts without a sign-in prompt or an "Access denied"
page.

**Definitive check:** run this in a fresh Colab notebook (no Drive mounted, and ideally
while signed out or in an incognito window):

```python
!pip -q install "gdown>=5.2,<6"
import gdown, os
url = "https://drive.google.com/file/d/1frCaCBiytt5kHjzS6IlzPcobQBfTqGr9/view?usp=drive_link"
gdown.download(url, "test_weights.pt", quiet=False, fuzzy=True)
print("Downloaded bytes:", os.path.getsize("test_weights.pt"))
```

Expect roughly **6.8 MB** (about 6,840,000 bytes).

If the size comes back as only a few kilobytes, the download returned an HTML
permission-denied page instead of the model. That is the failure mode to watch for,
because `gdown` does not always raise an error — it can save the error page as if it
were the file, and the notebook then fails later with a confusing checkpoint-loading
error rather than a clear permissions message.

## Step 3 — Re-verify before the demo

Drive sharing settings can be changed by anyone with edit access, and links occasionally
get reset by organization-wide policy. Re-run the incognito check shortly before the live
demo.

## Fallback if the link cannot be made public

Commit the checkpoint directly. At 6.84 MB it is far below GitHub's 100 MB file limit:

1. Remove the `*.pt` line from `.gitignore`.
2. Copy `neural_tag_cnn.pt` into the repository root.
3. `git add neural_tag_cnn.pt && git commit -m "Add trained checkpoint"`
4. In the notebook's configuration cell, set `MODEL_WEIGHTS_URL = ''` and place the
   checkpoint where the notebook expects it, or point `REUSE_LOCAL_WEIGHTS` at the
   committed file.

This removes the external dependency entirely and is the more robust option if there is
any doubt about the sharing settings.
