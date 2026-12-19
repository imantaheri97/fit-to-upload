# Fit to Upload

**[Open Fit to Upload online](https://imantaheri97.github.io/fit-to-upload/)**

Prepare photos and PDFs for sites with strict upload limits. Files stay on your device. No account, server or installation required.

[Download beta ZIP](https://github.com/imantaheri97/fit-to-upload/releases/download/v0.6.0-beta.2/fit-to-upload-en.zip) · [Release notes](https://github.com/imantaheri97/fit-to-upload/releases/tag/v0.6.0-beta.2) · [نسخهٔ فارسی](https://github.com/imantaheri97/ja-bede)

## Run offline

Extract the entire ZIP and open `index.html` in a current browser. Keep the bundled fonts and scripts together. For example, if a form accepts photos up to 200 KB, drop a photo, choose **200 KB**, select **Prepare photo** and check the final dimensions and byte count before downloading.

Report problems in [Issues](https://github.com/imantaheri97/fit-to-upload/issues) with your browser version, file type, target size and steps to reproduce. Issues are public. Please use synthetic examples and keep personal documents private.

## Five tools

1. **Photo** accepts still JPEG, PNG and WebP. More settings controls the format and long edge. An untouched file retains metadata. Check Remove metadata to rebuild from oriented pixels without camera or location tags.
2. **Compress PDF** first tries rewriting the document and recompressing eligible RGB or grayscale JPEG streams while preserving text. A document that already fits passes through unchanged by default. Opting into rasterization removes searchable text, links and interactive features. Compare every page with the original before sharing. Some fonts, codecs or layers may render differently. Encrypted documents, forms and detected signatures are rejected. Avoid signed documents and keep the original.
3. **Photos to PDF** lets you add, reorder, rotate or remove up to 12 photos. Choose matching pages, A4, or exactly two photos for a single front-and-back card sheet. Transparent areas become white. The cap covers the entire PDF, including overhead.
4. **ID & documents** includes editable example presets. Verify the actual dimensions with the destination. Choose padding to preserve the whole picture or position a crop with the sliders. Blackout replaces pixels on the new image. Check coverage and watermark readability in the final file.
5. **Upload checker** tests the supplied conditions before and after processing. Set exact dimensions, format and opacity for images or a page maximum for PDFs. Optionally require ASCII filenames. Excess pages are never deleted automatically. Passing the checks does not guarantee acceptance by another site.

## Limits and privacy

1 KB = 1,000 bytes. 1 MB = 1,000,000 bytes. Limit inputs to 30 MB total, PDFs to 30 pages and images to 16 megapixels and 8192 pixels per side. Results depend on content and browser encoding. Files over the chosen cap are never offered for download.

Processing is local. Hosted copies request static application assets from the host. The app does not upload or persist your files. Save a copy using Download. Structural PDF processing may retain metadata and attachments. Image metadata removal does not apply to PDFs.

The project code is licensed under the [MIT License](LICENSE). [Vazirmatn](OFL.txt) and [bundled dependencies](THIRD-PARTY.txt) retain their respective licenses.

## Preview

![English mobile view](screenshot.png)

## Static hosting

Keep the files together at the root of a separate repository. For GitHub Pages use the branch root as the publishing source. No server-side processing or build command is required. Keep the license files with the site.
