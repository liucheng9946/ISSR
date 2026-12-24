# ISSR | Incomplete Similarity Structural Responses

**[Download the complete dataset](https://github.com/liucheng9946/ISSR/releases/download/v1.0/ISSR_v1.0_full.zip)** · [SHA-256](https://github.com/liucheng9946/ISSR/releases/download/v1.0/SHA256SUMS.txt) · [Data dictionary](DATA_DICTIONARY.md) · [Submit community data](https://github.com/liucheng9946/ISSR-Community/issues/new/choose)

ISSR enables comparisons of structural responses reconstructed at prototype scale under the same engineering conditions. The complete v1.0 archive contains 3,500 cases, 8,400 computed response histories, 16,468,200 scalar response values and three separate prototype baselines.

|Scenario|Scales|Methods|Cases|Computed histories|
|---|---|---|---:|---:|
|CQS · Cyclic quasi-static loading|1/2, 1/4, 1/10|DA, CSL|1,400|2,800|
|MQS · Monotonic quasi-static loading|1/2, 1/4, 1/10|DA, CSL, GSL|1,400|4,200|
|HS · Hybrid simulation|1/2, 1/4|DA, CSL|700|1,400|

## Read a response

Download **ISSR_v1.0_full.zip** from Releases. GitHub's automatic source archives contain the catalog and documentation only. Compare the ZIP hash with SHA256SUMS.txt, extract into an empty directory and run these commands from the extracted dataset root with Python 3.9+.

```sh
python -m pip install -r requirements.txt
python -B tools/verify_issr.py
python -B tools/read_issr.py --scenario MQS --scale 1/4 --method CSL --geometry-id G10 --material-id M05 --height-id H04
```

```python
from tools import read_issr as db

key = ("CQS", "1/2", "QS050_G09_M03_H03", "DA")
response = db.load_response(*key)
print(response["force_N"].shape)  # (630,)
print(db.engineering_error(*key))
prototype = db.load_prototype("CQS")
```

The reader accepts MQS for the stored scenario code SQS. Predictions are separate from computed histories. Use the individual task splits to evaluate incremental expansion.

## Version and contributions

This complete ISSR v1.0 distribution supersedes the earlier partial IISR-Bench snapshot bearing the same tag. Record the archive name and SHA-256 with your results. Older local copies require a fresh download.

Only maintainers publish official data. Submit external records to [ISSR-Community](https://github.com/liucheng9946/ISSR-Community). Community submissions remain unverified until reviewed and enter ISSR only through a subsequent official release.

[Browse cases](catalog/CASE_INDEX.csv) · [Counts by scale](catalog/COMPOSITION.csv)

Archive SHA-256 `55f5617d7c0685b030d4ca37bb0c0056fae12d7683ea0f864e7b43bd7d7befb3`

## License and attribution

Copyright © 2026 ISSR Research Team

- **Dataset and documentation** · [CC BY-NC 4.0](LICENSES/CC-BY-NC-4.0.txt). Noncommercial research, education and model training are welcome. When sharing, credit the creators, link to the source and license, retain applicable notices and identify changes.
- **Python tools** · [MIT License](LICENSES/MIT.txt) for `tools/read_issr.py` and `tools/verify_issr.py`. This includes commercial use of the tools. Data permissions are separate.

The [licensing notice](LICENSE) identifies the complete v1.0 archive by SHA-256. Keep the notice and license texts with your download. For commercial use of the data, [contact the ISSR Research Team](https://github.com/liucheng9946/ISSR/issues/new) for separate authorization. Include only public information in an issue.

Suggested citation

> ISSR Research Team (2026). ISSR: A Structural Response Dataset under Incomplete Similarity with Incremental Data Expansion (Version 1.0). https://github.com/liucheng9946/ISSR/releases/tag/v1.0

See [contribution guidelines](CONTRIBUTING.md) for attribution and review procedures.
