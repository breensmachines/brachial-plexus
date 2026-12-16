# Brachial Plexus Neurogram Playground

A browser-based teaching sandbox for reading the brachial plexus on sagittal MRI. It was built from Matt B's segmentations and his talk on plexus anatomy.

It runs entirely in the browser as plain static files, with no build step and no server code.

## Cases

| Case | What it is |
| --- | --- |
| Ideal plexus | An idealized normal-calibre plexus on a stylized, artifact-free MRI |
| Thickened plexus | Matt B's Visage segmentation of a thickened plexus (3D STIR SPACE post-contrast) |
| Normal · left (reference unilateral) · Case B | The reference normal unilateral case |
| Normal · bilateral | A normal bilateral exam (3D STIR SPACE) |
| Fascicle wire sculpture (on the ideal plexus) | The ideal plexus as a bundle of strands coloured by root. Hover a strand to see its nerve and the roots that supply it; **Wiring map** shows the whole layout as a subway map |
| Visible Human Female · left (cryosection) | Colour cryosection photographs of the left neck and shoulder, segmented by Matt B with the playground's ROI tool |
| CT neck with contrast · unsegmented | No labels: find each level yourself |

## Modes

- **Explore**: 3D surfaces with MIP, linked sagittal, coronal and axial slices, a structure legend and a plexus diagram.
- **Sagittal walk**: steps through roots → trunks → divisions → cords → branches.
- **Quiz**: name a highlighted structure.
- **Compare**: four sagittals side by side (by default the ideal, cadaver, thickened and normal plexus), kept at the same level along the plexus. Each panel has a small 3D view showing where its sagittal plane cuts. Drag or scroll to move along the plexus; right-drag (or shift-drag) to set window/level; double-click resets the window.

The layout switches to a one-view-at-a-time phone version on small screens. On a phone it opens on the thickened plexus in 3D: double-tap to step through 3D, sagittal, coronal and axial, and use ◀ ▶ beside the case name to change case.

Hover over any structure, in 3D or on a slice, to see its name.

## Publishing on GitHub Pages

1. Put every file from this folder at the top level of the repository, next to `index.html` (the GitHub "Add file → Upload files" button is fine).
2. Go to **Settings → Pages**.
3. Choose **Deploy from a branch**, then select `main` and `/ (root)`.

The included `.nojekyll` file makes Pages serve the files as they are.

To try it locally, run `python3 -m http.server` in this folder and open http://localhost:8000. Opening `index.html` directly from disk won't work, because browsers block local data fetches.

## Notes

- Edits, notes and seed ROIs made in this copy are saved only in the viewer's own browser (localStorage).
- Image volumes are de-identified 1 mm resamples stored as PNG mosaics. They contain no DICOM headers.
- The cryosection images come from the Visible Human Project® of the U.S. National Library of Medicine (female data set), shown here at 0.5 mm as JPEG mosaics. The segmentation is built in the browser from Matt B's ROI outlines in `vhfL_rois.json`.
