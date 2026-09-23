# Decibel — Amplify Procurement Maturity Assessment

The public website version of Decibel, Amplify's free procurement maturity assessment.

- `index.html` is the whole tool: one self-contained page.
- `.nojekyll` tells GitHub Pages to serve the files exactly as they are.

## Updating the tool

Do not edit `index.html` by hand. Content and scoring live in the Decibel Content & Logic workbook, which is kept by Amplify (not in this repository).

1. Edit the workbook and bump Settings → version.
2. Run `python decibel_build.py <workbook>.xlsx index.html` to regenerate the page.
3. Upload the new `index.html` here (Add file → Upload files → Commit). The live site updates within a minute or two.
