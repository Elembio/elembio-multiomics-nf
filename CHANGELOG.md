# Changelog

All notable changes to the public `elembio-multiomics-nf` releases are documented
in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [2.2.3]

### Added
- Document default 3′ gene inclusion: protein-coding and lncRNA genes (~55,000 on
  GENCODE v47), counted in 3′ UTRs and exons (introns off unless enabled).

### Fixed
- The SpatialData object is built from the run manifest written by cells2stats, so it
  carries the same wells and tissue sections as the cell tables.

## [2.2.2]

### Changed
- Faster splitting of polony parquet files into per-tile Wells layout on large
  single-well runs (one pass over the combined file instead of one scan per tile).
  Ships with elembio-diss-tools `1.1.1`.

## [2.2.1]

### Fixed
- Large single-well runs: more walltime for splitting polony parquet files into
  per-tile Wells layout so the step is not killed mid-run on big canvases.

## [2.2.0]

### Added
- Optional Cellpose re-segmentation before analysis: set `c2s_process_segmentation`
  to recompute cell and nuclear masks (`cells2stats analyze --process-segmentation`).
  Use `c2s_cell_segmentation_model` to choose a model (cell-type keyword, model
  filename, or `s3://` / `gs://` URL). New masks write to `OUTPUT/CellSegmentation`.
  Mutually exclusive with `segmentation_dir` (read existing masks vs write new ones).
  Uses the existing cells2stats `2.0.0` image; default remains off.

### Fixed
- Large single-well / high-polony runs no longer run out of memory when merging
  polony parquet files. Ships with elembio-diss-tools `1.1.0`.

### Changed
- Default elembio-diss-tools image `1.0.0` → `1.1.0`.
- Lower memory and CPU requests for polony merge, split, identify, and categorize
  steps after the merge fix (same results; less over-provisioning).

## [2.1.0]

### Added
- Mouse genome: `--genome GRCm39` selects the GRCm39 reference with the GENCODE
  vM39 annotation.

## [2.0.1]

### Fixed
- Single-well / high-polony runs: `PROCESS_READ_ASSIGNMENTS` escalates memory and
  walltime on retry; first-attempt walltimes raised for `CELLS2STATS`,
  `BUILD_SPATIALDATA`, and `TAG_BAM` so large canvases no longer fail at the
  previous fixed limits.

## [2.0.0]

First stable release. No workflow changes since `2.0.0-rc7`.

### Changed
- Container images now have defaults: each release runs the cells2stats,
  bases2fastq, elembio-diss-tools and elembio-spatialdata-build images it was
  validated with, so no container parameters are needed at launch. Any url/tag
  can still be overridden (see [Container images](README.md#container-images)).

## [2.0.0-rc7]

### Changed
- Tools move to their stable releases: cells2stats `2.0.0`, bases2fastq `3.0.0`,
  elembio-diss-tools `1.0.0` and elembio-spatialdata-build `1.0.0`. No workflow
  changes.

## [2.0.0-rc6]

### Changed
- 3' read-to-parquet conversion no longer waits for cell segmentation
  (`cells2stats`) to finish — it now runs in parallel, speeding up runs where
  segmentation is slow (notably single-well runs). Per-cell spatial metrics are
  unchanged; they are still computed later from the authoritative cell-stats table.

## [2.0.0-rc5]

### Changed
- STAR alignment now scales its time limit across retries (3h on the first
  attempt, up to 12h over four attempts) instead of a fixed 2h, so large
  libraries that need longer are retried with more wall-clock rather than
  failing outright.

## [2.0.0-rc3]

### Fixed
- `-profile test` now provisions resources sized for a workstation smoke run, so
  the documented test can run outside the cloud environment.
