# Pinyin Converter: source code of the Opera and Firefox packages

Pinyin Converter is a browser extension that puts pinyin above Chinese text. Paste or select a text, and every character gets its reading right above it. The same panel also has a translator, a reader for PDF files, text recognition for pictures, and a voice that reads Chinese aloud. The language models for these run on your own computer and are downloaded the first time you use them.

This repository holds the source code from which the packages for Opera and Firefox are built. It is here so that the store moderators (and anyone curious) can see what the extension does and rebuild it.

## Website

The extension has a website: **[pinyinconvert.com](https://pinyinconvert.com)**. There you can read about the extension, how it works in each browser, and what it does with your data. The website is a separate project and is not part of this repository.

## The extension and the website are separate

- The extension is what this repository builds. It is installed from the browser's own store (Chrome, Edge, Firefox, Opera).
- The website, pinyinconvert.com, is a normal site with guides and the privacy policy. You do not need it to use the extension.

## How to build

Everything about the build, step by step, is in [README_BUILD.md](README_BUILD.md). In short, you need Node.js 24 and the `zip` tool, and one command makes the package:

    STORES=opera node scripts/build-stores.mjs

Use `STORES=firefox` for the Firefox package. No npm packages are needed.

## What is in the folders

- `extension/`: the extension itself, written as plain JavaScript, HTML and CSS (no bundler, no minifier).
- `scripts/`: the build script and the scripts that generate dictionaries, language files and the model list.
- `brands/`: product names and store texts for every language.

## Third-party code

The extension includes, unmodified, the builds of pinyin-pro, PDF.js, ONNX Runtime Web, the Bergamot translator and sherpa-onnx. They are listed with versions in README_BUILD.md. Each keeps its own license.

## Contact

info@pinyinconvert.com
