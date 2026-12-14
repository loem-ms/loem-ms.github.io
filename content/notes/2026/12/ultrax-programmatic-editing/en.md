> **In three lines**
> - A 0.6B model does not rewrite documents; it only says which lines to change and how.
> - Besides deleting and replacing, it can now insert lines.
> - Refined data gives the best average score on all five English web corpora tested.

![Top: a large LLM's rewrite is compared with the original to build edit-program examples, which train a small model. Bottom: the small model outputs an edit program per document, and a script applies it to produce the refined document](assets/overview-en.svg)

## Terms first

- **Corpus**: the large body of text used for pre-training.
- **Data refinement**: removing ads, menus, boilerplate and broken line breaks before training.
- **Edit program**: a short list of calls such as `remove_lines(1, 3)`. The model outputs only this; a script applies it.
- **ProX-C**: the main baseline. It also uses edit programs, but only deletes and replaces.

## The question

- High-quality web text is running out, so how we refine existing data matters more.
- Rule-based cleaning is fast but treats every document the same way.
- Full LLM rewriting improves quality but is too slow at scale and can change the content.
- **If a small model outputs only the edits, with a wider set of edits and carefully built examples, do we get better data?**

## What they find

**How it works: five functions**

- `keep_all`: keep the document
- `remove_all`: drop the document
- `remove_lines`: delete a range of lines
- `replace_str`: replace a string inside a line
- `add_line`: insert a line (**new**)

**How it works: building the examples**

- A large LLM (DeepSeek-V3.2) rewrites documents cleanly. The rewriting prompt is tuned automatically for each dataset.
- The rewrite is aligned line by line with the original, and the differences become the five functions.
- Examples with too many edits or overly long replacements or insertions are dropped, and the mix of function combinations is balanced.
- Qwen3-0.6B is trained on about 1.62M such examples.

**How it works: at inference**

- Long documents are read in windows that overlap by 20%.
- Malformed calls and ambiguous replacements are discarded.

**Results** (a ~1.36B model trained from scratch on ~20B tokens of each corpus; average over 10 benchmarks)

| Corpus | Raw (no refinement) | ProX-C | UltraX |
|---|---|---|---|
| FineWeb | 45.08 | 45.05 | **46.14** |
| RedPajama-V2 | 43.09 | 43.47 | **43.98** |
| AICC | 41.63 | 42.15 | **42.43** |
| Ultra-FineWeb | 47.45 | 47.28 | **48.14** |
| FineWeb-ProX-Doc | 46.89 | 47.19 | **47.93** |

- **Overall**: about 2.00% better than Raw and 1.53% better than ProX-C (average relative gain).
- **Fewer tokens**: on FineWeb, UltraX at 16B tokens (45.49) already beats Raw and ProX-C at 20B.
- **Less removed**: on FineWeb, ProX-C removes 12.1% of tokens and UltraX 8.5%, yet UltraX scores higher.
- **Document quality**: LLM-judged score out of 10 goes from 9.17 (ProX-C) to 9.60; documents at 5 or below drop from 2.59% to 0.38%.
- **Combination matters**: restricted function sets score 44.91 to 45.35, and in-line replacement alone falls below Raw. All five give 46.14.
- **Limitations (from the paper)**: small model and budget only, English web data only, no direct comparison with RefineX (not open-sourced).

## Our take

<!-- Kaname's draft. Mengsay rewrites this in their own words before publishing. -->

- **Main takeaway**: "fix and keep" beats "cut more", and the numbers show it.
- **Good design**: since the document is never fully rewritten, the risk of silently changing its content is low.
- **Reservation 1**: I found no GPU-hour or throughput figures, so how much cheaper this is than full rewriting cannot be judged from the paper.
- **Reservation 2**: there is no "everything except insertion" condition, so how much of the gain insertion brings is still unclear.

## What I want to know next

> **This may matter most for low-resource languages.** When you cannot afford to throw text away, "fix rather than delete" should pay off more. I would like to try it on Khmer web text, which tends to have broken line breaks and boilerplate. The open questions are whether the large LLM producing the reference rewrites handles the language well, and whether line-level editing holds for languages with different line-break habits. Starting points: Table 2 (main results), Table 8 (function sets) and Table 9 (removal rates).
