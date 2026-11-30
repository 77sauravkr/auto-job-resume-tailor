# Auto Job Resume Tailor

A Chrome extension for job applications. Add your resume once, then:

- **See your match** for the job on the page: matched keywords and gaps.
- **Tailor Resume** into a 1-page resume (LaTeX "Jake" style) for that job, and save it as a PDF.
  - **Safe** adds skills your resume backs up plus skills you can learn the basics of in a few days.
  - **All** adds every skill the job asks for. Only use skills you can honestly talk about.
- **Autofill** application forms from your saved details.
- **Generate a cover letter** from your profile and the job description.

No build step, no server, no sign-up.

**Website:** https://77sauravkr.github.io/auto-job-resume-tailor/

## Demo
![Demo: match score, tailoring, 1-page resume and autofill](docs/demo.gif)

[Watch as MP4](docs/demo.mp4). All data shown is made-up sample data.

## Screenshots
| Match score | After tailoring |
|---|---|
| <img src="docs/screenshots/match.png" width="360" alt="Match score and keyword gaps"> | <img src="docs/screenshots/tailored.png" width="360" alt="Score after tailoring"> |

**1-page tailored resume**
![Tailored resume](docs/screenshots/resume.png)

**Autofill**
![Filled application form](docs/screenshots/autofill.png)

**Your details**
![Profile editor](docs/screenshots/editor.png)

## Install
1. Download the ZIP from the Releases page and unzip it (or clone this repository).
2. Open `chrome://extensions` and turn on **Developer mode** (top right).
3. Click **Load unpacked** and choose the unzipped folder.
4. The setup page opens. Upload your resume (PDF) and check what was read.

Keep the folder where it is: Chrome loads the extension from it.

## Add a free AI key (optional, recommended)
Open the extension's **Settings**, paste one or more keys, then **Save keys** and **Test**.

| Provider | Get a key |
|---|---|
| Google Gemini | https://aistudio.google.com/apikey |
| Groq | https://console.groq.com/keys |
| OpenRouter (free models) | https://openrouter.ai/keys |

Use **+** to add more keys. If one fails or hits its limit, the next is tried. Free limits are set by each provider and can change.

Without a key you still get a basic resume import, a keyword match, a keyword-only tailored resume and autofill. AI match scoring, rewording and cover letters need a key.

## Use
1. Open a job posting and click the extension icon.
2. Check the match, pick **Safe** or **All**, and click **Tailor Resume**.
3. In the viewer, edit any text, then **Download PDF** (Print, then Save as PDF).
4. On an application form, click **Autofill**, review every field, then submit yourself.

## Privacy
Your data stays in your browser. With an AI key, resume and job text are sent straight to the provider you chose. Read [PRIVACY.md](PRIVACY.md) before using it.

Never post your API keys in issues, screenshots or chats.

## Limits
- Reload job tabs that were open before installing.
- Some custom dropdowns (React-select, some Workday widgets) are not filled and show as unsure.
- Word (`.docx`) resumes are not read. Use PDF or paste the text.
- The match score is an estimate of keyword coverage, not the score an employer's system will give.

## Troubleshooting
- **"AI scan failed" / invalid key:** re-paste the key in Settings and click **Test**.
- **Rate limited:** wait a minute, or add another key.
- **Job not detected:** paste the description into the popup.

## Credits
- [pdf.js](https://github.com/mozilla/pdf.js) 3.11.174 (Apache-2.0)
- Latin Modern fonts (GUST Font License)

## License
[MIT](LICENSE). Bundled third-party files keep their own licenses (see Credits).
