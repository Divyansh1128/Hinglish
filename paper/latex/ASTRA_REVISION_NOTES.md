# Astra revision notes

Checked 6 December 2026. Recommendations only; `main.tex` and `references.bib` were not edited.

## 1. Requested BibTeX

**Verdict: both verified against ACL Anthology's “Export citation” text.** The `.bib` download endpoints were unavailable, so the entries below reproduce the page exports, omitting abstracts and using the requested keys. In particular, HI-REASO's exported key is `hosain-etal-2026-hi`; its replacement below is intentional. DOI strings are preserved exactly as displayed, without inserting `/v1/`.

[HI-REASO source and citation export](https://aclanthology.org/2026.findings-emnlp.481/): exact title and bibliographic fields below.

```bibtex
@inproceedings{hosain-etal-2026-hireaso,
  title = "{HI}-{REASO}: A Multi-Level Multi-Faceted {H}indi Mathematical Evaluation Suite for Foundation Models",
  author = "Hosain, Md Tanzib and Gupta, Rajan Das and Tripty, Zannatul Fardaush and Morol, Md Kishor",
  editor = "Lee, Hung-Yi and Dev, Sunipa and Li, Jessy and Elliott, Desmond",
  booktitle = "Findings of the {A}ssociation for {C}omputational {L}inguistics: {EMNLP} 2026",
  month = oct,
  year = "2026",
  address = "Budapest, Hungary",
  publisher = "Association for Computational Linguistics",
  url = "https://aclanthology.org/2026.findings-emnlp.481/",
  doi = "10.18653/2026.findings-emnlp.481",
  pages = "10090--10112",
  ISBN = "979-8-89176-462-0"
}
```

[LIPI source and citation export](https://aclanthology.org/2026.wat-1.2/): exact title and bibliographic fields below.

```bibtex
@inproceedings{gautam-2026-lipi,
  title = "{LIPI}: Transliterating {H}indi the Way People Type It",
  author = "Gautam, Abhishek",
  editor = "Nakazawa, Toshiaki and Goto, Isao",
  booktitle = "Proceedings of the Thirteenth Workshop on {A}sian Translation ({WAT} 2026)",
  month = nov,
  year = "2026",
  address = "Hengqin, China",
  publisher = "Association for Computational Linguistics",
  url = "https://aclanthology.org/2026.wat-1.2/",
  doi = "10.18653/2026.wat-1.2",
  pages = "9--16",
  ISBN = "979-8-89176-446-0"
}
```

## 2. CodeMixBench (`yang-chai-2025-codemixbench`)

**Verdict: Hindi-English GSM8K is confirmed; Devanagari + Latin is corroborated by downstream documentation, but an explicit script-identifying sentence was not found in the PDF.** Do not present that script claim as a verbatim statement from Yang and Chai.

Exact sentence excerpt, §3.1, printed p. 2141 (PDF p. 3):

> “For mathematical reasoning, we created the code-mixed GSM8K (CM-GSM8K), derived from the GSM8K test set”

The sentence continues with the Cobbe citation and describes step-by-step solutions. Table 2, printed p. 2144 (PDF p. 6), explicitly includes the Hindi-English row under CM-GSM8K; Table 3, p. 2153 (PDF p. 15), marks Hindi-English math coverage. [Original PDF](https://aclanthology.org/2025.emnlp-main.109.pdf#page=3).

The CodeMixTax authors' account of their reused data labels CM's script **“Latin + Devanagari”** and states:

> “Only CM ships with CodeMixBench; the other four were assembled for this study and aligned item by item onto it.”

[CodeMixTax README, “What it measures”](https://github.com/sthanika-ai/CodeMixTax#what-it-measures). This supports the script interpretation, but is not the requested PDF quotation. Safest PDF-only wording: “CodeMixBench includes a Hindi-English code-mixed GSM8K evaluation.”

## 3. Indi-RomCoM (`das-etal-2026-indiromcom`)

**Verdict: YES, it includes mathematical/numerical reasoning. Removing its math connection would be incorrect.** Exact Table 2 row:

> “Math Reasoning | GSM8K | Numerics + Explanation”

Section 3.1 identifies GSM8K as the mathematical-reasoning source; Appendix A.1 describes multistep grade-school arithmetic. Table 6 reports averages across seven tasks, so its aggregate degradation should not be described as a math-specific effect. [Full text, §3.1 and Tables 2/6](https://arxiv.org/html/2606.30790v1).

**Proposed one-sentence description:** “Indi-RomCoM evaluates seven tasks, including GSM8K mathematical reasoning, under three Romanized Indic-English code-mixing intensities across four Indic languages, reporting aggregate instruction-following degradation relative to English.”

This is more precise than grouping its aggregate findings under “math gaps”; it does not imply a controlled native-script versus monolingual Romanized-Hindi math comparison.

## 4. Sarvam-M (`sarvam-2025-sarvamm`)

**Verdict: supported, as an aggregate Indic benchmark result.** The cited May 23, 2025 technical blog defines the suffixes with the exact phrases **“Native script (denoted with \"-IN\" suffix)”** and **“Romanized script (denoted with \"-IN-R\" suffix)”** in its evaluation discussion. Its opening comparison table gives these exact Sarvam-M values:

| Benchmark label | Sarvam-M (24B) |
| --- | --- |
| GSM-8K-IN | 0.92 |
| GSM-8K-IN-R | 0.82 |

Thus the reported accuracy drops 10 percentage points, from 92% to 82%. Keep “Indic” rather than asserting a Hindi-only result; this comparison also does not establish a code-mixing effect. [Sarvam-M technical blog, comparison table and benchmark suffix definitions](https://www.sarvam.ai/blogs/sarvam-m).
