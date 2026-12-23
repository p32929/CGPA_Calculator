# Changelog

What changed in CGPA Calculator, newest first. The versions (1.0, 1.1 and E) are the ones named in the program file names and in the old README; there are no tags or releases.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Docs: README rewritten in plain English, with build and run steps, a link to the Android version, a Sponsor button (Buy Me a Coffee), a new share and support footer and a "You might also like" row of other apps.

## [E] - 2016-11-29

### Added

- `CGPA_Calculator E.c`, the "what if" version: after the table, type a subject's number and the GPA you expect, and it shows your new CGPA. Type `0` to stop.
- The E version saves your subjects to `z.txt`.

## [1.1] - 2016-11-12

### Changed

- Shorter questions while you type in your subjects.
- The CGPA line is shorter and easier to spot.

### Fixed

- The table of subjects lines up, even with long subject names.
- The program now ends cleanly when it is done.

## [1.0] - 2016-11-09

### Added

- First version: a terminal CGPA calculator in C. Type in each subject's code, credit hours and GPA, and it prints a table of every subject with its total, then your CGPA, weighted by credits.
