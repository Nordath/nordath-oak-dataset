<a name="readme-top"></a>

<br />
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/nordath-logo-white.svg">
    <img src="assets/nordath-logo-black.svg" alt="Nordath" width="220">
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

**nordath-oak-dataset** is the annotated dataset used to test the Oak tool.

### Built With
* [![Wikimedia Commons](https://img.shields.io/badge/Wikimedia_Commons-006699?logo=wikimediacommons&logoColor=white)](https://commons.wikimedia.org/)

## Getting Started

### Prerequisites
* SSH access to GitHub (`git@github.com:Nordath/...`)
* About 1.3 GB of free space (files and git history)

### Installation
```sh
git clone git@github.com:Nordath/nordath-oak-dataset.git
cd nordath-oak-dataset
sha256sum -c SHA256SUMS --quiet   # every file intact
```

## Usage

The dataset is used to test Oak: each file's verdict and flagged areas are compared with its row in `index.csv`.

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
| `origin` | `commons`, `c2pa-testfiles`, `wikipedia`, `wikinews`, `gemini`, `derived` (made from Commons files), `rapidata`, `pd12m`, `sa-v`, `fleurs`, `huggingface` (published collections, named in `source`) or `nordath` |
| `expected` | What Oak should find |
| `true_area` | Where the change is, when known: `x y width height` as fractions of the image, origin at the top left; for video and audio, a time range in seconds (`4.0-7.0 s`) |
| `source` | Original page (several joined by `+` for a derived file) |
| `licence`, `author` | Licence and author of the source |
| `notes` | Metadata kept or lost, software written in EXIF, known false alarms |

`SHA256SUMS` holds the fingerprint of every file, the same SHA-256 Oak shows in a case file.

## Repository Layout
```
images/
  authentic/         99  real photos, including recompressed, converted and screenshot copies
  ai-generated/      85  AI images, including recompressed ones and one with fake EXIF
  ai-edited/         14  real photos with an AI-generated or AI-filled part
  edited/            14  documented photomontages and fabricated edits with known area
  miscaptioned/      13  fake social posts with a real photo and a false caption
  c2pa-valid/        15  C2PA test files with a valid manifest
  c2pa-tampered/     13  C2PA test files with a broken signature, claim or data hash
text/
  authentic/         12  human-written texts and PDFs (Wikipedia, Wikinews)
  ai-generated/      13  texts written by a language model
  fabricated/        13  invented documents (fictional organisations, figures and quotes)
video/
  authentic/         37  real footage
  ai-generated/      33  videos from Sora, Veo, Hailuo and other models
  ai-edited/         12  real footage with an AI shot inserted
audio/
  authentic/         50  real voice recordings (speeches, interviews, readings)
  ai-generated/      49  synthetic voices and AI-generated songs
  ai-edited/         13  real recordings with an AI voice passage inserted
index.csv           expected result, true area, source and licence of every file
SHA256SUMS          fingerprint of every file
```

## License

The files made by Nordath, the index and the annotations are free software under the [GNU General Public License v3.0](LICENSE).
Every other file keeps its source's licence, listed in `index.csv`; see [LICENSES.md](LICENSES.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>
