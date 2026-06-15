---
name: ieee-bibfix
description: |
  Fix and format .bib files to comply with IEEEtran bibliography style for IEEE/ACM journal submissions.
  Use this skill whenever the user mentions: IEEE format, IEEEtran, bibliography, .bib file, reference formatting,
  journal submission references, citation style, BibTeX fixing, or when working with academic paper references.
  This skill handles title protection, journal abbreviation, author format, entry type correction, arXiv formatting,
  and missing field detection. Always use this skill when the user has a .bib file that needs IEEE formatting,
  even if they don't explicitly say "IEEE" — if they mention "references" + "fix" or "format", this is likely the right skill.
---

# IEEE Bibliography Fixer

Fix `.bib` files to comply with IEEEtran bibliography style (`\bibliographystyle{IEEEtran}`).
This skill analyzes `.bib` entries, identifies formatting issues, and provides corrected versions.

## When to Use

- User has a `.bib` file for an IEEE/ACM journal or conference submission
- User asks to fix, clean, or format bibliography entries
- User wants to check if their references comply with IEEE style
- User provides raw citation data (from Google Scholar, DBLP, etc.) and needs proper `.bib` entries

## Quick Diagnosis Checklist

When given a `.bib` file, check each entry against this list:

### 1. Title Protection (CRITICAL)

IEEEtran converts titles to sentence case. Acronyms and proper nouns MUST be wrapped in `{}` to preserve capitalization.

**Protected words** (non-exhaustive):
```
IP, IPv4, IPv6, GNN, GCN, CNN, DNS, API, IT, WHOIS, SDN, NFV, IoT, AI, ML, DL,
GeoCAM, GNN-Geo, GWS-Geo, GraphNEI, DeepGCNs, Nodeformer, TransGNN, TrustGeo, RipGeo,
IEEE, ACM, NeurIPS, ICML, ICCV, ECCV, IJCAI, AAAI, ICASSP, SIGCOMM, SIGKDD, SIGIR, INFOCOM,
PMLR, Google Maps, Internet, Cramer-Rao, Detroit, SCAMPER
```

**Pattern**: Any uppercase acronym (2+ letters) or proper noun in a title needs `{}` protection.

**Example**:
```bibtex
% WRONG
title={GNN-Geo: a graph neural network-based fine-grained IP geolocation framework}

% CORRECT
title={{GNN-Geo}: A graph neural network-based fine-grained {IP} geolocation framework}
```

### 2. Author Format

IEEE style: `F. Lastname` (initials first, surname last), separated by `and`.

```bibtex
% WRONG
author={Ding, Shichang and Zhao, Fan and Luo, Xiangyang}
author={Shichang Ding and Fan Zhao and Xiangyang Luo}

% CORRECT
author={S. Ding and F. Zhao and X. Luo}
```

**Special cases**:
- Hyphenated names: `T.-Y. Liu` (not `T. Liu` or `Tie-Yan Liu`)
- Particle names: preserve particles (e.g., `van`, `de`, `von`)
- "and others": keep as-is at the end
- Chinese names: `Lastname, Firstname` in BibTeX auto-parses correctly; just ensure `Firstname Lastname` → `F. Lastname`

### 3. Journal Name Abbreviation

IEEE uses standard abbreviations. Common ones:

