# KanoonGPT Open Legal Data Initiative

Open Indian legal datasets on Hugging Face.

This repository is a directory and index for the KanoonGPT Open Legal Data Initiative. The datasets themselves are hosted and distributed on Hugging Face, not in this repository. More context is on the [Open Legal Data Initiative page](https://kanoongpt.in/open-initiative/).

## Datasets

| Dataset | What it contains | Format | License |
|---|---|---|---|
| [Indian Case Laws](https://huggingface.co/datasets/KanoonGPT/indian-case-laws) | Structured case metadata for 17.1M Indian case-law records (not full judgment texts); Supreme Court of India + 25 High Courts; 1950–2026 (rolling); S3 source links to original judgment PDFs where available (`source_pdf_s3_url`) | Parquet (10.9 GB, 80 files) | CC BY 4.0 (upstream data); KanoonGPT packaging/schema additions Apache-2.0 where separable |
| [Indian Legal Documents](https://huggingface.co/datasets/KanoonGPT/indian-legal-documents) | 35,845 Indian legal documents — Acts, Rules, Notifications, Circulars, Orders, Regulations, Guidelines, Ordinances, Schemes, Manuals, Policies and similar instruments; 1970–2026 | Parquet (471 MB, 8 files) | Apache-2.0 |
| [IndiaCode OCR Text Blocks](https://huggingface.co/datasets/KanoonGPT/indiacode-text-blocks) | OCR text blocks from IndiaCode; 1793–2026; 427,509,192 tokens | Parquet, one file per year | Apache-2.0 |
| [Supreme Court of India Case Law OCR Text Blocks](https://huggingface.co/datasets/KanoonGPT/india-supreme-court-case-law-text-blocks) | OCR text extracted from Supreme Court of India judgment PDFs, organized by year | Parquet | Apache-2.0 |

All four datasets are public and ungated. Indian Case Laws is released under CC BY 4.0 for upstream data, with KanoonGPT packaging/schema additions under Apache-2.0 where separable; the other three datasets are released under the Apache License 2.0. See [DATASETS.md](DATASETS.md) for per-dataset schema and license details, and [LICENSE](LICENSE) for the Apache-2.0 license covering this repository's documentation and index.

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

- Hugging Face collection: https://huggingface.co/collections/KanoonGPT/open-legal-data-initiative
- Hugging Face organization: https://huggingface.co/KanoonGPT
- Open Legal Data Initiative page: https://kanoongpt.in/open-initiative/
- Free IPC↔BNS converter: https://kanoongpt.in/tools/ipc-to-bns/

## Licensing

Licenses are set per dataset on Hugging Face:

- **Indian Case Laws:** CC BY 4.0 for the upstream court data, with attribution to the upstream sources listed below. KanoonGPT's structured metadata schema, packaging and added fields are Apache-2.0 where separable.
- **Indian Legal Documents, IndiaCode OCR Text Blocks, and Supreme Court of India Case Law OCR Text Blocks:** Apache-2.0.

The Apache-2.0 [LICENSE](LICENSE) in this repository covers the repository documentation and index only; it does not override the license of any dataset. Verify the license on each dataset card before use.

## Attribution and acknowledgements

As stated on the [Indian Case Laws dataset card](https://huggingface.co/datasets/KanoonGPT/indian-case-laws), that dataset provides structured case metadata (not full judgment texts) and is built from public Indian court judgment data sourced from the eCourts judgments ecosystem and mirrored through the AWS Open Data releases for Indian High Court and Indian Supreme Court judgments. Those upstream AWS Open Data court datasets are licensed CC BY 4.0, and Indian Case Laws is distributed under CC BY 4.0 with attribution to them. Where available, records include S3 source links to the original judgment PDFs (`source_pdf_s3_url`). The card thanks:

- [Pradeep Vanga](https://www.linkedin.com/in/pradeepvanga/) and contributors to the open court-data ecosystem
- [vanga/indian-high-court-judgments](https://github.com/vanga/indian-high-court-judgments)
- [vanga/indian-supreme-court-judgments](https://github.com/vanga/indian-supreme-court-judgments)
- AWS and the [Registry of Open Data on AWS](https://registry.opendata.aws/) for sponsoring public hosting and access infrastructure

Upstream open-data references on that card:

- [Indian High Court Judgments — AWS Open Data](https://registry.opendata.aws/indian-high-court-judgments/)
- [Indian Supreme Court Judgments — AWS Open Data](https://registry.opendata.aws/indian-supreme-court-judgments/)

The other three dataset cards do not list separate upstream acknowledgements at the time of writing.

## Contact

KanoonGPT Support — **support@kanoongpt.in**.

## Notes

- This repository is a directory/index only. It does not host the data, and issues here are for corrections to this repository's documentation and dataset metadata.
- Data questions and corrections can be raised via the **Discussions** tab on each Hugging Face dataset page.
- The datasets and tools are provided for informational and research purposes and are not legal advice. Some dataset fields are machine-extracted and may contain errors; verify important legal facts against original court records and official sources.
