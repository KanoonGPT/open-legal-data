# KanoonGPT Open Legal Data Initiative

Apache-2.0 Indian legal datasets on Hugging Face.

This repository is a directory and index for the KanoonGPT Open Legal Data Initiative. The datasets themselves are hosted and distributed on Hugging Face, not in this repository. More context is on the [Open Legal Data Initiative page](https://kanoongpt.in/open-initiative/).

## Datasets

| Dataset | What it contains | Format | License |
|---|---|---|---|
| [Indian Case Laws](https://huggingface.co/datasets/KanoonGPT/indian-case-laws) | 17.1M Indian case-law records; Supreme Court of India + 25 High Courts; 1950–2026 (rolling) | Parquet (10.9 GB, 80 files) | Apache-2.0 |
| [Indian Legal Documents](https://huggingface.co/datasets/KanoonGPT/indian-legal-documents) | 35,851 Indian legal documents — Acts, Rules, Notifications, Circulars, Orders, Regulations, Guidelines, Ordinances, Schemes, Manuals, Policies and similar instruments; 1970–2026 | Parquet (471 MB, 12 files) | Apache-2.0 |
| [IndiaCode OCR Text Blocks](https://huggingface.co/datasets/KanoonGPT/indiacode-text-blocks) | OCR text blocks from IndiaCode; 1793–2026; 427,509,192 tokens | Parquet, one file per year | Apache-2.0 |
| [Supreme Court of India Case Law OCR Text Blocks](https://huggingface.co/datasets/KanoonGPT/india-supreme-court-case-law-text-blocks) | OCR text extracted from Supreme Court of India judgment PDFs, organized by year | Parquet | Apache-2.0 |

All four datasets are public, ungated and released under the Apache License 2.0. See [DATASETS.md](DATASETS.md) for per-dataset schema details and [LICENSE](LICENSE) for the full license text.

## How to use

Load a dataset with the Hugging Face `datasets` library:

```python
from datasets import load_dataset

ds = load_dataset("KanoonGPT/indian-legal-documents")
print(ds["train"][0])
```

Or download the Parquet files directly from the dataset page on Hugging Face:

- https://huggingface.co/datasets/KanoonGPT/indian-case-laws
- https://huggingface.co/datasets/KanoonGPT/indian-legal-documents
- https://huggingface.co/datasets/KanoonGPT/india-supreme-court-case-law-text-blocks
- https://huggingface.co/datasets/KanoonGPT/indiacode-text-blocks

## Links

- Hugging Face collection: https://huggingface.co/collections/KanoonGPT/open-legal-data-initiative-6b2e9042974774185cb9c7ba
- Hugging Face organization: https://huggingface.co/KanoonGPT
- Open Legal Data Initiative page: https://kanoongpt.in/open-initiative/
- Free IPC↔BNS converter: https://kanoongpt.in/tools/ipc-to-bns/

## Licensing

Each dataset is released under the Apache License 2.0 (`apache-2.0`), as stated on its Hugging Face dataset card. See [LICENSE](LICENSE). Verify the license on each dataset card before use.

## Attribution and acknowledgements

As stated on the [Indian Case Laws dataset card](https://huggingface.co/datasets/KanoonGPT/indian-case-laws), that dataset is built from public Indian court judgment data sourced from the eCourts judgments ecosystem and mirrored through the AWS Open Data releases for Indian High Court and Indian Supreme Court judgments. The card thanks:

- [Pradeep Vanga](https://www.linkedin.com/in/pradeepvanga/) and contributors to the open court-data ecosystem
- [vanga/indian-high-court-judgments](https://github.com/vanga/indian-high-court-judgments)
- [vanga/indian-supreme-court-judgments](https://github.com/vanga/indian-supreme-court-judgments)
- AWS and the [Registry of Open Data on AWS](https://registry.opendata.aws/) for sponsoring public hosting and access infrastructure

Upstream open-data references on that card:

- [Indian High Court Judgments — AWS Open Data](https://registry.opendata.aws/indian-high-court-judgments/)
- [Indian Supreme Court Judgments — AWS Open Data](https://registry.opendata.aws/indian-supreme-court-judgments/)

The other three dataset cards do not list separate upstream acknowledgements at the time of writing.

## Contact

KanoonGPT Support — public contact email: **TO CONFIRM**.

## Notes

- This repository is a directory/index only. It does not host the data, and issues here are for corrections to this repository's documentation and dataset metadata.
- Data questions and corrections can be raised via the **Discussions** tab on each Hugging Face dataset page.
- The datasets and tools are provided for informational and research purposes and are not legal advice. Some dataset fields are machine-extracted and may contain errors; verify important legal facts against original court records and official sources.
