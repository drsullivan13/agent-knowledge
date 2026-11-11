## Restore a missing PDF photo-credit link after slide export
**Date:** 2026-11-11
**Context:** macOS, local PowerPoint-to-PDF export with LibreOffice and pypdf
**Tags:** pdf, links, photo-credit, pypdf, versioning

### Problem / Observation

A slide had a source URL in the image settings and speaker notes. The exported PDF showed the photo and credit but had no first-page link annotation. Notes do not travel with a normal slide PDF.

### Resolution / Insight

Inspect the exported PDF's link annotations, not only the editable deck. Use the credit text's bounding box to add a borderless URL to the PDF. Preserve the PDF catalog with clone_from and compare the extracted text page by page. Give revisions their own filenames and verify the original file hashes using shasum -a 256 -c.

### Commands / Code

Find the source credit with `pdftotext -f 1 -l 1 -bbox slides.pdf -`. PDF link rectangles use bottom-origin coordinates, while pdftotext reports top-origin positions. On a 540-point page, text near y=495–507 sits near y=33–45 in PDF coordinates.

```python
from pypdf import PdfReader, PdfWriter
from pypdf.annotations import Link

old = PdfReader("slides.pdf")
writer = PdfWriter(clone_from="slides.pdf")
writer.add_annotation(page_number=0, annotation=Link(
    rect=(522, 31, 739, 46), url=verified_source_url, border=[0, 0, 0]
))
writer.write("slides-linked.pdf")
new = PdfReader("slides-linked.pdf")
assert [p.extract_text() for p in old.pages] == [p.extract_text() for p in new.pages]
assert new.pages[0]["/Annots"][-1].get_object()["/A"]["/URI"] == verified_source_url
```
