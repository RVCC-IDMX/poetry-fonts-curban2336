# Typography assignment analysis

**Student:** curban2336
**Poem:** "Stopping by Woods on a Snowy Evening" by Robert Frost
**Analysis date:** November 11, 2025 at 9:52 AM ET

## Strengths

- Successfully implemented 2 variable fonts in WOFF2 format (Merriweather-Italic and Quicksand)
- Proper use of `font-display: swap` on all @font-face declarations
- Excellent font preloading implementation for critical fonts
- Strong use of CSS custom properties for fluid typography system with clamp()
- Comprehensive typography scale from `--text-base` to `--text-3xl`
- Font choices align well with poem's winter theme
- Good accessibility considerations with focus states and color contrast
- Implemented interactive features (copy button, line hover effects)

## Areas for improvement

- Font-family naming is confusing: both fonts are named 'Inter' despite pointing to different files (Merriweather and Quicksand)
- One instance of fixed font-size in `.poem-image figcaption` (0.9rem) instead of using clamp()
- Consider using CSS custom properties for the fixed sizing to maintain consistency

## Technical implementation

- Uses clamp() for all major text sizing through CSS custom properties
- Good semantic HTML structure with proper ARIA labels
- Font weights properly declared for variable fonts
- Responsive images with srcset and proper loading strategies
