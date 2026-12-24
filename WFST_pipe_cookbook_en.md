# WFST Pipeline cookbook | Process a night of observations with the LSST Science Pipelines

> **Before you start** Ask your instructor for your personal PostgreSQL configuration file. Check that the compute node can read `DATA`, `STACK`, `OBS`, `MAIN`, and `REF`. Set the paths and partition for your cluster as described in Section 2. Create a new working directory on shared storage and leave the input files unchanged.

**From one night of g-band exposures to a coadd and a difference image of the same field**

Open a WFST image and pick a star. Where is it on the sky? Do you measure the same brightness in both exposures? Will the star disappear when you subtract one image from the other? These questions introduce astrometry, photometry, and image differencing. Starting with 5 twilight flats and 10 science exposures, you’ll manage the data with `butler`, run the LSST Science Pipelines with `pipetask`, and read the results in Python.

This cookbook follows the tutorial format of [LSST Getting Started](https://pipelines.lsst.io/getting-started/index.html). The commands use the WFST instrument package and project settings installed on the server. Work through Sections 1–14 in order in **Bash on Linux**. You can skip subsections marked “Optional.” Check the results of each run before moving on. Refer to Section 15 for batch jobs and troubleshooting.

**What can you compare with the example run?** The results below come from LSST build b7722. We ingested all ten science exposures, processed visits 364253 and 364257 through joint calibration and coaddition, and used 364253 as the template for CCD4 of 364257. For the optional eight visits we checked the single-frame quantum graph only. If you change the inputs or software, check the dataset IDs and products before comparing numbers.

| Sections | Key question | What you’ll produce |
| --- | --- | --- |
| [1–3 Explore the data and set up your environment and repository](#start) | Which files will you use, and how will the pipelines find them? | Your own Butler repository, camera model, and sky map |
| [4–5 Set up reference catalogs and ingest exposures](#inputs) | How do you make the files in a directory searchable? | Gaia DR3, PS1, 135 raw dataset records, and 10 visits |
| [6–8 Build flats, calibrate individual exposures, and read images](#single) | How do you get sky positions and magnitudes from CCD counts? | flat, calexp, src, measurements of one star, and image previews |
| [9–10 Run joint calibration](#joint) | How do you put two exposures on a common astrometric and photometric system? | A joint solution, finalVisitSummary, and source and exposure tables |
| [11–12 Coadd images and measure sources](#coadd) | How do you project two images onto the same grid and measure the objects in them? | deepCoadd, a map of the number of contributing exposures, and a coadd source catalog |
| [13–14 Subtract images and check the results](#difference) | What changed between the two exposures? | An independent template, a difference image, a difference source catalog, and comparison plots |
| [15 Adapt, resume, and troubleshoot a run](#run) | What changes when you switch datasets or a run fails partway through? | Run logs, a guide to the project scripts, and troubleshooting steps |

<a id="start"></a>

## 1 Get to know the data

The data for this exercise are under `/path/to/WFST_quick_start`. Start by locating the three FITS files below. The `_4` suffix identifies CCD4.

```text
WFST_quick_start/
├── list_img_260810ugr.csv
├── list_flat_260810ugr.csv
├── raw_img/preprocessed_img_260810/
│   ├── SCI260810_21_57_40/WFC03642534_4.fits
│   ├── SCI260810_22_00_47/WFC03642574_4.fits
│   └── … other exposures and CCDs
└── raw_flat/flat_hdu_260810/
    ├── SCI260810_21_03_57/flat_WFC03642334_4.fits
    └── … other flats and CCDs
```

| Data | Exposure IDs | Exposure time | Role in this exercise |
| --- | --- | --- | --- |
| g-band twilight flats | 364233–364237 | 0.36–0.45 s | Combine all five exposures to make one master flat per CCD |
| g-band science images | 364253, 364257 | 30 s | Use these two exposures of the same field, MPS_S00402, for the main exercise |
| g-band science images | 364254–364256 | 30 s | Practice single-frame processing on three neighboring MPS fields |
| g-band science images | 364502–364506 | 75 s | Practice single-frame processing on five different DHugr pointings |

Each exposure covers 9 CCDs. The directories contain 90 science FITS files and 45 flat-field FITS files. The primary header/data unit (HDU) of each file holds an image array of shape `(9232, 9216)`. Read pixels as `image[y, x]`. The observing logs have `ugr` in their filenames and include other exposures from the same night. **Match the directory names to the ID column in the CSV files** to select just the g-band exposures supplied here. The five exposures taken after midnight belong to the same observing night as the evening exposures.

The images have already had their overscan and bias levels subtracted, and the readout channels of each CCD have been assembled into a single image. Start with these assembled CCDs and skip project steps `00a` and `00b`. Keep the original pixel units. In the pipeline, turn off bias subtraction, overscan correction, channel assembly, and gain multiplication to avoid repeating those steps. The science images still need flat-field correction. The `RA2000/DEC2000` header keywords give the initial pointing. You’ll use stars to calibrate the final sky coordinates.

> **Make a prediction**  The two MPS_S00402 exposures are 187 seconds apart. Coadding them improves the signal-to-noise ratio. For image differencing, keep them separate. Otherwise you could subtract away the very changes you want to find.

## 2 Set up your computing environment

### 2.1 Which paths do you need to change?

| Variable | Example value or meaning | What to do |
| --- | --- | --- |
| `WORK` | `$HOME/wfst_lesson_260810` | **Choose an empty directory on shared storage** with write access and enough space. Check that the compute nodes can access it. |
| `DATA` | `/path/to/WFST_quick_start` | Use the root directory of your exercise data. For other data, update the logs, subdirectories, and time conventions as well. |
| `MAIN` | `/path/to/WFST_main` | Use this directory for read-only access to the WFST scripts, YAML files, and configuration files. |
| `STACK`, `OBS` | `/path/to/lsstsw`, `/path/to/obs_wfst` | Use your LSST and instrument package directories. The example uses `lsst-scipipe-10.0.0` (Linux64). Check that Python can import `wfst`. |
| `REF` | `/path/to/ref_cats` | Check that you can read the index files and every FITS file they reference. |
| `REPO`, `TAG` | Personal repository and output collection prefix | These use `WORK`, your username, and the exercise version. Choose a new version number when you change the configuration. |
| `J` | Number of worker processes per `pipetask` invocation | Start with `J=1`. Use Section 15 to choose a higher value based on the node resources and the number of independent tasks. |

The UTC working copies of the 135 images took about 43 GiB. Building master flats used another 24 GiB, and processing the two science visits used about 22 GiB. Allow at least 130 GiB per student for the main exercise, including joint calibration, coaddition, template construction, and differencing. Reserve more space for the eight optional visits. Check capacity with `df -h`. The following Slurm command starts an interactive session. Replace `YOUR_PARTITION` with a partition available on your cluster. Adjust the time limit and memory as needed.

```bash
srun -p YOUR_PARTITION --nodes=1 --ntasks=1 --cpus-per-task=4 --mem=64G --time=08:00:00 --pty bash -l
```

### 2.2 Save the shared settings in your working directory

Replace the five `/path/to/…` placeholders with your own paths before running this block on a compute node. All subsequent examples use the same environment. Whenever you open a new terminal, change to your working directory and run `source ./env.sh`. You’ll also need to rerun the lines that define the Bash argument arrays for the section you’re working on.

```bash
export WORK="$HOME/wfst_lesson_260810"     # Choose your working directory using the table above.
mkdir -p "$WORK"/{config,logs,plots,graphs}
cd "$WORK"
df -h .

cat > "$WORK/env.sh" <<'ENV'
export WORK="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
export DATA=/path/to/WFST_quick_start
export MAIN=/path/to/WFST_main
export STACK=/path/to/lsstsw
export OBS="/path/to/obs_wfst"
export REF=/path/to/ref_cats
source "$STACK/bin/envconfig"
setup lsst_distrib
setup -j -r "$OBS"
export OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1
export MPLBACKEND=Agg
export J=1
export REPO="$WORK/repo_pg"
export DRP="$MAIN/pipelines/DRP_v29_refcat_ps1_griz.yaml"
export COADD="$MAIN/coadd_test2/DRP_v29_coadd.yaml"
export CP="$CP_PIPE_DIR/pipelines/_ingredients/cpFlat.yaml"
export SKY=wfst_rings_v1
export TAG="u/$USER/wfst_260810/v01"
export FLAT="$TAG/flat" SF="$TAG/single" JC="$TAG/joint"
export FINAL="$TAG/final" TAB="$TAG/tables"
export WARP="$TAG/warp" STACKED="$TAG/coadd" MB="$TAG/measure"
export ONLY="$TAG/input_364253" TMPL="$TAG/template" DIA="$TAG/diff"
export BASE="WFST/raw/all,WFST/calib,refcats,skymaps"
export PAIR="instrument='WFST' AND band='g' AND visit IN (364253,364257)"
export FSEL="instrument='WFST' AND band='g' AND exposure.observation_type='flat' AND exposure IN (364233,364234,364235,364236,364237)"
export SSEL="instrument='WFST' AND band='g' AND exposure.observation_type='science' AND exposure IN (364253,364257)"
export MBLABELS="detection,mergeDetections,deconvolve,deblend,measure,mergeMeasurements,forcedPhotCoadd"
ENV
source "$WORK/env.sh"
command -v butler pipetask python
eups list -s | grep -E 'lsst_distrib|obs_wfst|drp_pipe|cp_pipe'
eups list -s > "$WORK/logs/eups.txt"
python -c 'import wfst, lsst.daf.butler, lsst.ip.diffim; print(wfst.__file__)'
ls -l "$DRP" "$COADD" "$CP" "$MAIN/config/makeSkyMap.py"
```

**Check the paths inside the configuration files.** `DRP` contains absolute paths, and `config/calibrateImage_ps1_griz.py` uses an absolute path to load `wfst_ps1_colorterms.py`. List lines containing a slash and check for absolute paths with `grep -n '/' "$DRP" "$MAIN/config/calibrateImage_ps1_griz.py"`. Copy the files into your personal configuration directory, edit the paths in the copies, and point `DRP` to your copy. The `setup` command sets `CP_PIPE_DIR`, `DRP_PIPE_DIR`, and `PIPE_TASKS_DIR`.

## 3 Create a Butler repository and a sky map

[Butler](https://pipelines.lsst.io/getting-started/data-setup.html) turns a request for “CCD4 of exposure 364253” into a file you can read. Start with four concepts.

| Term | What it means in this exercise |
| --- | --- |
| Dataset type | `raw` is an ingested CCD image, `calexp` is a calibrated exposure, and `src` is a single-frame source catalog. |
| Data ID | Locate a single-frame image by `instrument=WFST, visit=364253, detector=4` and a coadd by `skymap, tract, patch, band`. |
| Collection | A `RUN` holds the outputs of one processing run. A `CHAINED` collection searches multiple collections in order. A `TAGGED` collection groups selected existing datasets. A `CALIBRATION` collection supplies calibrations by validity interval. |
| Registry and Datastore | The Registry tracks dataset types, IDs, collections, and their relationships. The Datastore manages the files. Query Butler for paths instead of guessing filenames. |

SQLite stalled while creating the Registry on the teaching cluster’s shared filesystem during the example run. Use PostgreSQL for the Butler Registry and keep images and catalogs in your own working directory. Replace `$HOME/config/my-butler-seed.yaml` after `--seed-config` with the file your instructor assigned to you. Check that it points to your own empty schema, a separate namespace in the database. The cluster environment handles authentication. Keep the configuration and credentials on the cluster.

Run these initialization commands once for a **new personal repository**. Registering the instrument tells the pipelines the positions and sizes of the 9 CCDs and which filters the camera uses. A SkyMap divides the sky into large regions called tracts, then subdivides each tract into patches. Exposures of the same region will be projected onto a common pixel grid.

```bash
(
set -e
butler create "$REPO" --seed-config "$HOME/config/my-butler-seed.yaml"
butler register-instrument "$REPO" wfst._instrument.WFSTCamera
if ! butler write-curated-calibrations "$REPO" WFST --collection WFST/calib \
     > "$WORK/logs/curated.log" 2>&1; then
  cat "$WORK/logs/curated.log"
  grep -Fxq 'LookupError: Package wfst_data not found' "$WORK/logs/curated.log" || exit 1
fi
python - <<'PY'
from lsst.daf.butler import Butler
import os
b = Butler.from_config(os.environ["REPO"], writeable=False)
cam = b.get("camera", instrument="WFST", collections=["WFST/calib"])
assert sorted(d.getId() for d in cam) == list(range(9))
print("Camera read back, detectors", len(cam))
PY
butler register-skymap "$REPO" -C "$MAIN/config/makeSkyMap.py" -c name="$SKY"

butler query-dimension-records "$REPO" detector --where "instrument='WFST'"
butler query-datasets "$REPO" camera --collections WFST/calib
butler query-datasets "$REPO" skyMap --collections skymaps
)
```

**If you see a message about `wfst_data`** — On this installation, `write-curated-calibrations` reports `LookupError: Package wfst_data not found` after writing the camera. The commands above log the output and allow the camera check to proceed for this specific error. You can ignore it if Butler reads the camera back from `WFST/calib` with detector IDs 0–8. For other errors or a failed readback, inspect `logs/curated.log`. Registering the sky map took about six minutes. Wait for the command to return after it prints the last tract.

**Check your results** — Look for detector IDs 0–8, the `camera` dataset, and `wfst_rings_v1`. This project uses a rings SkyMap with 120 rings, a TAN projection, a pixel scale of 0.33 arcseconds per pixel, and 1 arcminute of overlap between tracts. If you change the SkyMap, determine the tract and patch IDs again.

**Remember these two commands**  `butler query-datasets` lists products available in the repository. `butler query-dimension-records` shows information about exposures, detectors, and other dimensions. After each step, query the products and then read one of them.

<a id="inputs"></a>

## 4 Set up the reference catalog collection

### 4.1 Select catalog shards near your fields

Gaia DR3 provides stellar positions, and Pan-STARRS1 (PS1) provides the photometric reference. On the server, each catalog is split into files called shards using a level-7 Hierarchical Triangular Mesh (HTM) on the sky. In each ECSV index, `filename` gives the path to a catalog FITS file and `htm7` identifies its sky region.

Draw a circle of radius 3° around the pointing recorded in the log for each of the 10 science exposures. Collect the HTM cells that intersect any of the circles, counting each cell only once. This radius covers the field of view with room to spare at the edges. Registering only the nearby shards saves the time it would take to ingest the full catalogs into your repository.

```bash
python - <<'PY'
import csv, os
from pathlib import Path
from astropy.table import Table
from lsst.sphgeom import HtmPixelization, Circle, UnitVector3d, LonLat, Angle

data, work, ref = [Path(os.environ[k]) for k in ("DATA", "WORK", "REF")]
ids = {d.name for d in (data / "raw_img/preprocessed_img_260810").glob("SCI*") if d.is_dir()}
with (data / "list_img_260810ugr.csv").open(encoding="utf-8-sig") as f:
    rows = [r for r in csv.DictReader(f) if r["ID"] in ids]
assert len(rows) == len(ids) == 10 and {r["ID"] for r in rows} == ids
tiles = set()
for r in rows:
    center = UnitVector3d(LonLat.fromDegrees(float(r["ra_deg"]), float(r["dec_deg"])))
    region = Circle(center, Angle.fromDegrees(3.0))
    for lo, hi in HtmPixelization(7).envelope(region):
        tiles.update(range(lo, hi))
for name in ("gaia_dr3", "ps1_pv3_3pi_20170110"):
    table = Table.read(ref / f"{name}.ecsv")
    keep = table[[int(i) in tiles for i in table["htm7"]]]
    missing = tiles - set(keep["htm7"])
    print(name, "shards", len(keep), "missing", len(missing))
    assert not missing and len(keep) == len(tiles)
    assert all(os.access(str(p), os.R_OK) for p in keep["filename"])
    keep.write(work / "config" / f"{name}.ecsv", overwrite=True)
PY
```

**Check your results** — With this radius and these pointings, you should find 655 shards in each original index. Other pointings will give different counts. If the FITS files have moved, update `filename` in your ECSV copies so the compute nodes can read the files.

### 4.2 Register and ingest Gaia and PS1

```bash
for cat in gaia_dr3 ps1_pv3_3pi_20170110
do
  butler register-dataset-type "$REPO" "$cat" SimpleCatalog htm7
  butler ingest-files -t direct "$REPO" "$cat" refcats "$WORK/config/$cat.ecsv"
  butler query-datasets "$REPO" "$cat" --collections refcats --limit 3 --show-uri
done
```

With `-t direct`, Butler refers to the files at their original locations. Keep the shards readable there. The WFST physical filter `WFST-G` maps to the `g` band. Astrometric matching uses Gaia’s `phot_g_mean`. Photometric calibration uses PS1 g and r magnitudes to compute a color term that accounts for differences between the two telescopes’ filter responses. Later, you’ll also specify the full PS1 dataset type name when measuring sources on the coadd.

### 4.3 Optional — Build your own reference catalog from CSV files

If you’re using the two catalogs above, go straight to Section 5. To practice building a catalog from scratch, put CSV files in `$WORK/my_csv/` and give each file the header `id,ra,dec,g,r,g_err,r_err`. Use integer IDs that are unique across the entire catalog, ICRS coordinates in decimal degrees, AB magnitudes, and magnitude uncertainties. The following commands turn the CSV files into catalog shards and an index that Butler can read.

```bash
mkdir -p "$WORK/demo_ref"
cat > "$WORK/config/demo_ref.py" <<'PY'
config.dataset_config.ref_dataset_name = "demo_ref"
config.dataset_config.indexer["HTM"].depth = 7
config.id_name = "id"
config.ra_name = "ra"
config.dec_name = "dec"
config.mag_column_list = ["g", "r"]
config.mag_err_column_map = {"g": "g_err", "r": "r_err"}
PY
convertReferenceCatalog "$WORK/demo_ref" "$WORK/config/demo_ref.py" "$WORK/my_csv/*.csv"
butler register-dataset-type "$REPO" demo_ref SimpleCatalog htm7
butler ingest-files -t direct "$REPO" demo_ref "$TAG/my_ref" "$WORK/demo_ref/filename_to_htm.ecsv"
butler query-datasets "$REPO" demo_ref --collections "$TAG/my_ref" --limit 3
```

This exercise creates a photometric reference catalog. For a catalog with proper motions, such as Gaia, also configure the coordinate uncertainties, reference epoch, proper motions, parallaxes, and units. See the [LSST guide to creating a reference catalog](https://pipelines.lsst.io/modules/lsst.meas.algorithms/creating-a-reference-catalog.html). To use your new catalog for calibration, update the input collection, task connections, band mappings, and corresponding color terms together.

## 5 Ingest exposures into Butler

### 5.1 Correct the timestamps before ingest

**This step applies only to the teaching files that use Beijing time.** The current WFST reader combines `DATE-OBS` with `UT-STR/UT-END` and interprets the resulting timestamps as UTC. These files record Beijing time in those fields, even though some headers say `TIMESYS=UTC`. Ingesting them as they are would place the observations 8 hours too late, affecting predicted stellar positions and time series.

Create copies with corrected timestamps in your working directory. The code checks the original start time against the observing log ID, updates the time keywords in each copy, and records the original times and source. Use regular file copies so that edits cannot propagate through links to the originals. If your data already have correct UTC timestamps, skip this block and substitute your actual input directories for the two paths in the next subsection.

```bash
cat > "$WORK/config/prepare_utc.py" <<'PY'
from pathlib import Path
from datetime import datetime, timedelta
import csv, os, shutil
from astropy.io import fits

data = Path(os.environ["DATA"])
out = Path(os.environ["WORK"]) / "utc"
offset = timedelta(hours=8)
for tag, folder, total in [("flat", "raw_flat/flat_hdu_260810", 5),
                           ("img", "raw_img/preprocessed_img_260810", 10)]:
    with (data / f"list_{tag}_260810ugr.csv").open(encoding="utf-8-sig") as f:
        log = {r["ID"]: r for r in csv.DictReader(f)}
    dirs = sorted((data / folder).glob("SCI*"))
    assert len(dirs) == total
    for d in dirs:
        visit = int(log[d.name]["visit"])
        files = sorted(d.glob("*.fits"))
        assert len(files) == 9
        seen = set()
        for src in files:
            h = fits.getheader(src, 0)
            ccd = int(h["CCDNUM"])
            assert ccd not in seen and h["FILTER"] == "WFST-G"
            assert h["EXP-ID"].strip() == f"WFC{visit:07d}{ccd}"
            seen.add(ccd)
            start = datetime.fromisoformat(h["DATE-OBS"] + "T" + h["UT-STR"])
            stop = datetime.fromisoformat(h["DATE-OBS"] + "T" + h["UT-END"])
            assert start.strftime("SCI%y%m%d_%H_%M_%S") == d.name
            if stop < start:
                stop += timedelta(days=1)
            a, b = start - offset, stop - offset
            assert a.date() == b.date()  # The reader uses one date for both the start and end times.
            dest = out / tag / d.name / src.name
            dest.parent.mkdir(parents=True, exist_ok=True)
            if dest.exists():
                raise FileExistsError(dest)
            tmp = dest.with_suffix(".part")
            with src.open("rb") as fin, tmp.open("xb") as fout:
                shutil.copyfileobj(fin, fout, 8 * 1024**2)
            with fits.open(tmp, mode="update", memmap=True) as hdus:
                hdr = hdus[0].header
                hdr["BJSTART"] = start.isoformat()
                hdr["BJEND"] = stop.isoformat()
                hdr["DATE-OBS"] = a.date().isoformat()
                hdr["UT-STR"] = a.time().isoformat()
                hdr["UT-END"] = b.time().isoformat()
                hdr["TIMESYS"] = "UTC"
                hdr.add_history("WFST lesson: Beijing to UTC (-8h), from " + d.name)
                if "CHECKSUM" in hdr:
                    hdus[0].add_checksum()
            tmp.rename(dest)
        assert seen == set(range(9))
        print(tag, visit, d.name, a.isoformat(), "UTC", len(seen), "CCD")
PY
python "$WORK/config/prepare_utc.py"
```

**Check your results** — Exposure 364253 should start at `2026-08-10T13:57:40 UTC`. Exposure 364502 started at 01:41:58 on August 11 in Beijing time, which is **17:41:58 UTC on August 10**. Keep the original `EXPTIME` value for the exposure duration. Once the copies exist, start at Section 5.2 on your next run.

### 5.2 Ingest raw images and define visits

```bash
butler ingest-raws "$REPO" "$WORK/utc/flat" --transfer direct --fail-fast
butler ingest-raws "$REPO" "$WORK/utc/img"  --transfer direct --fail-fast
butler query-dimension-records "$REPO" exposure --where "instrument='WFST'"
butler define-visits "$REPO" WFST --collections WFST/raw/all --incremental
butler query-dimension-records "$REPO" visit --where "instrument='WFST'"
butler query-datasets "$REPO" raw --collections WFST/raw/all \
  --where "instrument='WFST' AND exposure=364253 AND detector=4" --show-uri
```

An `exposure` identifies a single camera exposure, including a twilight flat. In this exercise each science exposure corresponds to one `visit` with the same ID. When defining visits, the pipeline estimates the sky coverage from the camera model and pointing for later spatial matching. The flats are used only for calibration. Keep `$WORK/utc` in place after ingest because `direct` records those paths.

```bash
python - <<'PY'
from collections import Counter
import os
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=["WFST/raw/all"])
refs = b.query_datasets("raw", limit=None)
counts = Counter(r.dataId["exposure"] for r in refs)
print(sorted(counts.items()))
assert len(counts) == 15 and set(counts.values()) == {9}
PY
```

**Example result** — Each of the 15 exposures had nine `raw` datasets, for a total of 45 flat images and 90 science images. All warnings about missing pointing or rotation information in this run came from twilight flats. Check the observation type by exposure ID. Science exposures need a valid pointing and rotation angle.

<a id="single"></a>

## 6 Build master flats from five twilight exposures

### 6.1 Get to know pipetask

`pipetask` reads the task definitions from a YAML file and selects the inputs from the Butler repository. The **quantum graph** (`QuantumGraph`) lists the individual units of work, called quanta. For example, instrument signature removal (ISR) runs once per CCD per exposure. Five flats with nine CCDs each give you 45 ISR quanta.

| Option | What it does |
| --- | --- |
| `-b` | Specifies the Butler repository |
| `-i` | Lists input collections separated by commas. Butler searches them from left to right |
| `--output-run` | Names the output RUN collection. We use a separate name for each stage |
| `-p "file.yaml#name"` | Selects a task, a list of tasks, or a named subset. Separate task labels with commas |
| `-d` | Uses an SQL-like expression to select exposures, bands, or regions of sky |
| `-c task:field=value` | Overrides a configuration setting for this invocation |
| `--register-dataset-types` | Registers new output dataset types |
| `-j` | Sets the number of worker processes on the current node |

Use `pipetask build` to see how tasks connect, `pipetask qgraph` to see which quanta can run on the data in your repository, and `pipetask run` to process the data and write the results. We store long lists of arguments in Bash arrays. Double quotes around the array expansion preserve spaces in expressions such as the one passed to `-d`.

### 6.2 Combine the flat exposures

A flat field measures how each pixel responds to uniform illumination relative to the others. The observing log gives levels of 35,000–37,000 ADU for these twilight flats. Inspect a few images for cloud shadows, saturation, bright stars, and unusual readout channels. Following `03a_buildFlat.sh`, we use four tasks from the standard `cpFlat` pipeline.

| Step | Task | Purpose and output |
| --- | --- | --- |
| 1 | cpFlatIsr | Reads the assembled flat exposures and produces `cpFlatIsrExp` |
| 2 | cpFlatMeasure | Measures the signal in valid pixels in each image and writes `cpFlatStatistics` |
| 3 | cpFlatNormalize | Estimates relative illumination levels across exposures and writes `cpFlatNormalizeScales` |
| 4 | cpFlatCombine | Combines exposures taken through the same filter on the same CCD to produce a master `flat` |

```bash
flat_args=(
  -b "$REPO" -i WFST/raw/all,WFST/calib --output-run "$FLAT"
  -p "$CP#cpFlatIsr,cpFlatMeasure,cpFlatNormalize,cpFlatCombine" -d "$FSEL"
  -c cpFlatIsr:doOverscan=False -c cpFlatIsr:doBias=False
  -c cpFlatIsr:doAssembleCcd=False -c cpFlatIsr:doApplyGains=False
  -c cpFlatIsr:doDark=False -c cpFlatIsr:doDefect=False
  -c cpFlatIsr:doCrosstalk=False -c cpFlatIsr:doVignette=False
  -c cpFlatIsr:doLinearize=False
)
pipetask qgraph "${flat_args[@]}" --show graph
pipetask run "${flat_args[@]}" --register-dataset-types -j "$J"
butler query-datasets "$REPO" flat --collections "$FLAT"
```

**Check your results** — Look for nine `WFST-G` flats, one per detector. The loop opens one full-resolution flat at a time, finds nonfinite or nonpositive responses on each CCD, and samples the distribution on CCD4.

```bash
python - <<'PY'
import os, numpy as np
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["FLAT"]])
refs = b.query_datasets("flat")
assert {r.dataId["detector"] for r in refs} == set(range(9)) and len(refs) == 9
for ref in sorted(refs, key=lambda r: r.dataId["detector"]):
    f = b.get(ref)
    a = f.image.array
    invalid = ~np.isfinite(a) | (a <= 0)
    y, x = np.nonzero(invalid)
    print("CCD", ref.dataId["detector"], "invalid pixels", len(x),
          "with zero mask", (f.mask.array[invalid] == 0).sum())
    if len(x):
        print("Zero-based bounds (xmin, xmax, ymin, ymax)", x.min(), x.max(), y.min(), y.max())
    if ref.dataId["detector"] == 4:
        print("CCD4 response percentiles", np.nanpercentile(a[::16, ::16], [5, 50, 95]))
    del f, a, invalid
PY
```

This exercise uses the project’s standard `cpFlat` normalization and combination steps. A separate research workflow normalizes all nine CCDs in an exposure by a single value measured in the valid region of CCD4. Keep each workflow paired with its own preprocessing steps and calibration files.

**Example result** — The 5th, 50th, and 95th percentiles of the sampled response on CCD4 were about 1.015, 1.062, and 1.097. CCDs 0, 2, 3, 5, and 7 had a total of 21,705 nonfinite or nonpositive response pixels. All had a flat mask value of zero. On CCD2, 1,896 negative values fell within x = 1518–1520 and y = 3972–4615 (zero-based). Inspect `array[3972:4616, 1518:1521]` and use `invalid` to locate the affected pixels within this box. The same columns show defects in both science exposures. Use CCD4 for the comparison in this exercise. For a full-field analysis, flag sources whose apertures overlap those pixels and check their masks. To correct bad columns, test a defect mask in a separate practice repository before applying the flat again.

### 6.3 Set the validity interval for the flats

`certify-calibrations` associates the master flats with a calibration collection. ISR selects the appropriate flat by observation time, detector, and physical filter. The command expects both endpoints in **International Atomic Time (TAI)**. The interval includes its start and excludes its end. For this exercise, we choose a window covering our observations from 13:00 to 18:00 UTC on August 10 and use Astropy to convert the endpoints to TAI.

```bash
read -r BEGIN END < <(python - <<'PY'
from astropy.time import Time
print(*Time(["2026-08-10T13:00:00", "2026-08-10T18:00:00"], scale="utc").tai.isot)
PY
)
echo "$BEGIN $END"
butler certify-calibrations "$REPO" "$FLAT" WFST/calib \
  --begin-date "$BEGIN" --end-date "$END" flat
butler query-datasets "$REPO" flat --collections WFST/calib
```

**Check your results** — The endpoints should be `13:00:37` and `18:00:37` TAI. For a different night, choose the interval based on how long the flat field remained stable, the readout mode, the band, and the preprocessing version. Certify each set of flats once.

## 7 Single-frame processing

[Single-frame processing](https://pipelines.lsst.io/getting-started/singleframe.html) gives you a science image, mask, variance plane, astrometric solution, and photometric calibration for each CCD. Start with all nine CCDs from each of the two exposures of the same field. You can then use both visits for joint calibration in Section 9.

```bash
pipetask build -p "$DRP#single" --show pipeline-graph
single_args=(
  -b "$REPO" -i "$BASE" --output-run "$SF"
  -p "$DRP#single" -d "$SSEL"
  -c isr:doOverscan=False -c isr:doBias=False
  -c isr:doAssembleCcd=False -c isr:doApplyGains=False
  -c isr:doDark=False -c isr:doDefect=False
  -c isr:doLinearize=False -c isr:doFringe=False -c isr:doFlat=True
)
pipetask qgraph "${single_args[@]}" --show graph
pipetask run "${single_args[@]}" --register-dataset-types -j "$J"
butler query-datasets "$REPO" calexp src --collections "$SF" --where "$PAIR"
butler query-datasets "$REPO" visitSummary preSourceTable_visit --collections "$SF"
```

**How to read the task graph**

1. `isr` removes instrumental signatures, divides the image by the matching flat, and constructs the mask and variance planes. It writes `postISRCCD`. The mask flags problematic pixels, and the variance records the square of the estimated noise in each pixel.
2. `calibrateImage` estimates the sky background, selects stars, and fits a spatially varying point-spread function (PSF). It then detects, deblends, and measures sources. The current configuration uses a 128-pixel grid for the initial background estimate, a 10σ detection threshold for PSF candidates, and a 5σ threshold for stars. Deblending separates overlapping sources so that you can measure each one individually.
3. The same task uses Gaia DR3 to fit the World Coordinate System (WCS), which maps pixels to sky coordinates. It uses PS1 and the WFST color terms to derive a PhotoCalib, which converts instrumental fluxes to physical fluxes or magnitudes. The single-frame configuration selects PS1 reference stars with `g ≤ 21`.
4. `transformPreSourceTable` converts `preSource` to `preSourceTable`. Then `consolidatePreSourceTable` combines the CCD tables for each visit into `preSourceTable_visit`. Finally, `consolidateVisitSummary` gathers the calibration information from each `calexp` into `visitSummary`. The current `#single` subset includes all three tasks.

**Check your results** — For the two visits, expect 18 `calexp/src` pairs in total, plus one `preSourceTable_visit` and one `visitSummary` per visit. Check the detector IDs for missing CCDs, including the IDs listed in each summary table. The example graph contained 58 quanta. Across all nine CCDs, the standard `src` catalogs contained 276,432 rows for visit 364253 and 326,352 for visit 364257.

| Product | How to use it |
| --- | --- |
| `calexp` | The background-subtracted single-frame image with its mask, variance, WCS, PSF, and PhotoCalib. This configuration keeps the pixel values in instrumental units |
| `calexpBackground` | The background model estimated during single-frame processing |
| `src` | The standard single-frame measurement catalog, including source footprints. A footprint describes the pixels occupied by a source. The full list of detections before astrometric calibration is a separate intermediate product |
| `preSource`, `preSourceTable_visit` | Tables of stars from the calibration stage, used to associate sources across exposures and perform joint calibration |
| `initial_astrometry_match_detector`, `initial_photometry_match_detector` | Reference star matches used to investigate the astrometric and photometric solutions |

### Optional exercise — Process the remaining eight exposures

Run the following commands in the same terminal you used for Section 7. They copy the single-frame arguments and change only the exposure selection. The rest of the tutorial continues with visits 364253 and 364257.

```bash
REST="instrument='WFST' AND band='g' AND exposure.observation_type='science' AND exposure IN (364254,364255,364256,364502,364503,364504,364505,364506)"
rest_args=("${single_args[@]}")
for i in "${!rest_args[@]}"
do
  if [[ "${rest_args[i]}" == "$SSEL" ]]; then rest_args[i]="$REST"; fi
done
pipetask run "${rest_args[@]}" --extend-run --skip-existing --register-dataset-types -j "$J"
butler query-data-ids "$REPO" visit --datasets calexp --collections "$SF"
```

## 8 Open an image and measure a star

Read CCD4 from visit 364253. Estimate the signal-to-noise ratio (S/N) by dividing the PSF flux by its uncertainty. Then use the PhotoCalib at the source position to calculate the AB magnitude. The selection cuts here are for practicing how to read the catalog.

```bash
python - <<'PY'
import os, numpy as np
import matplotlib.pyplot as plt
from lsst.daf.butler import Butler
from lsst.geom import Point2D
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["SF"]])
did = dict(instrument="WFST", visit=364253, detector=4)
im, src = (b.get(name, **did) for name in ("calexp", "src"))
print(im.getBBox(), "Sources", len(src), "WCS", im.hasWcs(), "PSF", im.hasPsf())
assert im.hasWcs() and im.hasPsf() and im.getPhotoCalib() is not None
a = im.image.array[::8, ::8]
lo, hi = np.nanpercentile(a, [10, 99.5])
fig, ax = plt.subplots(figsize=(7, 7))
ax.imshow(a, origin="lower", cmap="gray", vmin=lo, vmax=hi)
ax.set_title("WFST g   364253   (8 px / display pixel)")
ax.set_xlabel("x / 8")
ax.set_ylabel("y / 8")
fig.savefig(os.path.join(os.environ["WORK"], "plots/single.png"), dpi=160)
for rec in src:
    f, e = rec.getPsfInstFlux(), rec.getPsfInstFluxErr()
    if rec.getPsfFluxFlag() or not (np.isfinite(f) and e > 0 and f/e > 50):
        continue
    p = Point2D(rec.getX(), rec.getY())
    if not np.isfinite([p.x, p.y]).all():
        continue
    sky = im.getWcs().pixelToSky(p)
    mag = im.getPhotoCalib().instFluxToMagnitude(f, p)
    print("ID", rec.getId(), "RA, Dec (deg)", sky.getRa().asDegrees(),
          sky.getDec().asDegrees(), "g (AB)", mag, "S/N", f/e)
    break
else:
    print("No sources passed the example cuts. Check the catalog flags and calibration logs.")
PY
```

Open `plots/single.png`. The grayscale limits affect only the display. To make a mosaic of all nine CCDs, arrange the rows from top to bottom as `6 7 8 / 3 4 5 / 0 1 2`. Use `np.rot90(a, 1)` to rotate the display copies of CCDs 1, 3, and 5 by 90° counterclockwise. Leave the native science pixels and WCS unchanged. Multiply the plotted coordinates by eight to recover the native pixel coordinates. On CCD4 of visit 364253, `src` contained 39,696 rows. The first star that passed these cuts in the example run was at (264.049257°, −5.903941°), with g = 18.67266 AB mag and S/N = 79.75.

**Think about it** — Read visit 364257 the same way. Can you use a source ID from 364253 to find the same star in 364257? Each ID identifies a detection in one exposure. Match the stars across visits by comparing their sky coordinates. See the [LSST tutorial on displaying exposures and source tables](https://pipelines.lsst.io/getting-started/display.html).

<a id="joint"></a>

## 9 Match stars across visits and run joint calibration

Single-frame processing estimates the WCS and photometric scale for each image independently. [Joint calibration](https://pipelines.lsst.io/getting-started/uber-cal.html) uses stars in common across visits, together with external reference catalogs, to constrain relative positions and brightnesses. Our two visits have the same pointing, which makes them useful for studying repeatability. To disentangle variations in response across the focal plane, you also need overlapping exposures with pointing offsets large enough to move the same stars to different detector positions.

### 9.1 Check the inputs for both visits

```bash
butler query-datasets "$REPO" preSourceTable_visit visitSummary \
  --collections "$SF" --where "$PAIR"
pipetask build -b "$REPO" -p "$DRP#jcal" --show task-graph
```

Both visits need both datasets listed above. When previewing `#jcal`, use `-b "$REPO"` to look up registered dataset types and `--show task-graph` to see the connections. On this installation, `--show tasks` fails to resolve the two storage class declarations for `preSourceTable_visit`, even with `-b`. Both tasks below read source tables from the preceding stage.

- `isolatedStarAssociation` matches isolated stars across exposures and produces `isolated_star_presources` and `isolated_star_presource_associations`. You will use these products in Section 10 to select a new sample of PSF stars.
- `jointcal` reads `preSourceTable_visit`, `visitSummary`, the camera model, Gaia, and PS1. It fits the astrometric and photometric solutions across visits. The WFST configuration enables both photometric fitting and color terms. The task saves the results by tract and visit, with each table covering multiple CCDs.

### 9.2 Run the tasks and check both solutions

```bash
joint_args=(
  -b "$REPO" -i "$SF,refcats,skymaps,WFST/calib" --output-run "$JC"
  -p "$DRP#jcal" -d "$PAIR AND skymap='$SKY'"
)
pipetask qgraph "${joint_args[@]}" --show graph
pipetask run "${joint_args[@]}" --register-dataset-types -j "$J"
butler query-datasets "$REPO" jointcalSkyWcsCatalog jointcalPhotoCalibCatalog \
  --collections "$JC" --where "$PAIR"
butler query-datasets "$REPO" isolated_star_presources isolated_star_presource_associations \
  --collections "$JC" --limit 6
```

**Check your results** — An exposure can overlap several tracts, so the query may return more than two rows. Compare the `tract, visit` pairs in the two output catalogs. Check that the CCD of interest has both a WCS and a PhotoCalib. If you find only single-frame solutions, start by checking the input star catalogs, the overlap between visits, and the reference catalog shards.

**Read the log** — The two visits spanned ten tracts and produced 20 WCS catalogs and 20 photometric calibration catalogs, each with nine rows. This version of `jointcal` reports `Potentially bad fit: High chi-squared/ndof` if χ² per degree of freedom reaches 4 or more after convergence. We measured about 5.19 for astrometry and 5.23 for photometry. Count each source once per visit when combining tracts. Read back the solutions that the pipeline used and examine the position and magnitude differences in Section 14. The `pm_ra` warning during photometric calibration concerns the PS1 proper-motion format. Check the catalog name immediately above the warning.

## 10 Use the joint solutions for coaddition and the final source tables

### 10.1 Finalize the PSF, update the visit summary, and recalibrate the sources

**This step determines which calibrations the coaddition tasks use.** In the project's griz YAML file, `updateVisitSummary` takes the single-frame WCS and PhotoCalib from `input_summary` by default. Set both providers to `tract` and both dataset name prefixes to `jointcal`. Keep the single-frame background model. The installed LSST configuration and the WFST configuration use different names for the recalibrated table. The overrides below tell both the writer and the reader to use `source`.

```bash
final_cfg=(
  -c updateVisitSummary:wcs_provider=tract
  -c updateVisitSummary:photo_calib_provider=tract
  -c updateVisitSummary:connections.skyWcsName=jointcal
  -c updateVisitSummary:connections.photoCalibName=jointcal
  -c updateVisitSummary:background_provider=input_summary
  -c writeRecalibratedSourceTable:connections.outputCatalog=source
  -c transformSourceTable:connections.inputCatalog=source
)
pipetask build -p "$DRP#sourceTable" "${final_cfg[@]}" --show pipeline-graph
pipetask run -b "$REPO" -i "$JC,$SF,skymaps,WFST/calib,refcats" \
  --output-run "$FINAL" -p "$DRP#sourceTable" "${final_cfg[@]}" \
  -d "$PAIR" --register-dataset-types -j "$J"
butler query-datasets "$REPO" finalVisitSummary sourceTable_visit --collections "$FINAL"
```

Follow the data through the task graph in this order.

| Task | Output and purpose |
| --- | --- |
| `finalizeCharacterizationDetector` | Uses the matched isolated stars and native pixels to refit the PSF and aperture corrections for each CCD. Aperture corrections put flux measurements from different methods on a common scale |
| `consolidateFinalizeCharacterization` | Combines the results for each visit into `finalized_psf_ap_corr_catalog` and `finalized_src_table` |
| `updateVisitSummary` | Collects the new PSF, aperture corrections, and both joint solutions in `finalVisitSummary` |
| `writeRecalibratedSourceTable` | Uses `src` and the final visit summary to produce `source` |
| `transformSourceTable`, `consolidateSourceTable` | Produce `sourceTable` for each CCD and `sourceTable_visit` for each visit |

Look for `Aperture correction for base_PsfFlux` in the log to confirm the PSF flux aperture correction. In the example run, `ext_gaap_GaapFlux_1_15x_0_5` had no suitable reference stars. Treat that column as uncorrected. The exercise uses PSF fluxes.

The original `calexp` retains its single-frame calibration. The direct warping task will read the WCS, PhotoCalib, PSF, and aperture corrections from `finalVisitSummary`. The following example checks CCD4 and compares the sky coordinates that the two WCS solutions assign to the same pixel.

```bash
python - <<'PY'
import os
from lsst.daf.butler import Butler
from lsst.geom import Point2D
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["FINAL"], os.environ["SF"]])
p = Point2D(4607.5, 4615.5)
for v in (364253, 364257):
    key = dict(instrument="WFST", visit=v)
    old = b.get("visitSummary", **key).find(4)
    tab = b.get("finalVisitSummary", **key)
    row = tab.find(4)
    assert row is not None and old is not None
    assert all(x is not None for x in (row.getWcs(), row.getPhotoCalib(),
                                       row.getPsf(), row.getApCorrMap()))
    a, z = old.getWcs().pixelToSky(p), row.getWcs().pixelToSky(p)
    print(v, "Position shift at the center of CCD4 (mas)", 1000*a.separation(z).asArcseconds())
    print("Magnitudes for the same instrumental flux", [r.getPhotoCalib().instFluxToMagnitude(1e4, p)
                                   for r in (old, row)])
    print("Tract provenance fields", {k: row.get(k) for k in tab.schema.getNames() if "tract" in k.lower()})
PY
```

Inspect the two `jointcal…Catalog` inputs in the task graph and the fields in the visit summary that identify which tract supplied each solution. If a tract ID is negative or a calibration object is missing, check the joint solution for that CCD and tract. The position shift above measures the difference between two solutions. Use independent reference stars to assess absolute accuracy.

### 10.2 Build the visit tables

```bash
pipetask run -b "$REPO" -i "$FINAL" --output-run "$TAB" \
  -p "$DRP#step2e" --register-dataset-types -j "$J"
butler query-datasets "$REPO" visitTable ccdVisitTable --collections "$TAB"
butler collection-chain "$REPO" "$TAG/ready" "$TAB" "$FINAL" "$JC" "$SF" skymaps WFST/calib refcats
```

Each row of `visitTable` summarizes one visit. Each row of `ccdVisitTable` describes one CCD in one visit. The `#step2e` subset summarizes the entire input collection, so run it separately and omit `-d`. To restrict the scope of the summary, select the input collection first. The last command creates a collection chain so you can query the products from all the stages together.

<a id="coadd"></a>

## 11 Coadd two exposures on a common sky grid

### 11.1 Find the tract and patch for a sky position

A single CCD can span several patches and even cross tract boundaries. Start with the nominal pointing in the observing log to see how the numbering works. In the `wfst_rings_v1` SkyMap on this server, the nominal pointing `(263.6541667°, −6.125°)` falls in **tract 8436, patch 24**. The nearby position `(263.62799677°, −6.11932897°)` falls in **tract 8435, patch 20**. The patch containing the center tells you only part of the story. Use the WCS of each image to find their common footprint.

The script below maps the footprint of CCD4 in the first exposure. For each candidate patch, it counts how many sample points fall on CCD4 in both images and selects the patch with the most overlap. It uses `Box2D` for pixel bounds, sky coordinates for matching, and Butler’s integer patch IDs for indexing. It also computes the template footprint separately, using the original `calexp` WCS of the science image and adding a margin around the CCD.

```bash
cat > "$WORK/config/fields.py" <<'PY'
import os, shlex
from pathlib import Path
import numpy as np
from lsst.daf.butler import Butler
from lsst.geom import Box2D, Point2D, SpherePoint, degrees
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["FINAL"], os.environ["SF"], "skymaps"])
sm = b.get("skyMap", skymap=os.environ["SKY"])
q = SpherePoint(263.6541666667, -6.125, degrees)
t = sm.findTract(q)
print("Nominal pointing (tract, patch)", t.getId(), t.findPatch(q).getSequentialIndex())
wcs, boxes = [], []
for visit in (364253, 364257):
    rec = b.get("finalVisitSummary", instrument="WFST", visit=visit).find(4)
    wcs.append(rec.getWcs())
    boxes.append(Box2D(rec.getBBox()))

def fields(w, box):
    # Sample the CCD interior and edges to include patches across tract boundaries.
    points = [w.pixelToSky(Point2D(float(x), float(y)))
              for x in np.linspace(box.getMinX(), box.getMaxX(), 9)
              for y in np.linspace(box.getMinY(), box.getMaxY(), 9)]
    return {(tract.getId(), patch.getSequentialIndex())
            for tract, patches in sm.findTractPatchList(points) for patch in patches}

hits = {}
for tr, pa in fields(wcs[0], boxes[0]):
    tract = sm[tr]
    box = Box2D(tract.getPatchInfo(pa).getInnerBBox())
    n = 0
    for x in np.linspace(box.getMinX()+1, box.getMaxX()-1, 7):
        for y in np.linspace(box.getMinY()+1, box.getMaxY()-1, 7):
            sky = tract.getWcs().pixelToSky(Point2D(float(x), float(y)))
            n += int(all(bx.contains(w.skyToPixel(sky)) for w, bx in zip(wcs, boxes)))
    if n:
        hits[tr, pa] = n
assert hits, "Check the WCS and sky coverage of both exposures"
tr, pa = max(sorted(hits), key=hits.get)
print("Selected tract and patch", tr, pa, "Sample points in both images", hits[tr, pa], "/ 49")
key = dict(instrument="WFST", visit=364257, detector=4)
bbox = Box2D(b.get("calexp.bbox", **key))
bbox.grow(40)
tiles = sorted(fields(b.get("calexp.wcs", **key), bbox))
assert tiles
print("Candidate patches for the difference imaging template", tiles)
from collections import defaultdict
by_tract = defaultdict(list)
for t, p in tiles:
    by_tract[t].append(p)
clause = " OR ".join(
    f"(tract={t} AND patch IN ({','.join(map(str, ps))}))"
    for t, ps in sorted(by_tract.items())
)
with (Path(os.environ["WORK"]) / "fields.sh").open("w") as f:
    print(f"export TRACT={tr} PATCH={pa}", file=f)
    print("export TEMPLATE_TILES=" + shlex.quote("(" + clause + ")"), file=f)
PY
python "$WORK/config/fields.py"
source "$WORK/fields.sh"
export CELL="skymap='$SKY' AND tract=$TRACT AND patch=$PATCH AND band='g'"
echo "$CELL"
```

The nominal pointing fell in tract 8436, patch 24. The script selected tract 8435, patch 15, where both exposures covered all 49 sample points. The difference template needed 20 candidate patches across four tracts. A separate `patch IN (...)` clause for each tract preserves the correct pairs and speeds up graph construction. If you created `fields.sh` with an earlier edition, rerun this section before Section 13.

Start with a patch where both images cover close to 49 sample points. Check the mask and the per-pixel exposure count map for the actual coverage. To try a different patch, change `TRACT` and `PATCH`, then redefine `CELL`. In a new terminal, source `env.sh` followed by `fields.sh`, then rerun the `CELL` definition above.

### 11.2 Make direct and PSF-matched warps

The same star can fall on different pixels in two exposures. The first step in [coaddition](https://pipelines.lsst.io/getting-started/coaddition.html) is to resample each image onto a common grid. Each resampled image is called a *warp*. Use `coadd_test2/DRP_v29_coadd.yaml`, the pipeline referenced by `09_coadd_demo.sh`. This installation has separate tasks for direct warping, PSF matching, and coadd assembly.

```bash
pipetask build -p "$COADD#coadd" --show pipeline-graph
pipetask run -b "$REPO" -i "$FINAL,$SF,skymaps,WFST/calib" \
  --output-run "$WARP" -p "$COADD#makeDirectWarp,makePsfMatchedWarp" \
  -d "$CELL AND $PAIR" --register-dataset-types -j "$J"
butler query-datasets "$REPO" deepCoadd_directWarp deepCoadd_psfMatchedWarp \
  --collections "$WARP" --where "$CELL"
```

- `makeDirectWarp` reads `calexp` and `finalVisitSummary`, applies the calibrations in memory, and resamples the pixels onto the common sky grid to produce `deepCoadd_directWarp`. This implementation calibrates pixel values in nJy.
- `makePsfMatchedWarp` brings the stellar profiles in each direct warp to a common PSF and writes `deepCoadd_psfMatchedWarp`. Matching the profiles makes it easier to spot artifacts that appear in only one exposure.

**Check your results** — Confirm that both visits have both types of warp for the same patch. Several CCDs from one visit can contribute to a single warp. If only one visit contributes usable data, try another patch in the overlap region or check for missing CCDs, PSF models, or calibrations.

### 11.3 Select visits and assemble the coadd

```bash
pipetask run -b "$REPO" -i "$WARP,$FINAL,skymaps" \
  --output-run "$STACKED" -p "$COADD#selectDeepCoaddVisits,assembleCoadd" \
  -c selectDeepCoaddVisits:connections.visitSummaries=finalVisitSummary \
  -c assembleCoadd:doSelectVisits=True -c assembleCoadd:doInputMap=True \
  -c assembleCoadd:doNImage=True \
  -d "$CELL AND instrument='WFST'" --register-dataset-types -j "$J"
butler query-datasets "$REPO" deepCoaddVisits deepCoadd deepCoadd_nImage deepCoadd_inputMap \
  --collections "$STACKED" --where "$CELL" --show-uri
```

`selectDeepCoaddVisits` uses the final visit summaries to select exposures that cover the patch. The example YAML sets an upper limit of 2 arcseconds on the mean PSF full width at half maximum (FWHM). With `nVisitsMax=-1`, the task keeps all visits that pass the selection. The example also relaxes several PSF shape cuts applied before warping. Review `makeDirectWarp.select` before using this configuration on survey data.

`assembleCoadd` uses the CompareWarp algorithm. It builds a model of the static sky from the PSF-matched warps, flags anomalous regions, and uses those flags when combining the direct warps. With only two visits, it can be hard to tell which exposure contains an artifact. Keep the input images open while inspecting bright stars, bad columns, and seams between CCDs. The following commands show which visits contributed to the coadd and how many exposures contributed to each pixel.

```bash
python - <<'PY'
import os, numpy as np
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["STACKED"]])
key = dict(skymap=os.environ["SKY"], tract=int(os.environ["TRACT"]),
           patch=int(os.environ["PATCH"]), band="g")
co = b.get("deepCoadd", **key)
n = b.get("deepCoadd_nImage", **key).array
print("Visits in the coadd", [r.getId() for r in co.getInfo().getCoaddInputs().visits])
print("Pixel counts by number of contributing visits", dict(zip(*np.unique(n, return_counts=True))))
print("Fraction of pixels covered by both visits", np.mean(n == 2))
PY
```

**Check your results** — A pixel with `nImage=0` has no valid input. A count of 1 means that only one exposure contributed, and a count of 2 means that both did. `deepCoadd_inputMap` also shows the sky coverage of the inputs. Estimate depth separately for regions with one and two visits. In the 4150 × 4150 count map for tract 8435, patch 15, 17,219,889 pixels had two inputs and 111 had one. Every pixel had coverage.

## 12 Detect, deblend, and measure sources on the coadd

Now follow the [LSST coadd measurement workflow](https://pipelines.lsst.io/getting-started/photometry.html). With the g-band data alone, you can practice every step from detection to forced photometry. When you add other bands, they will share a common list of objects.

```bash
mb_cfg=(
  -c measure:doMatchSources=True
  -c measure:connections.refCat=ps1_pv3_3pi_20170110
)
pipetask build -p "$DRP#$MBLABELS" "${mb_cfg[@]}" --show pipeline-graph
pipetask run -b "$REPO" -i "$STACKED,$FINAL,$SF,refcats,skymaps,WFST/calib" \
  --output-run "$MB" -p "$DRP#$MBLABELS" "${mb_cfg[@]}" \
  -d "$CELL" --register-dataset-types -j "$J"
butler query-datasets "$REPO" deepCoadd_calexp deepCoadd_meas deepCoadd_forced_src \
  --collections "$MB" --where "$CELL"
butler query-datasets "$REPO" deepCoadd_ref --collections "$MB" \
  --where "skymap='$SKY' AND tract=$TRACT AND patch=$PATCH"
```

| Task | What it does | Main outputs |
| --- | --- | --- |
| detection | Estimates the background and detects significant peaks on the coadd | `deepCoadd_det`, `deepCoadd_calexp`, `deepCoadd_calexp_background` |
| mergeDetections | Merges detection footprints and peaks across bands in the same patch | `deepCoadd_mergeDet` |
| deconvolve | Estimates the image structure before PSF blurring to help separate neighboring sources | `deconvolved_deep_coadd` |
| deblend | Uses Scarlet to separate overlapping objects and model each one | `deepCoadd_deblendedCatalog`, `deepCoadd_scarletModelData` |
| measure | Measures positions, shapes, and brightnesses in each band and matches sources to PS1 | `deepCoadd_meas` |
| mergeMeasurements | Chooses a reference position and shape for each object | `deepCoadd_ref`, stored by tract and patch |
| forcedPhotCoadd | Measures flux in each band while holding reference parameters such as position fixed | `deepCoadd_forced_src` |

The seven tasks took about 31 minutes in the example run, including about 16 minutes for `measure`. A single patch in one band gives `measure` just one quantum. Progress messages can be about ten minutes apart. Check `squeue` and look for `Measurement complete for` in the log before querying the finished catalogs.

**Why list all seven tasks?** The `#multiband` subset in the local griz YAML omits `deconvolve`, which the installed deblender requires. The instrument configuration also requests the full match table, so enable `doMatchSources`. Using the full PS1 dataset type name that you registered earlier saves you from having to register a separate `ps1` alias. For color measurements, first make coadds in several bands for the same patch. Then remove the g-only restriction and run these seven tasks together.

### Mark the detected sources on the coadd

Overlay the centroids from `deepCoadd_meas` on the image used for measurement. The left panel shows how well the centroids line up with the stars. The right panel shows how many visits contributed to each pixel. Array indices start at zero within a patch, while the catalog reports pixel coordinates in the full tract. Subtract the image origin before plotting.

```bash
python - <<'PY'
import os, numpy as np
import matplotlib.pyplot as plt
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["MB"], os.environ["STACKED"]])
key = dict(skymap=os.environ["SKY"], tract=int(os.environ["TRACT"]),
           patch=int(os.environ["PATCH"]), band="g")
im = b.get("deepCoadd_calexp", **key)
cat = b.get("deepCoadd_meas", **key)
n = b.get("deepCoadd_nImage", **key).array
a = im.image.array
x = np.asarray(cat.getX()) - im.getX0()
y = np.asarray(cat.getY()) - im.getY0()
ok = np.isfinite(x) & np.isfinite(y)
primary = ok & cat["detect_isPrimary"]
other = ok & ~primary & (cat["deblend_nChild"] == 0)
print("All measurements, primary rows", len(cat), primary.sum())
print("Left side with coordinates, inside the tract inner region", (ok & (x < 1800)).sum(),
      (ok & (x < 1800) & cat["detect_isTractInner"]).sum())
lo, hi = np.nanpercentile(a[n > 0], [10, 99.5])
fig, ax = plt.subplots(1, 2, figsize=(12, 6), layout="constrained")
ax[0].imshow(a, origin="lower", cmap="gray", vmin=lo, vmax=hi)
for label, mask, color in [("Other leaves", other, "#52dcf7"), ("Primary", primary, "orange")]:
    ax[0].scatter(x[mask], y[mask], s=4, facecolors="none", edgecolors=color,
                  linewidths=0.4, label=label)
ax[0].legend(loc="lower center", ncol=2, markerscale=3)
ax[0].set_title("Coadd and source positions")
m = ax[1].imshow(n, origin="lower", cmap="viridis", vmin=0, vmax=2, interpolation="nearest")
ax[1].set_title("Contributing visits")
fig.colorbar(m, ax=ax[1], ticks=[0, 1, 2], shrink=0.7)
fig.savefig(os.path.join(os.environ["WORK"], "plots/coadd.png"), dpi=180)
PY
```

`detect_isPrimary` selects primary measurements to reduce double counting from patch overlaps and deblended parents. Open `plots/coadd.png`. Orange circles show primary measurements, and blue circles show other sources without children. In tract 8435, patch 15, there were 6,047 primary measurements among 22,444 rows. `deepCoadd_ref` and `deepCoadd_forced_src` also had 22,444 rows each. All 10,215 measurements at local x < 1800 lay outside the tract’s inner region. Plotting only primary sources leaves an apparent gap there. Check the coverage map, then zoom in to see how well the circles line up with isolated stars.

<a id="difference"></a>

## 13 Image differencing

Image differencing removes stars of constant brightness and reveals changes in flux. Use the earlier exposure, 364253, as the template and 364257 as the science exposure. Compute the difference on **the pixel grid of CCD4 in visit 364257**. This exercise uses a single exposure for the template. For research, a deep template usually combines several high-quality exposures taken at epochs separate from the science observation.

```text
364253 + 364257 → joint calibration → two-visit deepCoadd → coadd catalog (Sections 11–12)

364253 calexp + visitSummary → independent deepCoadd template ┐
                                                             ├→ align → match PSFs → subtract → find candidates
364257 calexp + src ─────────────────────────────────────────┘
```

### 13.1 Isolate the template inputs

The two-visit coadd from Section 11 includes the science exposure. If a star brightens only in the second exposure, an equally weighted average puts half of that increase into the coadd. Subtracting this coadd would leave only half the signal. Use `butler associate` to create a tagged collection containing only visit 364253. This lets you reuse its single-frame products without reprocessing the exposure. Use the individual single-frame calibration solutions for the template and science image so that the science epoch cannot influence the template through a joint fit.

```bash
butler associate "$REPO" "$ONLY" --collections "$SF" \
  -d calexp -d visitSummary --where "instrument='WFST' AND visit=364253"
butler query-datasets "$REPO" calexp visitSummary --collections "$ONLY"
```

**Check your results** — Every row should have visit 364253. Look for `visitSummary` and the `calexp` datasets covering the target region. The template input collections below include only this tagged collection, the sky map, and the camera calibrations. Use the candidate patches from Section 11.1 to cover the entire science CCD, including its edges.

**Where does the PSF come from?** In this run, `visitSummary` supplied the WCS and PhotoCalib. The PSF and aperture corrections were in `calexp`. Set `makeDirectWarp:useVisitSummaryPsf=False` **only for this template** to read those two quantities from the same visit and detector. Section 11 uses `finalVisitSummary`, which contains all four components. Keep its settings unchanged.

**Resuming an earlier edition only.** If you already built `$ONLY` and got `No PSF found in visit summary` with no templates, keep `$ONLY`. Regenerate the sky selection in Section 11.1, run `export TMPL="$TAG/template_psf_v02" DIA="$TAG/diff_psf_v02"` to select two empty RUNs, and resume with the next code block. In a new shell, restore both variables after loading `env.sh`.

```bash
source "$WORK/fields.sh"
template_args=(
  -b "$REPO" -i "$ONLY,skymaps,WFST/calib" --output-run "$TMPL"
  -p "$COADD#coadd"
  -c makeDirectWarp:connections.visit_summary=visitSummary
  -c makeDirectWarp:useVisitSummaryPsf=False
  -c selectDeepCoaddVisits:connections.visitSummaries=visitSummary
  -c assembleCoadd:doNImage=True
  -c assembleCoadd:assembleStaticSkyModel.calcErrorFromInputVariance=True
  -d "instrument='WFST' AND skymap='$SKY' AND band='g' AND $TEMPLATE_TILES"
)
pipetask qgraph "${template_args[@]}" --show graph
pipetask run "${template_args[@]}" --register-dataset-types -j "$J"
butler query-datasets "$REPO" deepCoadd --collections "$TMPL"
```

**Read back the actual templates.** With the old settings, all 80 quanta finished but produced no templates. Reading the PSF from `calexp` produced 20 `deepCoadd` images with 76.6%–100% valid coverage. Each had only visit 364253 as input, with a maximum count of one. Check each patch with the code below.

For a single-exposure template, the static sky model uses the input variance to estimate the uncertainty. With only one observation, you cannot compare exposures to identify artifacts reliably. Some candidate patches near the edges may have no valid coverage. Check which visits actually contributed to each template patch. In Section 14, you will also check for valid pixels near the center of CCD4.

```bash
python - <<'PY'
import os, numpy as np
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["TMPL"]])
refs = b.query_datasets("deepCoadd", where="band='g'")
assert refs, "No template images found. Check the warping and coaddition logs."
print("Template patches written", len(refs))
for ref in refs:
    im = b.get(ref)
    visits = {int(r.getId()) for r in im.getInfo().getCoaddInputs().visits}
    n = b.get("deepCoadd_nImage", dataId=ref.dataId).array
    print(ref.dataId["tract"], ref.dataId["patch"], visits, "fraction with valid coverage", np.mean(n > 0))
    assert visits == {364253} and n.max() == 1 and (n > 0).any()
PY
```

### 13.2 Write a minimal image differencing pipeline

See the image differencing tasks in `$DRP_PIPE_DIR/pipelines/_ingredients/DRP-minimal-calibration.yaml` on the server and the [LSST ip_diffim documentation](https://pipelines.lsst.io/modules/lsst.ip.diffim/index.html). The shared configuration uses `pvi` and `goodSeeingCoadd`. In this exercise, the single-frame image is called `calexp` and the dedicated template collection stores `deepCoadd` images. Create a pipeline file in your own directory that explicitly connects the three tasks below and uses the `deep` prefix throughout.

```bash
cat > "$WORK/config/difference.yaml" <<'YAML'
description: WFST g single-visit difference using a disjoint deep template
instrument: wfst._instrument.WFSTCamera
tasks:
  getTemplate:
    class: lsst.ip.diffim.getTemplate.GetTemplateTask
    config:
      connections.coaddName: deep
      connections.bbox: calexp.bbox
      connections.wcs: calexp.wcs
      connections.coaddExposures: deepCoadd
  subtractImages:
    class: lsst.ip.diffim.subtractImages.AlardLuptonSubtractTask
    config:
      connections.coaddName: deep
      connections.science: calexp
      connections.sources: src
      mode: auto
      doSubtractBackground: true
      allowKernelSourceDetection: true
  detectAndMeasureDiaSource:
    class: lsst.ip.diffim.detectAndMeasure.DetectAndMeasureTask
    config:
      connections.coaddName: deep
      connections.science: calexp
      doSkySources: true
YAML
pipetask build -p "$WORK/config/difference.yaml" --show pipeline-graph
```

1. `getTemplate` selects the coadd patches that overlap CCD4, reprojects them to the WCS of the science image, and stitches them together into `deepDiff_templateExp`.
2. `subtractImages` fits an Alard–Lupton convolution kernel to stars to match the PSFs and flux scales of the two images. It also fits the background difference. With `mode: auto`, the task uses the measured PSFs to decide which image to convolve. Keep the matched image `deepDiff_matchedExp`, the kernel `deepDiff_psfMatchKernel`, the stars used to fit the kernel `deepDiff_psfMatchSources`, and the difference image before detection `deepDiff_differenceTempExp`.
3. `detectAndMeasureDiaSource` detects positive and negative residuals in the difference image, measures their positions and fluxes, and writes `deepDiff_differenceExp` and `deepDiff_diaSrc`. DIA stands for difference image analysis. This exercise ends with a single-epoch catalog of difference-image sources. Associating detections across nights and issuing alerts are separate steps.

**Identify the convolution direction in the log.** The PSF full width at half maximum (FWHM) was 2.91 pixels in the science image and 3.22 pixels in the template. The log reported `Template PSF size is greater: convolving science image`. The pipeline convolved the sharper science image to match the broader template PSF before subtraction. Here `deepDiff_matchedExp` contains the template cropped to the science footprint and scaled to the science flux units. Check the `subtractImages` log for the direction. Of 990 stars entering the kernel fit, 702 contributed to the spatial model and 288 were rejected.

**Why set `doSkySources: true`?** Noise from both exposures remains in the difference image. For each kernel star, the pipeline takes the mean absolute difference-image pixel value within its footprint and subtracts the corresponding average for blank sky. It divides the absolute value of this result by the mean absolute science-image pixel value in that footprint. The limits on the mean and standard deviation of the ratios are 0.2 and 0.4. Sampling blank sky changes this quality statistic and adds rows to the catalog. The subtraction and both thresholds stay the same.

With blank-sky sampling disabled, the mean ratio was 0.498 and triggered `BadSubtractionError`. With the same difference image and kernel stars plus 100 blank positions, the mean was 0.0555 and the standard deviation was 0.1270. This ratio measures subtraction residuals. Section 14.2 tests stellar photometry separately. Count `sky_source=True` rows separately from astronomical detections.

### 13.3 Run image differencing on CCD4 of visit 364257

**On a first run**, use the commands below. If you already have the intermediate products and only `detectAndMeasureDiaSource` failed with `BadSubtractionError`, go straight to “Rerun just the difference-source measurement” below.

```bash
source "$WORK/fields.sh"
export TARGET="instrument='WFST' AND visit=364257 AND detector=4 AND band='g'"
diff_args=(
  -b "$REPO" -i "$TMPL,$SF,skymaps,WFST/calib" --output-run "$DIA"
  -p "$WORK/config/difference.yaml" -d "$TARGET AND skymap='$SKY' AND $TEMPLATE_TILES"
)
pipetask qgraph "${diff_args[@]}" --show graph
pipetask run "${diff_args[@]}" --register-dataset-types -j "$J"
butler query-datasets "$REPO" deepDiff_templateExp deepDiff_matchedExp \
  deepDiff_differenceTempExp deepDiff_differenceExp deepDiff_diaSrc \
  --collections "$DIA" --where "$TARGET" --show-uri
```

**Check your results** — The input collections should include `$TMPL`. Exclude `$STACKED` and any chain containing the two-visit coadd. Each of the three tasks should process CCD4 once. `$TARGET` selects the science visit and detector. Keep all tracts in `$TEMPLATE_TILES` from Section 11.1 to select the overlapping template patches. For queries on difference products, use `$TARGET` alone. Adding the sky selection reduced graph construction from almost three minutes to about nine seconds in this run. The same 20 template dataset IDs appeared in both graphs.

#### Rerun just the difference-source measurement (earlier editions)

If all three tasks succeeded, go to Section 14. Use this recovery procedure only if `deepDiff_templateExp`, `deepDiff_matchedExp`, `deepDiff_differenceTempExp`, and `deepDiff_psfMatchSources` are present and the residual ratio caused `detectAndMeasureDiaSource` to fail.

1. Record the original difference RUN and point `$DIA` to it. Save a copy of the old YAML. Follow Section 13.2 to write the new `$WORK/config/difference.yaml` with `doSkySources: true`.
2. Run only the measurement task in a new RUN. Choose unused names for the RUN and the chained collection. The chain will search the new results first. If you switch shells, load the environment and restore the collection variables you used.

```bash
(
set -e
IN="$DIA"
OUT="$TAG/diff_sky_v03"
READY="$TAG/diff_ready_v03"
TARGET="instrument='WFST' AND visit=364257 AND detector=4 AND band='g'"
retry=(
  -b "$REPO" -i "$IN,$SF,skymaps,WFST/calib" --output-run "$OUT"
  -p "$WORK/config/difference.yaml#detectAndMeasureDiaSource" -d "$TARGET"
)
pipetask qgraph "${retry[@]}" --show graph
pipetask run "${retry[@]}" --register-dataset-types -j 1
butler query-datasets "$REPO" deepDiff_differenceExp deepDiff_diaSrc \
  --collections "$OUT" --where "$TARGET" --show-uri
butler collection-chain "$REPO" "$READY" "$OUT" "$IN"
)
if [[ $? -eq 0 ]]; then
    export DIA="$TAG/diff_ready_v03"
else
    echo "Check the recovery log. DIA retains its original value."
fi
```

Check that both `deepDiff_differenceExp` and `deepDiff_diaSrc` come from the new RUN. Keep the earlier difference image for troubleshooting. In a new shell, run `export DIA="$TAG/diff_ready_v03"` after `source ./env.sh` to read the products through the chain in Section 14. Substitute your own chain name if you changed it.

## 14 Inspect the results

### 14.1 Compare three views of the same sky position

Extract the central 800 × 800 pixels of CCD4. Scale the science image and template by their respective background noise levels. Center the difference image on zero, with blue for negative residuals and red for positive residuals. The template and science image may have different photometric scales. These display settings affect only the plots. Use the difference image that the pipeline produced after matching the two exposures.

```bash
python - <<'PY'
import os, numpy as np
import matplotlib.pyplot as plt
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["DIA"], os.environ["SF"]])
key = dict(instrument="WFST", visit=364257, detector=4)
sci = b.get("calexp", **key)
tpl = b.get("deepDiff_templateExp", **key)
dif = b.get("deepDiff_differenceExp", **key)
cat = b.get("deepDiff_diaSrc", **key)
sky = np.asarray(cat["sky_source"], dtype=bool)
print("Total rows, blank positions, detected candidates", len(cat), sky.sum(), (~sky).sum())
cat = cat[~sky].copy(deep=True)
for field in ("ip_diffim_DipoleFit_flag", "base_PsfFlux_flag"):
    if field in cat.schema.getNames():
        print(field, "flagged rows", int(cat[field].sum()))
x, y = sci.getBBox().getCenterX(), sci.getBBox().getCenterY()
fig, axes = plt.subplots(1, 3, figsize=(13, 4.5), layout="constrained")
for ax, exp, title in zip(axes, (sci, tpl, dif), ("Science", "Template", "Difference")):
    x0, y0 = exp.getXY0()
    i, j = int(x)-x0, int(y)-y0
    sl = np.s_[j-400:j+400, i-400:i+400]
    a = exp.image.array[sl].astype(float)
    bits = exp.mask.getPlaneBitMask(["NO_DATA", "BAD", "SAT"])
    a[(exp.mask.array[sl] & bits) != 0] = np.nan
    m = np.nanmedian(a)
    sigma = 1.4826 * np.nanmedian(np.abs(a-m))
    assert np.isfinite(sigma) and sigma > 0, "Choose a region with valid coverage"
    if title == "Difference":
        ax.imshow(a/sigma, cmap="RdBu_r", origin="lower", vmin=-5, vmax=5)
    else:
        ax.imshow((a-m)/sigma, cmap="gray", origin="lower", vmin=-2, vmax=12)
    ax.set_title(title)
    print(title, "median", m, "robust scatter", sigma, "valid fraction", np.isfinite(a).mean())
fig.savefig(os.path.join(os.environ["WORK"], "plots/difference.png"), dpi=170)
PY
```

**Check the counts and flags first.** Positive and negative peak counts from the two detection passes overlap. After merging, 4,804 detections entered measurement along with 100 blank positions. Pixel-quality cuts removed 472 objects. The final `deepDiff_diaSrc` had 4,432 rows, comprising 4,332 candidates and 100 blank positions. Of those candidates, 98 had both `ip_diffim_DipoleFit_flag` and `base_PsfFlux_flag` set.

`DipoleFitPlugin` fits adjacent positive and negative lobes. `InvalidPsfError` means that the fit could not obtain a PSF supported by the inputs at a trial position. Trial positions can differ from the final centroid. Look up each logged ID in the final catalog and check its flags, mask, and template coverage. Keep failed records for diagnosis and skip the affected fit parameters.

Open `plots/difference.png`. To inspect a particular candidate, set `x, y` to the values returned by `getX(), getY()` for its record in the difference source catalog. Near an edge, reduce the cutout radius until all three images cover the same area.

**Try two examples.** Set `x, y = 6141, 2171` for the first plot and `x, y = 7684, 2933` for the second. Set `sl = np.s_[j-40:j+41, i-40:i+41]` and save the 81 × 81 pixel cutouts under different filenames. The first star is clear in both inputs. No difference candidate lies within 15 pixels. In the second example a diagonal streak appears only in the science exposure, and positive and negative lobes remain near a bright star in the difference image. The streak and failed-fit flags point to an artifact.

| What you see | What to check first |
| --- | --- |
| Most stars disappear, leaving an isolated positive or negative point source | The object may have brightened or faded since the template exposure. Inspect the original images, masks, neighboring stars, and other epochs. |
| Pairs of positive and negative lobes next to many bright stars | Compare the positions of the same stars in both images. Check the local WCS and image registration. |
| Bright cores with dark rings, or dark cores with bright rings, around many stars | Check the PSF models, the stars used to fit the matching kernel, and which image the pipeline convolved. |
| Broad gradients or stripes | Compare the flat, the sky models, and the differential background. Look for patterns along amplifier or CCD boundaries. |
| Many residuals near the edges | Check template coverage, `NO_DATA`, saturated stars, and bad-pixel masks. |

### 14.2 Measure repeatability across the two exposures

Start with the single-visit `src` catalogs from Section 8. Select relatively isolated, unsaturated stars with high signal-to-noise ratios. Match stars that are each other's nearest neighbors so that each star appears in at most one pair. Use the WCS and PhotoCalib from the final visit summaries to derive positions and magnitudes for the same stars in both visits. Keeping the original PSF flux measurements lets you examine the effect of the updated calibration.

```bash
python - <<'PY'
import os, numpy as np
from astropy.coordinates import SkyCoord
from lsst.daf.butler import Butler
from lsst.geom import Point2D
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["FINAL"], os.environ["SF"]])
def sample(v):
    key = dict(instrument="WFST", visit=v)
    r = b.get("finalVisitSummary", **key).find(4)
    cat = b.get("src", detector=4, **key)
    names = cat.schema.getNames()
    data = []
    for s in cat:
        if s.getPsfFluxFlag() or s.getParent() != 0:
            continue
        if any(s[k] for k in ("base_PixelFlags_flag_saturatedCenter", "base_PixelFlags_flag_edge",
                              "base_PixelFlags_flag_bad", "sky_source", "deblend_nChild") if k in names):
            continue
        f, e = s.getPsfInstFlux(), s.getPsfInstFluxErr()
        if not (e > 0 and f/e >= 50 and np.isfinite([f, e, s.getX(), s.getY()]).all()):
            continue
        p = Point2D(s.getX(), s.getY())
        q = r.getWcs().pixelToSky(p)
        mag = r.getPhotoCalib().instFluxToMagnitude(f, p)
        data.append((q.getRa().asDegrees(), q.getDec().asDegrees(), mag))
    assert len(data) >= 2, (v, "Too few usable sources")
    ra, dec, mag = np.array(data).T
    pos = SkyCoord(ra, dec, unit="deg")
    isolated = pos.match_to_catalog_sky(pos, nthneighbor=2)[1].arcsec > 3
    return pos[isolated], mag[isolated]
a, ma = sample(364253)
z, mz = sample(364257)
j, sep, _ = a.match_to_catalog_sky(z)
i = z.match_to_catalog_sky(a)[0]
ok = (sep.arcsec < 0.5) & (i[j] == np.arange(len(a))) & np.isfinite(mz[j] - ma)
dm = (mz[j] - ma)[ok]
assert dm.size, "No mutual matches. Check sky coverage, units, and WCS."
med = np.median(dm)
print("Sample sizes in both catalogs and number of matches", len(a), len(z), len(dm))
print("Median Δg and σMAD (mag)", med, 1.4826*np.median(abs(dm-med)))
print("P68 of angular separation (mas)", np.percentile(sep.mas[ok], 68))
PY
```

- Define `Δg = g(364257) − g(364253)`. A positive value means the star appeared fainter in the second exposure. The median measures the overall offset. The robust scatter is `σMAD = 1.4826 × median(|Δg − median(Δg)|)`. P68 is the 68th percentile of the angular separations between matched stars.
- We matched 3,087 pairs on CCD4. For these same stars, the single-frame calibration gave a median Δg of −0.00519 mag, a σMAD of 0.02454 mag, and a position P68 of 66.36 mas. With joint calibration the values were −0.00106 mag, 0.02457 mag, and 48.99 mas. The magnitude offset and position differences decreased while the photometric scatter changed little. To reproduce the comparison, run the measurement again using `visitSummary` and retain the source ID pairs common to both runs.
- Both exposures contributed to the joint solution, so this comparison measures internal consistency. To assess absolute accuracy, select independent reference stars that were excluded from the fit. Propagate Gaia positions to the observing epoch and apply the same color terms to PS1 magnitudes. Record the sample size before and after each cut. Examine trends with magnitude, position, and crowding.
- To estimate the coadd depth, group regions by the number of contributing visits in `deepCoadd_nImage`. Place equal-radius apertures on blank sky away from sources and bad pixels. Estimate the noise from the robust scatter of the summed aperture fluxes. For fluxes in nJy, the 5σ aperture depth in AB magnitudes is `31.4 − 2.5 log10(5 × σ_ap / nJy)`, where `σ_ap` is the aperture noise. Report the aperture radius, the correction for the fraction of light enclosed, and the number of visits. Resampling correlates the noise in neighboring pixels.

In the region of `deepCoadd_calexp` with two contributing visits, we placed 5,000 nonoverlapping blank apertures of radius four pixels (1.32″). We excluded pixels within 12 pixels of source centers and pixels flagged for detection, defects, saturation, or interpolation. The σMAD of aperture sums was 1,261 nJy. The median noise from the square root of the summed pixel variances was only 717 nJy. The measured noise gives a 5σ aperture depth of g = 21.90 AB mag. The median PSF enclosed-energy fraction at 150 positions was 0.874, giving a total point-source depth of about 21.75 AB mag.

**What to save**

Keep `plots/single.png`, `plots/coadd.png`, and `plots/difference.png`. Record the Butler identifiers or URIs for the single-visit and coadd catalogs, the difference image, and its candidate catalog. Pick one ordinary star that disappeared after subtraction and one location with a residual. Explain the evidence for your interpretation. If you find no convincing variable source, show a typical artifact.

<a id="run"></a>

## 15 Adapt the workflow, submit batch jobs, and troubleshoot

### 15.1 Run jobs with Slurm

An interactive session is useful for inspecting the quantum graph. For a batch run, put the commands for each stage in a Bash script and submit long jobs to Slurm. The example below runs Sections 7, 9, and 10 in sequence. **Skip any stage you have already completed.** On the login node, enter your working directory, source `env.sh`, and prepare the following scripts. Include the argument arrays in each script because batch jobs do not inherit Bash arrays from your interactive shell.

| File | What to copy from the cookbook |
| --- | --- |
| `single.sh` | The entire `single_args=(...)` definition and the corresponding `pipetask run` command from Section 7 |
| `joint.sh` | The `joint_args=(...)` definition and the corresponding `pipetask run` command from Section 9.2 |
| `final.sh` | The `final_cfg=(...)` definition and full `pipetask run` command from Section 10.1, followed by the command that generates the two tables in Section 10.2 |

Replace `YOUR_PARTITION` in the `#SBATCH` directive with the partition name for your batch job. Slurm reads this directive before Bash runs.

```bash
cd "$WORK"
cat > run_stage.sbatch <<'BASH'
#!/bin/bash -l
#SBATCH --partition=YOUR_PARTITION
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=64G
#SBATCH --time=08:00:00
#SBATCH --output=logs/%x-%j.out
set -e
source "$SLURM_SUBMIT_DIR/env.sh"
cd "$WORK"
set -o pipefail
source "$1"
BASH
```

At the end of each stage, check that all expected products exist. Use `raise` or `exit 1` to signal failure if any are missing. Append the following per-detector check to `single.sh`. For joint calibration, make a similar check for both sets of calibration solutions and the visits they cover.

```bash
cat >> "$WORK/single.sh" <<'CHECK'
python - <<'PY'
import os
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["SF"]])
want = {(v, d) for v in (364253, 364257) for d in range(9)}
for name in ("calexp", "src"):
    have = {(r.dataId["visit"], r.dataId["detector"]) for r in b.query_datasets(name)}
    if want - have:
        raise RuntimeError((name, "missing", sorted(want-have)))
PY
CHECK
```

Check the scripts for syntax errors, then submit the jobs in order. The `afterok` dependency requires the preceding job to exit successfully. The product checks prevent the next stage from starting if a detector is missing.

```bash
(
set -e
for f in run_stage.sbatch single.sh joint.sh final.sh
do
  bash -n "$f"
done
# Submit only after all four scripts pass the syntax check.
jid=$(sbatch --parsable --job-name=wfst_single run_stage.sbatch single.sh)
j2=$(sbatch --parsable --dependency=afterok:"$jid" --job-name=wfst_joint run_stage.sbatch joint.sh)
j3=$(sbatch --parsable --dependency=afterok:"$j2" --job-name=wfst_final run_stage.sbatch final.sh)
echo "single=$jid joint=$j2 final=$j3"
squeue -j "$jid,$j2,$j3" -o "%.12i %.18j %.12T %.10M %R"
)
# Once the job starts, read the log from your working directory in another shell.
# For example, if the output says single=12345, replace 12345 with the actual job ID.
# tail -n 30 logs/wfst_single-12345.out
```

Slurm accounting was disabled on the teaching cluster, where `sacct` reported `Slurm accounting storage is disabled`. Use `squeue` while the job runs. Once it exits, inspect the logs and read back the expected Butler products. Check dependent jobs before resubmitting an interrupted stage.

With PostgreSQL, set `J` after loading the environment in the batch script. Consider the CPU allocation, memory per process, and size of the quantum graph. For example, the two visits provide up to 18 independent CCDs for single-frame processing. On a node with eight allocated cores, start with `J=8` if each worker has enough memory. Run jobs that write to the same repository in sequence. The `-j` flag controls workers on one node. To use two nodes at once, run independent exercises in separate repositories. When combining data for a science analysis, use a consistent repository and consistent versions of the reference catalogs and calibrations.

### 15.2 Resume an interrupted run and locate products

If a job stopped partway through, reload the environment and restore the original argument arrays. Keep the inputs, configuration, and RUN unchanged. For the example from Section 7, first make sure no other job is writing to the same repository. **Skip the final `pipetask run` if all 18 pairs and all upstream tasks are complete.**

```bash
butler query-collections "$REPO" "$TAG/*"
butler query-datasets "$REPO" calexp src --collections "$SF" --where "$PAIR"
pipetask run "${single_args[@]}" --extend-run --skip-existing --register-dataset-types -j "$J"
```

Once all 58 single-frame quanta had finished, `pipetask qgraph` with the same resume options reported `previously succeeded` for all five task types, followed by `QuantumGraph was empty` and exit status 1. Verify the successful counts and read back the expected products. Without those checks, an empty graph can also mean that the input collections or selection were wrong.

`--skip-existing` skips each quantum whose outputs are complete. If a quantum left partial outputs, inspect the logs and write the replacement products to a separate RUN. After a successful repair, put that RUN first in a collection chain, ahead of the original results. If you change a reference catalog, flat, band, or task configuration, create a new output version and rerun the workflow from the first affected stage.

```bash
butler query-datasets "$REPO" calexp src --collections "$SF" \
  --where "instrument='WFST' AND visit=364253 AND detector=4" --show-uri
butler query-datasets "$REPO" deepCoadd deepCoadd_nImage --collections "$STACKED" --show-uri
butler query-datasets "$REPO" deepCoadd_meas deepCoadd_forced_src --collections "$MB" --show-uri
butler query-datasets "$REPO" deepDiff_differenceExp deepDiff_diaSrc --collections "$DIA" --show-uri
```

### 15.3 Troubleshooting

| Symptom | Next step |
| --- | --- |
| `MissingDatasetTypeError` for `preSourceTable_visit` | Check both input datasets for each visit, then use the preview in Section 9.1 with `-b` and `--show task-graph`. |
| `No module named wfst` or an unrecognized `WFC03642534` | Reload the environment on the execution node. Check `wfst.__file__` and the WFST metadata translator. This EXP-ID encodes exposure 364253 and detector 4. |
| A flat lacks a pointing or rotation angle during ingest | Check the exposure type. Verify that the flat was registered as `flat` with the right filter and detector. Science exposures need a valid initial pointing and camera rotation angle. |
| Empty quantum graph or missing flat | Query `raw → exposure → visit` in order. Check `WFST-G`, `WFST/calib`, the validity interval, time scale, and input collections. Select flats by exposure. |
| Missing `skypix`, `gaia_dr3`, or PS1 | Check the registered dataset types, `htm7`, and file paths from Section 4. Confirm that the compute node can read the shards and that `-i` includes `refcats`. |
| Jointcal finished, but the warp still uses the single-visit solution | Check both providers and connection prefixes in Section 10, the relevant row of `finalVisitSummary`, and the warp task's `visit_summary` connection. |
| Missing `recalibrated_star_unstandardized` | Apply `final_cfg` from Section 10 so that both the writer and reader use `source`. |
| Cannot import `lsst.pipe.tasks.assembleCoadd` | Use `$COADD` from Section 11. This installation provides the coadd assembly task in `lsst.drp.tasks.assemble_coadd`. |
| Conflicting `doWriteMatchesDenormalized` settings or missing deconvolved image | Use `mb_cfg` and all seven task labels in Section 12. Look for `deconvolved_deep_coadd`. |
| `No PSF found in visit summary` and no `deepCoadd` after the template run | Read the PSF from the template visit’s `calexp` as in Section 13.1. Check the output datasets, contributing visits, and count maps. |
| `BadSubtractionError` | Check `doSkySources` in Section 13.2, the blank positions, the difference image, the kernel stars, and the masks. Keep the quality thresholds and record the failed RUN. A difference image can exist after a failure, so also query `deepDiff_diaSrc`. |
| Empty template, too few kernel stars, or `NoWorkFound` during subtraction | Compare the footprints of the two visits. Check `$ONLY`, the visits in the template, valid pixels, `src`, and the PSF. Choose a CCD with sufficient overlap and enough stars. |
| Difference sources cluster around bad columns and bright stars | Overlay the masks and template coverage. Check saturation, registration, and the kernel fit. Record why you rejected each candidate. |

### 15.4 Find the corresponding scripts on the server

All paths in the table are relative to `$MAIN/` unless they begin with an environment variable. The server scripts refer to different project repositories, dates, collections, and sky regions. This cookbook brings their LSST commands together in one personal repository. It omits production file transfers, database synchronization, and project-specific target lists.

| Server scripts or configuration | Where to find the corresponding steps |
| --- | --- |
| `00a_log_to_raw.sh`, `00b_raw_preprocess_slurm.sh`, `pipe_raw_preprocess_v4.py` | Match raw data to the observing logs, preprocess individual amplifier channels, assemble each CCD, and prepare the headers. This exercise starts with the resulting FITS files. |
| `01_ingestRaws.sh`, `config/makeSkyMap.py` | Sections 3–5 register the camera, prepare reference catalogs, register the sky map, ingest raw datasets, and define visits. |
| `03a_buildFlat.sh`, `03b_certFlat.sh` | Section 6 runs cpFlat and certifies the flats for a specific validity interval. |
| `04_singleFrame.sh`, `05_preSrcTable.sh`, `01-04_ingest_flat_single_v2.sh` | The griz `#single` subset in Section 7 produces the preliminary source tables and the initial visit summaries. |
| `06_jointcal_griz.sh`, `config/wfst_ps1_colorterms.py` | Section 9 covers Gaia DR3 astrometry, PS1 color terms, and joint calibration. |
| `07_sourceTable.sh`, `07_sourceVisitTable_demo.sh` | Section 10 runs `#sourceTable` with the joint solutions explicitly connected, followed by `#step2e`. |
| `09_coadd.sh`, `09_coadd_demo.sh`, `coadd_test2/DRP_v29_coadd.yaml` | Section 11 uses the installed task classes to produce both types of warp, select visits, run CompareWarp, and map the number of contributing visits. |
| `10_multiband.sh`, `10_multiband_demo.sh` | Section 12 covers coadd detection, deconvolution, deblending, source measurement, and forced photometry. |
| The installed `$DRP_PIPE_DIR/pipelines/_ingredients/DRP-minimal-calibration.yaml` and `lsst.ip.diffim` | Section 13 builds a separate template and defines a three-task differencing pipeline in YAML. Its products go into a personal RUN. |

**Before switching to a new dataset**

Review the observing logs, time convention, preprocessing history, flat validity intervals, filters, and color terms. Update `FSEL`, `SSEL`, `PAIR`, `TARGET`, and the visit and detector numbers in the Python examples. Recompute the reference catalog footprint and patch IDs for the new pointings. For the u or w band, use the corresponding single-frame and joint calibration configurations with the matching synthetic reference catalog. Save the software environment, YAML files, commands, logs, and product queries with your observing notes.