| Full Name | IEEE Abbreviation |
|-----------|-------------------|
| IEEE/ACM Transactions on Networking | IEEE/ACM Trans. Netw. |
| IEEE Transactions on Network Science and Engineering | IEEE Trans. Netw. Sci. Eng. |
| IEEE Transactions on Neural Networks and Learning Systems | IEEE Trans. Neural Netw. Learn. Syst. |
| IEEE Transactions on Mobile Computing | IEEE Trans. Mobile Comput. |
| IEEE Transactions on Services Computing | IEEE Trans. Serv. Comput. |
| IEEE Transactions on Emerging Topics in Computational Intelligence | IEEE Trans. Emerg. Topics Comput. Intell. |
| IEEE Transactions on Cybernetics | IEEE Trans. Cybern. |
| IEEE Communications Surveys & Tutorials | IEEE Commun. Surv. Tutor. |
| IEEE Systems Journal | IEEE Syst. J. |
| IEEE Access | IEEE Access (no abbreviation) |
| Computer Networks | Comput. Netw. |
| Computer Communications | Comput. Commun. |
| Information Processing & Management | Inf. Process. Manage. |
| Concurrency and Computation: Practice and Experience | Concurrency Comput., Pract. Exp. |
| ACM SIGCOMM Computer Communication Review | ACM SIGCOMM Comput. Commun. Rev. |
| EURASIP Journal on Image and Video Processing | EURASIP J. Image Video Process. |
| Frontiers of Computer Science | Frontiers Comput. Sci. |
| Journal of Information Security and Applications | J. Inf. Secur. Appl. |
| Applied Soft Computing | Appl. Soft Comput. |
| Neural Networks | Neural Netw. |
| Security and Communication Networks | Secur. Commun. Netw. |
| Economic geography | Econ. Geogr. |
| Computers & geosciences | Comput. Geosci. |
| Science China Information Sciences | Sci. China Inf. Sci. |
| Applied Sciences | Appl. Sci. |
| Electronic Research Archive | Electron. Res. Arch. |

**Note**: IEEEtran does NOT auto-abbreviate journal names. The `journal` field in `.bib` is output as-is.

### 4. Conference Name Format

Conference entries should use `Proc.` prefix and abbreviated names.

```bibtex
% WRONG
booktitle={Proceedings of the 28th ACM SIGKDD conference on knowledge discovery and data mining}
booktitle={International conference on machine learning}
booktitle={2016 IEEE conference on computer communications workshops (INFOCOM WKSHPS)}

% CORRECT
booktitle={Proc. 28th ACM SIGKDD Conf. Knowl. Discovery Data Mining}
booktitle={Proc. Int. Conf. Mach. Learn. (ICML)}
booktitle={Proc. IEEE INFOCOM Workshops}
```

**Common conference abbreviations**:

| Full | Abbreviation |
|------|-------------|
| ACM SIGCOMM | Proc. ACM SIGCOMM Conf. |
| ACM SIGKDD | Proc. ACM SIGKDD Conf. Knowl. Discovery Data Mining |
| ACM SIGIR | Proc. ACM SIGIR Conf. |
| NeurIPS | Proc. Adv. Neural Inf. Process. Syst. |
| ICML | Proc. Int. Conf. Mach. Learn. (ICML) |
| ICCV | Proc. IEEE/CVF Int. Conf. Comput. Vis. (ICCV) |
| CVPR | Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR) |
| ECCV | Proc. Eur. Conf. Comput. Vis. (ECCV) |
| AAAI | Proc. AAAI Conf. Artif. Intell. |
| IJCAI | Proc. Int. Joint Conf. Artif. Intell. (IJCAI) |
| ICASSP | Proc. IEEE Int. Conf. Acoust., Speech Signal Process. (ICASSP) |
| INFOCOM | Proc. IEEE INFOCOM |
| NSDI | Proc. USENIX NSDI |
| ISCC | Proc. IEEE Symp. Comput. Commun. (ISCC) |
| Web Conference | Proc. Web Conf. |
| PAM | Proc. Int. Conf. Passive Active Netw. Meas. |

### 5. Entry Type Corrections

| Mistake | Correction |
|---------|------------|
| NeurIPS/ICML as `@article` | Change to `@inproceedings` with `booktitle` |
| arXiv preprint as `@article` | Change to `@misc` with `note={year, arXiv:XXXX}` |
| Tech report as `@article` | Change to `@techreport` with `institution` |

**NeurIPS/ICML/ICCV/etc. are conferences, NOT journals.** Use `@inproceedings`.

### 6. arXiv Format

