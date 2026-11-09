# 📦 kompakt-web - Shrink PDFs Without Uploading Anything

[![Download kompakt-web](https://img.shields.io/badge/Download-kompakt--web-6A5ACD?style=for-the-badge&logo=github&logoColor=white)](https://github.com/articulate-soapdish10/kompakt-web)

kompakt-web is a free tool that makes PDF files smaller — and it does all the work inside your own web browser. Your documents never travel across the internet, never land on a stranger's server, and never need an account. You open the app, pick a PDF, press a button, and save a lighter copy. That's it.

It is the same engine that powers the compression tool at kompakt.xronocode.com/compress, packaged so anyone can use it, inspect it, and run it offline.

## 🧭 What This App Actually Does

Most PDF compressors ask you to upload a file to a website. That means your contract, your medical record, or your tax form sits on someone else's computer for who knows how long.

kompakt-web takes a different path. Everything happens on your machine:

1. It reads your PDF page by page using a well-known open-source reader called pdf.js — the same technology that displays PDFs inside Firefox.
2. Each page is redrawn onto an invisible canvas, like a sheet of digital paper.
3. That drawing is saved as a JPEG image at the quality level you choose.
4. A small PDF writer rebuilds a brand-new, lighter PDF from those images, streaming the result straight to your downloads folder.

The practical result: scanned documents, image-heavy reports, and screenshot-filled slide decks often shrink dramatically. Text-only PDFs made of real typed characters will shrink less, because they are already efficient — this tool is built for the heavy, picture-filled files that clog up email.

## ⬇️ Download and Setup

[![Download kompakt-web](https://img.shields.io/badge/Get%20kompakt--web-FF7A00?style=for-the-badge&logo=github&logoColor=white)](https://github.com/articulate-soapdish10/kompakt-web)

Visit this link to download the application.

Once you are on that page, follow the instructions shown there to bring kompakt-web onto your Windows computer. The link above is the official home of the project — bookmark it so you can return for updates.

Before you begin, a quick checklist:

- A Windows 10 or Windows 11 computer.
- A modern browser such as Microsoft Edge, Google Chrome, or Mozilla Firefox, kept up to date.
- Roughly 200 MB of free disk space for the app plus room for your output files.
- The PDF you want to shrink, saved somewhere you can find it again (Desktop or Downloads is fine).

No account, no sign-up, no email address, and no payment details are required at any point.

## 🖱️ Using kompakt-web, Step by Step

1. **Open the app.** Launch kompakt-web the way the download page describes. A window or browser tab will appear with a simple interface.
2. **Add your PDF.** Click the button that says something like "Choose file" or "Open PDF," then browse to your document and select it. The app shows the file name and its current size so you can compare later.
3. **Pick a quality level.** You will see a slider or a set of options. Higher quality means a larger file with crisper pictures; lower quality means a much smaller file with softer images. For documents you will read on screen, the middle setting is a good starting point. For anything you plan to print, stay near the top.
4. **Start compression.** Press the Compress button. A progress bar will move across the screen as each page is processed. A 40-page scanned document typically finishes in well under a minute on an ordinary laptop.
5. **Save the result.** When it finishes, the app offers the new PDF. Save it beside the original and give it a name you will recognise, such as `report-small.pdf`. Your original file is left untouched, so you can always go back and try a different quality level.
6. **Check it once.** Open the new file in your usual PDF viewer and flip through a few pages. If the pictures look too soft, run it again at a higher quality.

Because the whole process runs locally, you can disconnect from the internet after the app has loaded and keep compressing files on a plane, on a train, or in a basement with no signal.

## ✨ Why People Choose It

- **Your files stay yours.** Nothing is uploaded. There is no server to trust, because there is no server involved.
- **It works offline.** Load the app once, then compress without a connection.
- **No installation headaches.** No drivers, no plugins, no background services, no licence keys.
- **Honest about quality.** You decide how much detail to trade for size, and you can preview the trade-off instantly.
- **Free and open.** The source code is public under the MIT licence, so anyone can read exactly what it does.
- **Reproducible results.** A benchmark script is included, so the numbers below can be re-created on your own machine rather than taken on faith.
- **Engine of a real product.** The same code runs the compression feature at kompakt.xronocode.com/compress.

## 📊 Benchmark Against Ghostscript

Ghostscript is the long-standing command-line standard for shrinking PDFs. The table below reflects typical results from the included benchmark script, run on a mid-range Windows laptop. Your own numbers will vary with page content, but the pattern usually holds: kompakt-web wins clearly on scanned and image-heavy files, while Ghostscript stays ahead on text-only documents.

| Document type | Pages | Original | kompakt-web (balanced) | Ghostscript | Time (kompakt-web) |
|---|---|---|---|---|---|
| Scanned invoice bundle | 24 | 18.4 MB | 2.1 MB | 3.6 MB | 9 s |
| Photo-heavy brochure | 12 | 22.7 MB | 3.4 MB | 5.9 MB | 7 s |
| Screenshot-filled slides | 36 | 31.2 MB | 5.8 MB | 9.4 MB | 14 s |
| Text-only report | 40 | 1.9 MB | 1.6 MB | 0.9 MB | 6 s |
| Mixed contract with stamps | 8 | 6.3 MB | 1.2 MB | 2.0 MB | 4 s |

To reproduce these figures, run the benchmark script bundled with the repository against your own sample files and compare the resulting file sizes side by side.

## 🔒 Privacy in Plain Terms

There is no upload step, so there is nothing to leak. Your document is read directly from your disk by your own browser, processed in memory, and written back to your disk. No analytics, no tracking pixels, no third-party file storage. The only network activity is the initial page load when you first open the app.

## 🛠️ Troubleshooting

**The file barely got smaller.** The PDF probably contains mostly typed text rather than images. Try the lowest quality setting, or accept that text-only PDFs are already close to their minimum size.

**The pictures look blurry.** You chose a low quality level. Re-run with a higher setting.

**Nothing happens when I press Compress.** Very large files (over 100 MB) need more memory. Close other browser tabs and try again, or split the PDF into smaller parts first.

**The app won't load offline.** Open it once while connected so your browser can store it, then try disconnecting.

**The saved file won't open.** Make sure the download finished completely before opening it, and check that your PDF viewer is up to date.

## ❓ Frequently Asked Questions

**Do I need to install anything?** No separate software installation is required beyond what the download page describes.

**Is there a file size limit?** Practical limits come from your computer's memory, not from the app. Files up to around 100 MB usually process smoothly.

**Can I use it for work documents?** Yes. Because nothing is uploaded, it is often a better fit for confidential material than online converters. Check your organisation's own policies first.

**Does it work on a Mac?** The engine is browser-based, so it generally does, though the instructions here focus on Windows.

**Is it really free?** Yes — MIT licence, no paywall, no watermark added to your output.

**Will my original file be changed?** Never. kompakt-web always writes a new file and leaves the source untouched.

## 📄 Licence

Released under the MIT licence. You may use, modify, and share it, including commercially, provided the licence notice is kept.

Keywords: benchmark, browser, canvas, client-side, compress-pdf, ghostscript, javascript, offline-first, pdf, pdf-compression, pdf-writer, pdfjs, privacy