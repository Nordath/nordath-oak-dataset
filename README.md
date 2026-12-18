<a name="readme-top"></a>

<br />
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/nordath-icon-white.png">
    <img src="assets/nordath-icon-black.png" alt="nordath-oak-dataset" width="140">
  </picture>
  <h3 align="center">nordath-oak-dataset</h3>
  <p align="center">Annotated test files for Oak: images, text, video and audio with their expected result.</p>
</div>

## Table of Contents
- [About The Project](#about-the-project)
  - [Built With](#built-with)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#usage)
- [Labels](#labels)
- [Index](#index)
- [Repository Layout](#repository-layout)
- [License](#license)

## About The Project

**nordath-oak-dataset** is the test set used to check [Oak](https://github.com/Nordath/nordath-oak), Nordath's content verification tool. It holds 44 files: real photos, AI-generated and AI-edited images, documented photomontages, fabricated edits whose exact area is known, official C2PA test files, files that went through a social network or a screenshot, texts, PDFs, a video and two audio recordings. Each file comes with the result Oak should reach, in `index.csv`.

The files come from Wikimedia Commons, the C2PA public test files, Wikipedia and Wikinews, and from Oak's own tools (`tools/testset/` in `nordath-oak`), which derived the edits, recompressions, screenshots and documents from them. Accounts, organisations and posts marked as fictional are invented for the test.

### Built With
* [![Wikimedia Commons](https://img.shields.io/badge/Wikimedia_Commons-006699?logo=wikimediacommons&logoColor=white)](https://commons.wikimedia.org/)
* [![C2PA](https://img.shields.io/badge/C2PA-test_files-000000)](https://github.com/c2pa-org/public-testfiles)
* [![CSV](https://img.shields.io/badge/Index-CSV-6E6E6E)](index.csv)

## Getting Started

### Prerequisites
* SSH access to GitHub (`git@github.com:Nordath/...`)
* About 115 MB of free space

### Installation
```sh
git clone git@github.com:Nordath/nordath-oak-dataset.git
cd nordath-oak-dataset
sha256sum -c SHA256SUMS --quiet   # every file intact
```
In the `nordath-dev` workspace it lives in `repos/nordath-oak-dataset`.

## Usage

Submit a file to Oak (locally: `scripts/oak.sh` in `nordath-dev`, then http://localhost:3200) and compare the verdict and the flagged areas with the file's row in `index.csv`. The folder a file sits in is its label, so a whole folder can be run as one batch: everything in `images/authentic/` should come out authentic, everything in `images/ai-generated/` as AI.

Known hard cases are noted in the `notes` column, for example `images/authentic/sao-paulo-pharmacy-sign.jpg`, which most AI-image detectors wrongly call generated, and AI-written text, which stays a weak indicator.

## Labels

Every file sits at `<media>/<label>/<file>`.

| Label | Meaning |
|---|---|
| `authentic` | Real content. Global edits (crop, light), recompression, format conversion and screenshots keep it authentic |
| `ai-generated` | Made entirely by an AI model, including when disguised with fake camera metadata |
| `ai-edited` | Real content with an AI-generated part (pasted area, inserted shots, synthetic voice) |
| `edited` | Manipulated without AI: splice, clone stamp, added text, local colour change, photomontage |
| `miscaptioned` | Real photo published with a false caption |
| `fabricated` | Invented document (fictional organisation, figures and quote) |
| `c2pa-valid` | C2PA manifest with a valid signature |
| `c2pa-tampered` | C2PA manifest whose signature, data hash or content was altered |

## Index

`index.csv` (UTF-8, comma-separated) has one row per file:

| Column | Content |
|---|---|
| `path` | Path of the file in this repository |
| `media` | `image`, `text`, `video` or `audio` |
| `label` | One of the labels above |
| `origin` | `commons`, `c2pa-testfiles`, `wikipedia`, `wikinews`, `gemini`, `derived` (made from Commons files) or `nordath` |
| `expected` | What Oak should find |
| `true_area` | Where the change is, when known: `x y width height` as fractions of the image, origin at the top left; for video and audio, a time range |
| `source` | Original page (several joined by `+` for a derived file) |
| `licence`, `author` | Licence and author of the source |
| `notes` | Metadata kept or lost, software written in EXIF, known false alarms |

`SHA256SUMS` holds the fingerprint of every file, the same SHA-256 Oak shows in a case file.

## Repository Layout
```
images/
  authentic/        12  real photos, including recompressed, converted and screenshot copies
  ai-generated/      7  AI images, including a recompressed one and one with fake EXIF
  ai-edited/         2  real photos with an AI-generated part
  edited/           10  documented photomontages and fabricated edits with known area
  miscaptioned/      1  fake social post with a real photo
  c2pa-valid/        2  official C2PA test files, valid signature
  c2pa-tampered/     3  official C2PA test files, broken signature or data
text/               4  AI-written and human-written text, real and invented PDFs
video/              1  montage of real and AI shots
audio/              2  real voice, voice with a synthetic passage
index.csv           expected result, true area, source and licence of every file
SHA256SUMS          fingerprint of every file
```

## License

Each file keeps its source's licence, listed in `index.csv`; files made by Nordath and the annotations are proprietary. See [LICENSE](LICENSE).

<p align="right">(<a href="#readme-top">back to top</a>)</p>