```bibtex
% WRONG
journal={arXiv preprint arXiv:2303.10993}

% CORRECT
@misc{key,
  ...
  note={2023, arXiv:2303.10993},
  year={2023}
}
```

**Important**: If using `note` with year, do NOT also include a separate `year` field — this causes duplicate years in output (e.g., "2023, 2023, arXiv:..."). Either:
- Use only `note={2023, arXiv:...}` without `year`, OR
- Use `year={2023}` and `note={arXiv:2303.10993}` (but the first format is preferred for IEEE)

### 7. Organization Field

Remove `organization={IEEE}`, `organization={Springer}`, `organization={PMLR}` — these cause redundant output. If needed, use `publisher` instead.

### 8. Missing Fields

Check for missing volume, number, pages, month, DOI. Flag entries that need supplementary information.

| Entry Type | Required Fields |
|-----------|----------------|
| @article | author, title, journal, year. Recommend: volume, number, pages, doi |
| @inproceedings | author, title, booktitle, year. Recommend: pages |
| @misc (arXiv) | author, title, note, year |
| @techreport | author, title, institution, year. Recommend: number |

### 9. Title Issues

- Remove trailing periods from titles: `applications.}` → `applications}`
- Fix typos: `scoresfor` → `scores for`
- Sentence case after colons: `theory, methods` → `Theory, methods` (first word after colon capitalized)

### 10. Page Number Format

For large page numbers, ensure no spaces: `20321--20332` not `20 321--20 332`.

Use `--` (double hyphen) for page ranges in BibTeX. If LaTeX renders spaces in large numbers, add `\usepackage{cite}` to the preamble.

## Output Format: `p.` vs `pp.`

IEEEtran uses:
- `pp.` for page ranges: `pp. 592–609`
- `p.` for single page/article number: `p. 111721`

This is automatic — do not manually set it in `.bib`.

## Workflow: Analyzing a .bib File

1. **Read** the entire `.bib` file
2. **For each entry**, check all items in the diagnosis checklist above
3. **Produce** an annotated version with:
   - Original entry preserved
   - Issues listed as comments below
   - Corrected entry as comments below
4. **Flag** entries missing volume/number/pages — mark clearly for user to find
5. **Report** summary statistics: how many entries affected by each issue type

## Workflow: Creating a Single .bib Entry

When given raw citation data (from Google Scholar, a PDF, or text):

1. Identify entry type (`@article`, `@inproceedings`, `@misc`, `@techreport`)
2. Apply all formatting rules above
3. Protect acronyms in title
4. Format authors as `F. Lastname`
5. Abbreviate journal/conference name
6. Add DOI if available
7. Output the corrected `.bib` entry

## Example: Full Entry Fix

**Input** (from Google Scholar):
```bibtex
@article{ding2023gnn,
  title={GNN-Geo: a graph neural network-based fine-grained IP geolocation framework},
  author={Ding, Shichang and Luo, Xiangyang and Wang, Jinwei and Fu, Xiaoming},
  journal={IEEE Transactions on Network Science and Engineering},
  volume={10},
  number={6},
  pages={3543--3560},
  year={2023},
  publisher={IEEE}
}
```

**Output** (IEEEtran-compliant):
```bibtex
@article{ding2023gnn,
  title={{GNN-Geo}: A graph neural network-based fine-grained {IP} geolocation framework},
  author={S. Ding and X. Luo and J. Wang and X. Fu},
  journal={IEEE Trans. Netw. Sci. Eng.},
  volume={10},
  number={6},
  pages={3543--3560},
  year={2023}
}
```

**Changes made**:
1. Title: `GNN-Geo` → `{GNN-Geo}`, `IP` → `{IP}`, `a` → `A` (after colon)
2. Author: `Ding, Shichang` → `S. Ding` (and similar for all)
3. Journal: Full name → IEEE abbreviation
4. Removed `publisher={IEEE}` (redundant for IEEE journals)
