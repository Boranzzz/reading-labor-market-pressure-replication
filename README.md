# Reading Labor-Market Pressure Through Buffer Sectors
## A Measurement Framework — Replication Materials

**Zhang Boran · The Chinese University of Hong Kong**

This repository provides the paper-specific replication snapshot released on
**December 9, 2026**, corresponding to the supplied manuscript dated December 8, 2026.

**[Download the complete replication package](https://github.com/Boranzzz/reading-labor-market-pressure-replication/raw/refs/heads/main/Replication_Package_2026-12-09.zip)**

[SHA-256 checksum](Replication_Package_2026-12-09.zip.sha256) · [Author's research page](https://boranzzz.github.io/research/)

## Reproduce the results

Download and extract `Replication_Package_2026-12-09.zip`, then open the extracted
`Replication_Package_2026-12-09` directory. Read its `README.md` before running.
The complete, versioned folder structure is inside the ZIP.

```sh
python -m venv .venv
```

Activate the environment (`source .venv/bin/activate` on macOS/Linux or
`.venv\Scripts\activate` on Windows), then:

```sh
python -m pip install -r requirements.txt
python verify_package.py
python run_all.py
```

The default run is offline and writes only to the package's `outputs/` folder.
It reproduces the numerical materials for **11 tables and five figures**, including
French and Chinese bootstrap inference. The prepared-input run passed **275 checks**
in an independent extracted directory with network and original-project file access
blocked. Software versions and verification records are included in the package.

## Contents

- Portable estimation and plotting code, with a unified entry point.
- Analysis samples, official aggregate extracts and survey-replicate aggregate estimates.
- Source ledgers, measurement definitions, historical preprocessing procedures and data-access instructions.
- Regenerated LaTeX tables, vector figures, a results preview and numerical checks.
- The manuscript PDF identifying this empirical snapshot.

The applications cover Brazil, France, China and Côte d'Ivoire. This release preserves
the distinction between experimental employment reallocation, conditional excess-
participation calculations and empirically identified structural bounds.

## Data access and replication boundaries

**No respondent-level microdata are distributed.** The normal run uses aggregate
survey-replicate estimates for Brazil and aggregate cells/inference inputs for
Côte d'Ivoire. Optional raw-data rebuilds were separately tested; instructions and
original release hashes are included. Recipients must obtain the relevant original
files through [IBGE](https://ftp.ibge.gov.br/Trabalho_e_Rendimento/Pesquisa_Nacional_por_Amostra_de_Domicilios_continua/)
and the [World Bank Microdata Library](https://microdata.worldbank.org/catalog/6774)
under the applicable provider conditions.

Chinese bulletin transcription and unresolved source issues remain documented.
The complete current manuscript's LaTeX project is not included. Figure 1 is preserved
as vector artwork extracted from the supplied PDF; Figures 2–5 are regenerated.

See `documentation/KNOWN_ISSUES.md` inside the ZIP for the last-decimal discrepancy
in Table 6 and the narrower denominator used for the Brazilian motive share.
These qualifications are retained rather than silently changed to force agreement.

## Attribution and reuse

Cite the paper and the original data providers when using these materials. The
package does not grant a new license over third-party data or historical code.
The detailed access and attribution notes are included in
`documentation/LICENSE_AND_DATA_ACCESS.md`.

## Integrity

SHA-256 of the complete replication ZIP:

```text
a2073e679f92a0068d20afc540e43720011b320dda5679322aaef6653572cc56
```
