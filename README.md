# Exploitation-aware vulnerability prioritization: code and data

Run (Python 3.13, git, internet access to GitHub; about 10 minutes plus downloads):

    pip install -r requirements.txt
    sh run.sh            # fetch.py -> build_panel.py -> eval.py -> figs.py

Compare results.txt with expected_results.txt.
To skip rebuilding: `mkdir -p data && cp dataset/panel.csv.xz data_frozen/* data/ && python3 eval.py && python3 figs.py`

## Contents
- manifest.json    exact commits, per-snapshot commits and EPSS files, SHA-256 checksums
- data_frozen/     KEV catalog and extracted NVD fields (the mirror deletes old release files)
- extract_nvd.py   how the NVD extract was derived (provenance only)
- dataset/         derived panel: cve, T (snapshot), cvss, epss, M (maturity), y (added to KEV before next snapshot)
- expected_results.txt   every metric, interval and ablation in the paper

## Data sources and terms
NVD (NIST), KEV (CISA), EPSS (FIRST / Empirical Security), Metasploit (Rapid7), Nuclei templates
(ProjectDiscovery), PoC-in-GitHub (nomi-sec). Each keeps its own terms; check them before redistributing.
This product uses data from the NVD API but is not endorsed or certified by the NVD.
EPSS: Jacobs et al., https://www.first.org/epss

A code licence will be stated in the public release.
