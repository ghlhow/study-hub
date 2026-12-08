# Study Hub

Interactive, self-contained HTML conceptual study guides hosted on GitHub Pages.

## Folder Structure Convention

All study guides follow a 3-level **Subject → Course → Unit** hierarchy:

```text
study-hub/
├── index.html                        # Main Study Hub directory
├── math/
│   ├── algebra2/
│   │   ├── unit2.html                # Unit 2: Quadratics, Complex Numbers & Modeling
│   │   ├── unit3.html                # Unit 3: Polynomial Functions, Theorems & All Zeros
│   │   └── unit4.html                # Unit 4: Rational Functions & Equations (Exam Prep)
│   └── ap-calculus/
│       └── unit4.html                # Unit 4 (Sections 4.1–4.3)
├── science/
│   ├── biology/
│   ├── chemistry/
│   └── physics/
├── english/
└── social-studies/
```

## Guidelines
- **Privacy**: Because this repository is public for GitHub Pages hosting, do not include personal names or private account information in filenames or page content.
- **Self-Contained**: Each unit `.html` file should work cleanly on desktop browsers and iPad Safari without external build steps.
- **Navigation**: Include a `← Back to Study Hub` link (`../../index.html`) on each unit page and add a card to `index.html` when publishing a new unit.
