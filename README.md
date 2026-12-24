# Yanxi Pan · 潘彦茜

[![PyTorch contributor](https://img.shields.io/badge/PyTorch-Contributor-8250df?logo=github)](https://github.com/pytorch/pytorch/commit/62280d37c702b9f201a34209c67a0ad35a605798)
[![Google Highway contributor](https://img.shields.io/badge/Google_Highway-Contributor-8250df?logo=github)](https://github.com/google/highway/pulls?q=is%3Apr+is%3Amerged+author%3ALittlePyx)
[![xtensor contributor](https://img.shields.io/badge/xtensor-Contributor-8250df?logo=github)](https://github.com/xtensor-stack/xtensor/pulls?q=is%3Apr+is%3Amerged+author%3ALittlePyx)
[![xsimd contributor](https://img.shields.io/badge/xsimd-Contributor-8250df?logo=github)](https://github.com/xtensor-stack/xsimd/commit/475c80436d7ae8bee9026c9a22d5ca42d08bc3b8)
[![x86-simd-sort contributor](https://img.shields.io/badge/x86--simd--sort-Contributor-8250df?logo=github)](https://github.com/numpy/x86-simd-sort/commit/1dadd5d3e9730d9cfe428460794a76241968feb3)
[![NumPy pull requests](https://img.shields.io/badge/NumPy-Pull_requests-8250df?logo=github)](https://github.com/numpy/numpy/pulls?q=is%3Apr+author%3ALittlePyx)
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/LittlePyx/badge.svg)](https://hub.xerj.org/contributors/LittlePyx)

I contribute to **PyTorch, Google Highway, xtensor, x86-simd-sort, and xsimd**. I also build tools for finding papers, checking citations, and reading technical documents across languages.

I'm a master's student in optical engineering at the University of Electronic Science and Technology of China (UESTC), graduating in 2028. I received third prize in the inaugural Tianfu Cup Quantum Computing Challenge.

[Open-source contributions](#open-source-contributions) · [Selected projects](#selected-projects) · [Portfolio in English](https://littlepyx.github.io/about/en/) · [中文作品集](https://littlepyx.github.io/about/)

## Open-source contributions

| Upstream project | Changes I contributed |
| --- | --- |
| **[PyTorch](https://github.com/pytorch/pytorch)** · 106,281 stars | Fixed an AOT/Dynamo import cycle that could break `torch.compile`. Added support for the iterators used to copy an `OrderedDict`. [#204231](https://github.com/pytorch/pytorch/commit/62280d37c702b9f201a34209c67a0ad35a605798) · [#204199](https://github.com/pytorch/pytorch/commit/06365afc4fb969daa469facafd2dccc09c914dc2) |
| **[Google Highway](https://github.com/google/highway)** · 6,058 stars | Skipped redundant writes in selection and partial sorting. On 100,000 random finite doubles (AVX2), median time reductions were 10.6% for `VQSelect` (k = 50,000) and 12.0% for `VQPartialSort` (k = 128). [#3632](https://github.com/google/highway/pull/3632) Also fixed RVV and SVE table lookups and preserved signed zeros in VQSort. [#3569](https://github.com/google/highway/pull/3569) · [#3543](https://github.com/google/highway/pull/3543) · [#3544](https://github.com/google/highway/pull/3544) |
| **[xtensor](https://github.com/xtensor-stack/xtensor)** · 3,777 stars | Made `xt::flip(a + b)` work without evaluating the sum up front. Fixed unintended writes when flipping all axes and added support for stored `const` ranges in `xt::view`. [#2978](https://github.com/xtensor-stack/xtensor/pull/2978) · [#2977](https://github.com/xtensor-stack/xtensor/pull/2977) |
| **[x86-simd-sort](https://github.com/numpy/x86-simd-sort)** · 1,041 stars | Fixed a SIMD sorting network to preserve the signs of floating-point zeros. [#244](https://github.com/numpy/x86-simd-sort/pull/244) Benchmarked `partial_qsort` against `std::partial_sort` for the smallest 5 or 10 of 100,000 values. [#252](https://github.com/numpy/x86-simd-sort/pull/252) |
| **[xsimd](https://github.com/xtensor-stack/xsimd)** · 2,791 stars | Added 32-bit index support for gathering 64-bit integers. [#1457](https://github.com/xtensor-stack/xsimd/pull/1457) |

<details>
<summary>More upstream work and open NumPy proposals</summary>

- **PyTorch** — Removed an incidental module import during fake-kernel registration. [#204241](https://github.com/pytorch/pytorch/commit/60a770bf6fe42e287b72654522cc76303cb80728)
- **Google Highway** — Extended dynamic dispatch to functions with multiple template arguments. [#3548](https://github.com/google/highway/pull/3548)
- **NumPy** — Two open PRs address the stream returned by `MT19937.jumped()` and BLAS overhead for short contiguous `float64` inputs to `vecdot`. [#33331](https://github.com/numpy/numpy/pull/33331) · [#33354](https://github.com/numpy/numpy/pull/33354)

</details>

## Selected projects

### Pi Research · Paper discovery and screening

Pi Research turns a research question into a daily reading brief. Cloudflare Workers searches arXiv and OpenAlex, and D1 keeps the candidate papers and review progress. In the paper-comparison workflow, LangGraph.js coordinates drafting, checking quotations, and revising claims. A restart can resume from the last saved batch.

[Source code](https://github.com/LittlePyx/pi-research) · [Try the demo](https://pi-research-agent.qiudao-pika.chatgpt.site/demo) · [Walkthrough](https://littlepyx.github.io/about/en/#research)

![The Quantum Physics Experiments workspace recommends a paper and shows its experimental setup next to the reason to read it](./assets/pi-research-quantum-brief.webp)

The December 4 quantum physics brief pairs the reported key rates with a diagram of the optical setup. [Dziwulska et al., “Self-stabilized high-dimensional quantum key distribution on a metropolitan free-space link”](https://arxiv.org/abs/2602.22102)

<details>
<summary>Follow a paper from a library search to its experimental figure</summary>

Searching the same quantum research space for `atom arrays` brings up two papers. The expanded result explains why the experimental paper is worth reading.

![Two papers in an atom-array search, with the experimental paper’s reading rationale expanded](./assets/pi-research-quantum-library.webp)

The paper opens with its overview and the original figure showing the storage, entangling, and readout zones. [Bluvstein et al., Nature, Fig. 1](https://www.nature.com/articles/s41586-023-06927-3/figures/1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

![The paper’s reading view includes the neutral-atom processor diagram and a link to the publisher’s caption](./assets/pi-research-quantum-reading.webp)

</details>

### Pi Zaya · Literature retrieval and citation tracing

Pi Zaya answers questions across a local PDF library and takes the reader back to the page and paragraph behind a claim. FastAPI serves the queries, BM25 retrieves passages, and SQLite stores the library. XERJ Corpus Hub included the [implementation](https://github.com/LittlePyx/Pi_zaya/commit/3b1a43e485bab3c73b4dd3dd8b5fddff3d3955cc) that links Noise2Noise assumptions to their source passages. [XERJ listing](https://hub.xerj.org/contributors/LittlePyx)

[Source code · 102 stars](https://github.com/LittlePyx/Pi_zaya) · [Download for Windows](https://github.com/LittlePyx/Pi_zaya/releases) · [Walkthrough](https://littlepyx.github.io/about/en/#zaya)

![An open citation card identifies the ADMM reference, its DOI, and the section of SCINeRF that cites it](./assets/pi-zaya-citation.webp)

Did SCINeRF introduce the method, or cite earlier work? Opening reference R4 identifies the ADMM paper and the section where SCINeRF cites it.

### Pi Translator · Bilingual reading in Edge and Chrome

Pi Translator translates selected text in webpages, PDFs, and Overleaf. In the editor, readers can check a translation against the selected LaTeX while keeping citation keys and equations in view. Built with TypeScript, WXT, and Manifest V3.

**Edge** · 94 cumulative downloads, 64 weekly active users  
**Chrome** · 157 cumulative downloads

[Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/pi-translator/edfkcddhenkhdkedhnmcebmmfacabcjf) · [Chrome Web Store](https://chromewebstore.google.com/detail/pi-translator/kjmmpddgnleabbdnkbocmpknionejgfd) · [Source code](https://github.com/LittlePyx/Pi-translator) · [Walkthrough](https://littlepyx.github.io/about/en/#translator)

![Pi Translator in Overleaf with selected LaTeX, an edited Chinese translation, and the compiled neutrino paper](./assets/pi-translator-overleaf.webp)

The edited translation retains the citation key and oscillation formula from the selected paragraph. [Snowmass tau neutrino white paper, p. 15](https://arxiv.org/abs/2203.05591)

<details>
<summary>Search for a term across a PDF</summary>

A search for “Poisson” in the extension’s PDF reader returns passages on pages 1, 2, and 4. Selecting a result jumps to its page. [Anandh et al., FastVPINNs](https://doi.org/10.21105/joss.06764) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

![Pi Translator’s PDF reader showing the three page-level matches for Poisson in FastVPINNs](./assets/pi-translator-paper-search.webp)

</details>

*Repository stars as of December 24, 2026. Pi Translator metrics as of December 16, 2026.*
