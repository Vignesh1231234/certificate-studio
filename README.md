# Certificate Studio

<!-- readme-polish:start -->
<p align="center">
  <img src="assets/readme-polish-banner.svg" alt="Animated certificate-studio project banner" width="100%">
</p>
<p align="center">
  <a href="https://github.com/Vignesh1231234/certificate-studio"><img alt="GitHub repo" src="https://img.shields.io/badge/GitHub-Vignesh1231234%2Fcertificate--studio-181717?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/Vignesh1231234/certificate-studio"><img alt="Default branch" src="https://img.shields.io/badge/branch-main-2ea44f?style=for-the-badge&logo=git&logoColor=white"></a>
  <a href="https://github.com/Vignesh1231234/certificate-studio"><img alt="Top language" src="https://img.shields.io/github/languages/top/Vignesh1231234/certificate-studio?style=for-the-badge"></a>
  <a href="https://github.com/Vignesh1231234/certificate-studio/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/Vignesh1231234/certificate-studio?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/Vignesh1231234/certificate-studio/forks"><img alt="Forks" src="https://img.shields.io/github/forks/Vignesh1231234/certificate-studio?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/Vignesh1231234/certificate-studio/issues"><img alt="Issues" src="https://img.shields.io/github/issues/Vignesh1231234/certificate-studio?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/Vignesh1231234/certificate-studio/commits"><img alt="Last commit" src="https://img.shields.io/github/last-commit/Vignesh1231234/certificate-studio?style=for-the-badge&logo=github"></a>

</p>

## 🎬 Project showcase

_No project photos/videos found in this repo yet. Add real screenshots or a short recording here when available._

<!-- readme-polish:end -->

Edit a recipient name on a certificate you’re authorized to update, or make a new certificate from a built-in template.

**[Open the live editor](https://certificate-studio-mwz7l2my.glazedvenus128.chatgpt.site)**

| Start with a file | Start with a template |
| --- | --- |
| Open a PDF, PNG, JPEG, or WebP. For a multi-page PDF, pick the page you want to edit. | Choose Classic, Modern, or Minimal. Edit the title, recipient, description, date, issuer, photo, and accent color. |
| Box the old name and type the replacement. Preview the edit as you type. | Preview the certificate as you edit and export it when it’s ready. |

## Match the original style

Turn **Match original style** on, then draw a box around the old name. On PDFs with selectable text, the editor uses the detected size and baseline, samples the text color, and can reuse the embedded font when the required letters are available on that page. If the font can’t be reused, choose a close match or load your own TTF, OTF, WOFF, or WOFF2 file.

For scans and images, adjust the font and size manually. The editor covers the selected area with a solid color, so a tight selection and a plain background give the cleanest result.

## Export

- **Download PNG** saves the current preview as an image.
- **Print / Save as PDF** opens the browser print dialog. For a multi-page upload, it prints the page currently in the editor.

## Run locally

Serve the `dist` directory with any static file server. For example, with Python installed:

```sh
python -m http.server 8000 --directory dist
```

Open [localhost:8000](http://localhost:8000). There’s no build step. The app is in `dist/index.html` and uses HTML, CSS, JavaScript, Canvas, and [PDF.js](https://mozilla.github.io/pdf.js/). PDF rendering requires internet access to load PDF.js and its resources.

## File privacy

Certificate images, PDFs, photos, and custom font files are processed in the browser. The app loads the PDF rendering library from a CDN and does not upload your certificate files.

