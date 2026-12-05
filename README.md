![PHANTOM banner](assets/banner.svg)

# Project PHANTOM

A proposed local-first digital steganography, image analysis and forensic research studio, accompanied by a comprehensive professional software catalog for Ubuntu and Windows.

**Status:** documentation and planning; no application release yet.

## Scope

- Metadata and signed content provenance
- RGB/RGBA channels, bit planes and scientific image analysis
- Image, audio, video, text and optical steganography research
- Binary inspection, file carving and digital forensics
- Cryptographic education and reproducible forensic experiments
- Professional Linux, Windows, networking and development toolkit

## Documentation

- [Canonical project log and complete tool catalog](docs/PROJECT_LOG.md)
- [Project banner](assets/banner.svg)

## Proposed stack

Java 21, JavaFX, Gradle, optional external tool adapters. Final architecture and licensing remain open.

## Research principles

Use owned or authorized files, retain originals, verify provenance, document transformations, and distinguish detector findings from proof. No tool can establish authenticity simply from missing metadata.

## Development workflow

Maintain an append-only dated project log, track Global To-Do, and validate each module with synthetic fixtures and regression tests.
