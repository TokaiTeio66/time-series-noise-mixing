# Time-series denoising with mixed noise sources

**Do Immediate Gains Determine When to Mix Noise Sources in Time-Series Denoising?**  
Chenglong Lu

This repository preserves the ten original ZIP files that make up Online Appendix 1. Together they contain the Python implementation, experiment settings, simulation results, figure data and Pooled Server Metrics (PSM) training observations.

## Reconstruct the appendix

1. Download this repository with **Code → Download ZIP** and unzip the download, or clone the repository. Keep the ten `OA1_*.zip` files together.
2. From that folder, run the following with 64-bit Python 3.12. Allow about 1 GB of free space. These steps run offline using the Python standard library.

```sh
python -m zipfile -e OA1_01_Code_and_F1.zip .
cd Online_Appendix_1
python -B prepare.py
python -B prepare.py --check
```

The preparation script reads the other nine archives, assembles the PSM CSV, and checks 2,105 study files and 132,481 training observations. To verify the ZIP downloads themselves, use [SHA256SUMS.txt](SHA256SUMS.txt) in the repository root.

## Check the results

In a fresh Python environment, run these commands from `Online_Appendix_1`.

```sh
python -m pip install -r requirements.txt
python -B run_checks.py
```

The basic suite contains 10 checks. Use `python -B run_checks.py --extended` for all 20. For full simulation and plotting commands, see the extracted `README.md`. The extracted `ARTICLE_MAP.md` links each figure and table to the supporting code and data.

## Archive contents

| Files | Contents |
| --- | --- |
| `OA1_01` | Source code, verification scripts, instructions, F1 study records and PSM window index |
| `OA1_02`–`OA1_04` | F2 arrays, parameters, summaries, plotting data and five figures |
| `OA1_05` | F3–F7 results, batch data and the F5 pilot |
| `OA1_06`–`OA1_10` | Five consecutive portions of the PSM training CSV with their attribution and license |

## Data credit

The Pooled Server Metrics training data are © 2021 eBay Inc., distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The five portions retain the original column names. The preparation script reconstructs the original training file. Each data ZIP includes `ATTRIBUTION.txt` and `LICENSE.txt`.

Ahmed Abdulaal, Zhuanghua Liu and Tomer Lancewicki (2021). [Practical Approach to Asynchronous Multivariate Time Series Anomaly Detection and Localization](https://doi.org/10.1145/3447548.3467174). KDD, 2485–2494.
