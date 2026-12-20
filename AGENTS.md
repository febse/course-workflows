# Agent guide: course-workflows

- `build.yml` renders the book; `publish.yml` calls it and deploys to GitHub Pages. Keep both generic: no course names.
- New behaviour goes behind an input with a default that keeps current courses unchanged.
- A change that alters existing behaviour is a new major tag (`v2`); courses update their stubs by hand.
- `templates/` holds the stubs copied into the courses; keep them in sync with the inputs above.
