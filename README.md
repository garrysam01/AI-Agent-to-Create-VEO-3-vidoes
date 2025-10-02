# Generate AI Viral Videos with NanoBanana + VEO3, Auto-Posted via Blotato

**TL;DR**  
This n8n template turns a **Telegram photo + caption** into a **UGC-style edited image**, an **AI-generated video**, a **concise cross-platform caption**, and **auto-posts** it to TikTok, Instagram, YouTube, X, LinkedIn, Threads, Bluesky, and Pinterest via **Blotato**—with logs in **Google Sheets** and assets in **Google Drive**.

---

## What the workflow does

1. **Collect idea from Telegram**
   - User sends a *photo* (+ optional caption).
   - Image is saved to **Google Drive**; a row is created/updated in **Google Sheets** with `IMAGE NAME`, `IMAGE URL`, `CAPTION`, `STATUS`.

2. **Understand the reference image (Vision)**
   - Retrieves Telegram file URL.
   - **OpenAI Vision** outputs **YAML** describing the image (brand/colors/text/visual).
   - YAML is stored back in Sheets as `IMAGE DESCRIPTION`.

3. **Generate creative prompts**
   - Builds a **UGC image prompt** (≤120 words) from the user caption + YAML.
   - Sends prompt to **NanoBanana** to **edit/enhance** the image; waits until ready.
   - Loads a **master JSON “ad schema”** and uses an LLM Agent to produce a **strictly structured video prompt** (`title` + `final_prompt` string).

4. **Create the video with VEO3**
   - Formats the final JSON prompt and calls **Kie AI VEO3** to render a video (conditioned on the edited image).
   - Polls for completion; retrieves the **final video URL**.
   - Sends a **Telegram preview** and the direct **video URL**.

5. **Write the social caption**
   - **GPT-4o** rewrites a caption **< 200 characters** using the idea + video title.
   - Saves `TITRE VIDEO`, `CAPTION VIDEO`, and `URL VIDEO FINAL` to Sheets.

6. **Publish everywhere via Blotato**
   - Uploads the video to **Blotato** and posts with the generated caption to:
     - **TikTok, Instagram, YouTube (private), X (Twitter), LinkedIn, Threads, Bluesky, Pinterest**
   - On success, updates `STATUS = Published` in Sheets and sends a Telegram **“Published”** notice.

---

