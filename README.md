# Two radii for a perturbed finite maximum

Verification package v1.0.0 · Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426)

[Paper on Hexagon](https://hexagonmath.org/2612.10307v1) · [GitHub Release](https://github.com/atsuosadahiro-gif/perturbed-finite-maximum-companion/releases/tag/v1.0.0)

Extract QSPACE-UNIVERSAL-P3-v1.0.0.zip. The archive includes the submitted TeX source, Python scripts, reference tables, checksums and a replay log.

## Reproduce the results

From the extracted directory with Python 3.12.16 and python-flint 0.9.0, run

```sh
python3 -B anc/replay.py --flint
```

Keep Python assertions enabled. The script verifies the ancillary manifest and compares nine regenerated outputs byte for byte with the stored results. Omit --flint to use the supplied Taylor intervals and check the other eight outputs with standard Python.

ChatGPT was used extensively in mathematical development, drafting and verification code. The replay tests reproducibility and does not constitute independent peer review.

## License

Atsuo Sadahiro, 2026. [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
