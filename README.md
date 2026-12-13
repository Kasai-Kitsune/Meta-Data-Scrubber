Ever want to upload or use an asset or file somewhere but are concerned that it might have identifying metadata in it that you either missed, can't be bothered to remove yourself, or didn't know about? yeah me too. So I made this tool for myself. Anyway.....

## Meta Data Scrubber!

A browser-only pair of tools. Meta Data Scrubber strips common embedded metadata from supported images and documents; PhosphorCrush is a companion for shrinking images back down when scrubbing pads the size back up. Nothing is uploaded; all processing happens in your tab.

## Files

index.html: landing page with description and launch links for both tools.

Meta_Data_Scrubber.html: the metadata cleaner. Fully self-contained.

Phosphor_Crush.html: the companion image compressor. Fully self-contained.

Open either file directly in a browser, or use the hosted version.

## Meta Data Scrubber: what it does

Images (PNG, JPG/JPEG, WebP, HEIC/HEIF): visible pixels are decoded and redrawn onto a new image. HEIC/HEIF is converted to PNG (tool limitations and compatibility reasons, should preserve transparency). PNG/WebP transparency is kept, and the result says when transparent pixels were found. Original metadata is not intentionally carried over.

Animated WebP, APNG and GIF are not supported and will be rejected. Static WebP and PNG files work normally.

Cleaning modes: Standard and Maximum differ only in how images are re-encoded. Maximum writes JPEG and WebP at higher quality (slower, and the file may be larger). PNG output is lossless either way, so the modes behave the same for PNG and HEIC.

Documents (PDF, DOCX, XLSX, PPTX, ODT, ODS, ODP):

· PDF: removes every entry in the document info dictionary (title, author, subject, keywords, creator, producer, dates, and any custom keys), deletes the document-level XMP metadata stream where author names often hide, and blanks the author name on review comments and markup annotations. A catch-all cleaner cannot reliably strip digital signatures, so they are not removed. The rewrite makes the signature invalid, and signer details can remain in the signature dictionary; the result warns you.
· Office/ODF: unzips and removes metadata XML files (docProps, customXml, meta.xml) before repacking with compression. Signature parts (_xmlsignatures, META-INF/documentsignatures.xml, META-INF/macrosignatures.xml) are kept and reported, because a catch-all cleaner cannot reliably strip a signature; the rewrite makes any signature invalid. Package references to removed parts are removed too, so Office does not ask to repair the file. customXml is removed by default; the "Keep customXml parts" option leaves it in place, because removing it can break Word content controls or data bindings.
· Word files (DOCX): author names and initials on tracked changes, comments and the modern-comments people list are blanked out. The changes and comments themselves are kept, just no longer attributed to anyone.
· Excel files (XLSX): comment author names, threaded-comment people entries and legacy comment shape author names are blanked out.
· ODF files: tracked-change author names are blanked out.

Metadata preview: before cleaning, the selected file is scanned locally and the fields the cleaner can see are listed under "2. Metadata preview". Images show dimensions where the browser can decode them, transparency and common EXIF/GPS/XMP/IPTC/PNG text/ICC fields; HEIC metadata and alpha are not parsed. PDFs show Info entries, XMP, comment authors and signatures. Office/ODF files show document properties, comment/change authors, customXml parts and signature parts. Metadata rows are marked REMOVES, BLANKS or KEPT; file facts and counts are not. The panel reflects the current "Keep customXml parts" setting. Animated PNG/WebP is flagged as unsupported. Long lists are capped and end with a More row. It is a preview of common fields, not a full audit, and it never uploads or changes the file.

Filenames: replaced with a random string (crypto.getRandomValues) from your chosen character sets (lowercase, uppercase, digits, safe symbols). Original extension is kept (or the real output extension when the browser cannot write the requested format, and .png for HEIC).

Optional: SHA-256 fingerprints of input and output can be shown locally (off by default).

Batch mode: select many files at once. Each file is cleaned separately and the finished files are downloaded as one zip. Files with the same name are kept apart inside the zip. For a long batch, "Cancel batch" stops before the next file; the file already in progress finishes, and the completed files are packed into the zip (a single completed file downloads as a normal file). The result says how many files were completed.

## ⚠️ Note on file size

Removing metadata can sometimes increase file size, especially when converting HEIC to PNG. This is normal and happens because re-encoding may use different compression parameters or switch to a lossless format. The tool reports the cleaned size alongside the original, so you can decide if the trade-off works for you. If it bothers you, that's what PhosphorCrush is for.

## PhosphorCrush: what it does

A companion re-encoder aimed at undoing the size bump scrubbing (or anything else) can leave behind. Takes PNG, JPG/JPEG, WebP, and HEIC/HEIF, and handles many files at once in your tab. Animated GIF, APNG and animated WebP are rejected, because re-encoding them would keep only the first frame.

You set a target size reduction and a quality floor it won't drop below; it searches for the smallest output that still clears both. Format can stay on auto (defaults to WebP) or be forced to JPEG, PNG, or WebP. Transparent images stay transparent by default, and the results mark whether transparency was kept or flattened by a forced JPEG. There's also an optional palette-reduction pass, with a choice of no dithering, 4×4 Bayer, or Floyd-Steinberg, for a more aggressive, deliberately lo-fi crunch. If the re-encode ends up larger than the original, the original is kept instead (unless palette reduction is on, or the source is HEIC and must be converted to WebP). Finished files can be downloaded one at a time or bundled into a ZIP; duplicate file names are kept apart inside the ZIP.

## What it doesn't claim

Meta Data Scrubber is a metadata cleaner, not a forensic guarantee. It removes the metadata types it knows about; it does not promise removal of every unknown or proprietary structure. For PDFs, page-level and embedded-file metadata and signature dictionaries are not touched; for Office/ODF files signature parts are kept and some application-level metadata may remain in other XML parts. Unsupported file types are rejected outright rather than reported as "clean." Both tools redraw pixels through the browser canvas, so source colour profiles are not preserved; wide-gamut images can shift colour slightly. PhosphorCrush does not deliberately scrub metadata, but its canvas re-encode usually drops EXIF/GPS and the source colour profile, and it is a size reducer first, so run the scrubber first if a deliberate metadata clean is what you need.

## Supported formats

Type       Meta Data Scrubber                        PhosphorCrush
Image      PNG, JPG/JPEG, WebP, HEIC/HEIF (→ PNG)     PNG, JPG/JPEG, WebP, HEIC/HEIF
Document   PDF, DOCX, XLSX, PPTX, ODT, ODS, ODP       None

Not supported by either tool: DNG/RAW, GIF, APNG, animated WebP, video, audio, archives, and uncommon containers.

## License

Apache License 2.0. See LICENSE.

## Android app (OUTDATED, is the previous model that may lack some current features).

My latest release includes an Android apk for installing and running this tool locally as an app. It is only self/debug signed, so it will trip Android warnings. It is safe however, it is the same code here, just deployed by Median. Unfortunately it will have to have internet because it pulls from this page. This is due to the limitations of how it was built. If you really needed to work offline you can just download the raw HTML elements from the source code. Note that HEIC conversion, PDF cleaning, and Office/ODF cleaning load their libraries from a CDN the first time they are used, so those need a connection even when the HTML file is saved locally.
