# WFST Fast-track Pipeline

[中文版本](./WFST_fast_track.md) · [Back to the README](./README.md)

The WFST fast-track pipeline processes incoming observations in batches, with near-real-time single-exposure image processing based on the LSST Science Pipelines and Slurm. It synchronizes processing status and results to MongoDB for subsequent queries and analysis. It complements, rather than replaces, the deeper processing, joint calibration, coaddition, and image differencing described in the main cookbook.

## 1. Daily workflow

Observation dates refer to the date on which the observing night starts (China Standard Time). For example, on 29 December 2026, the preceding observing night is `261228` and the upcoming night is `261229`.

1. **Check the preceding night.** Use the observation monitoring page to compare the total number of observations, raw data transfer status, and processing progress (`progress`). Check the Slurm `ftSingle` jobs as well. Raw data may continue to arrive until the following evening; a temporary gap in new data or an empty queue does not establish that the night's processing is complete. Proceed only when the entire night's data have been transferred and processed and the relevant jobs have finished.
2. **Organize and preprocess the data.** Read the observation and quality-control (QC) logs, organize the data and exposure lists, copy the required files from raw storage, and perform raw image preprocessing, including overscan and bias subtraction and assembly of the CCD readout channels. Start each stage only after the previous stage succeeds.
3. **Update the master flats.** Inspect the filters represented by valid flat exposures from the preceding night. Build new master flats or retain the most recent valid versions, as appropriate. Certify the verified flats into the Butler CALIBRATION collection for the upcoming night's validity interval.
4. **Start the night's fast-track pipeline.** Launch the controller in the background only after all preparation has succeeded and night has fallen at Lenghu. If the preceding night's data remain incomplete, continue waiting even after nightfall.

## 2. Master-flat selection

WFST observes through six filters: `u`, `g`, `r`, `i`, `z`, and `w`. Each filter requires a master flat covering all nine CCDs. Use the most recent valid master flat where possible.

| Valid flats from the preceding night | Action |
| --- | --- |
| All of `u,g,r` are available | Build and certify the ugr group together; the collection name normally has no filter suffix. |
| Any of `w`, `i`, or `z` is available | Build the required master flats separately using the actual flat visit range and filter, with the corresponding suffix on each collection. Update the ugr group as well if all three ugr filters are available. |
| Only one or two of `u`, `g`, `r` are available, or no valid flats are available | Do not build a new ugr master flat; retain the most recent valid ugr group and other filters. |

Retain the previous valid version for each filter without a usable new flat. Never replace the complete ugr group with an incomplete one. Before certification, check the collection, filter, and detector coverage; afterward, read back the flats for all 54 filter–CCD combinations and verify their validity interval (normally 09:00 that day to 09:00 the next day, China Standard Time).

## 3. Batch processing throughout the night

The background controller polls MongoDB for science exposures that have arrived but have not been processed, creates a batch CSV list, and submits Slurm jobs:

```text
Raw data transfer complete
  → Create a batch list (pulled)
  → Copy raw data and solve the initial WCS (ftCopyWcs)
  → Raw image preprocessing (ftPrep)
  → Butler ingest and single-exposure processing (ftSingle)
  → Single-exposure images, astrometric/photometric calibration, and source catalogs
  → Synchronize processing results to MongoDB
```

Slurm success dependencies (`afterok`) link the jobs within each batch. Dependencies also order the single-exposure jobs across batches. The controller continues polling for new data until the night's completion conditions are satisfied. For the underlying single-exposure processing algorithms and operations, see the [main cookbook](./WFST_pipe_cookbook_en.md).

## 4. Example operational commands

The following examples invoke existing WFST operational scripts on the server. This repository does not distribute those scripts or the production configuration. Use your installed LSST Science Pipelines, WFST instrument package, data paths, and Slurm configuration. While `sbatch --wait` waits for a job to end, its exit status, logs, and output products must still be checked. Run the following examples one stage at a time, not as an unattended script.

```bash
# Example dates: preceding observing night and upcoming night
PREV=261228
TODAY=261229

# Once the preceding night's data are complete, run each step in order.
# Stop if any preceding step fails.
cd /path/to/WFST_data
python pipe_ft_remove_prep.py "$PREV"
sbatch --wait 00a_log_to_raw.sh "$PREV"
sbatch --wait 00b_raw_preprocess_slurm.sh "$PREV"

cd /path/to/WFST_fast_track
# Run only when the criteria for building new master flats are met.
sbatch --wait ft_0103_ingest_build_flat.sh "$PREV"
# If needed, configure and run ft_03a_buildFlat.sh for the filter and flat visit range.
# Update the collection names and validity interval in ft_03b_certFlat.sh,
# verify the flats, then run:
sbatch --wait ft_03b_certFlat.sh

```

Run the following command separately, only after all preparation succeeds and night has fallen at the site:

```bash
nohup python ft_pipe_v2b.py "$TODAY" > /dev/null 2>&1 &
```

## 5. Operational checks and recovery

- If the observation or QC log for the preceding night is missing, pause until the log is available. A missing log does not mean no observations were taken.
- Use the monitoring page, Slurm job state, pipeline logs, and Butler output together to establish success. Submission or disappearance from the queue alone is insufficient.
- Record dates, job IDs, and outcomes for each daily stage. On failure, resume from the last verified successful stage, avoiding duplicate submissions, certification, launches, or premature removal of data.
