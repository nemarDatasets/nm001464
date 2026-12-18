[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001464-blue)](https://doi.org/10.82901/nemar.nm001464)

# Data for Laminar organization of cellular microcircuits modulating human interictal epileptiform discharges

## What this dataset is

BIDS (raw) iEEG dataset: Data for Laminar organization of cellular microcircuits modulating human interictal epileptiform discharges. This deposit contains 1 participant(s); 1 iEEG recording(s); task(s): rest. Source record: https://doi.org/10.5281/zenodo.18651142.
Source: zenodo record 18651142 (doi:10.5281/zenodo.18651142, cc-by-4.0) 'Data for Laminar organization of cellular
The release is figure source data. The only long voltage time series in it is source_data/FIG1/sample_ieds_lfp_vars.npz:
one continuous local field potential excerpt from a Neuropixels probe in human cortex, 384 contacts, 512 Hz (fs_lfp),
19.5 min, with the contact depth along the probe (chan_depth, um). It is written here as one continuous run. Values
are signed and centred on zero (voltage); units are not stated (channels.tsv units n/a; std about 18, consistent with
microvolts).

The participant of this excerpt is not named in the file; the release's figure files name recordings NP35 and NP66
style; no NP35/NP66 recording is listed there, so the person overlap is unknown. Do not pool subject counts without checking.
Spike data, IED-locked epochs, short example traces and other figure panels of the release are not included.

## Person overlap note


## Citation and contact

Alexander Silva, Jonathan Kleen. "Data for Laminar organization of cellular microcircuits modulating human interictal epileptiform discharges". https://doi.org/10.5281/zenodo.18651142. This deposit is a preserving BIDS structure BIDS conversion of that release.

## Source and provenance
Licence / terms: CC-BY-4.0 (zenodo record licence).

## Who may use the data
(https://doi.org/10.5281/zenodo.18651142).

## Ethics

University of California, San Francisco (UCSF) Institutional Review Board; written informed consent (Silva et al. 2026, Nature Neuroscience, doi:10.1038/s41593-026-02258-4).

## Licence and ethics status (2026-12-04)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: University of California, San Francisco (UCSF) Institutional Review Board; written informed consent (Silva et al. 2026, Nature Neuroscience, doi:10.1038/s41593-026-02258-4)..

## At a glance

- 1 participant(s); task(s): rest (conversion is preserving BIDS structure; details in Conversion below).

## Conversion

Converted to BIDS iEEG (`DatasetType`: `raw`) using convert_co1103.py, co1103_stage.py preserving BIDS structure. Sidecar sampling frequency: 512.0 Hz.
