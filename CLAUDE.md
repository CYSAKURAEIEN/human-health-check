# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A Chinese-language Markdown handbook (《人类紧急求生与健康指南》) covering first aid and family health (including long-term illness, common infectious diseases (recognition, isolation and prevention only), end-of-life care and running a community clinic), disaster response (including a volunteer fire team, the history of major natural disasters in China and the world up to 2000, and living through outages in cities and high-rise homes), wilderness survival, farming/husbandry (including seed saving, woodland/firewood management, irrigation and drainage, beekeeping and mushroom growing, fibre crops and silkworms, minor grains and oil crops, grazing and pasture, dogs and cats), metallurgy, improvised pharmaceuticals, and everyday living skills (food preservation, nutrition, sanitation, soap, long-term housing, lighting and energy, textiles and tanning, household electrical safety, woodworking and tool maintenance, water supply, pottery/glass/papermaking, teaching and knowledge preservation, record-keeping and community organisation, grain and oil processing, salt making, lime and building materials, rope, knots and basketry, ice houses, vehicles/boats/roads, mosquito and rodent control, brewing/sugar/condiments, community safety and dispute resolution, cooking/dough/dairy, tailoring and shoemaking, glue/paint/dyes and recycling plastics and rubber), and a reference of foundational mathematics, physics, chemistry, biology, medicine and logic for rebuilding technology, plus a more advanced part on engineering, a technology-rebuilding roadmap and the history of philosophy and political institutions a chapter on organisation and management, one on printing and optics, an outline of world and Chinese history and geography, one on the foundations of economics, and one on landforms and hydrology (reading a site, catchments, floods), a part on identifying and collecting Chinese medicinal herbs (`10-中药材识别与采集`), and a part on rebuilding the two industrial revolutions from scratch (`11-工业革命重建`: water power, machine tools, coal, iron and steel, steam engines and boilers, basic chemical industry, batteries, generators and small grids, internal combustion engines and petroleum, radio and vacuum tubes, clocks and timekeeping, industrial organisation). Almost all work is writing and editing Markdown that renders on GitHub. Scripts live in `tools/`:

- `tools/check_docs.py` is the checker: broken links and `#anchors` (GitHub slug rules), unbalanced code fences, links inside code fences, Chinese unit names or missing spaces after numbers (see Units), a stale herb index, and a stale figure index. Run `python3 tools/check_docs.py` before every commit; `.github/workflows/check.yml` runs it on every PR and fails on any problem.

- `tools/build_herb_index.py` regenerates `docs/10-中药材识别与采集/10-药名索引.md` from part 10's `### N.N 药名` headings and `- **正名(别名)**:` lines (needs `pypinyin`). Never hand-edit the index; rerun the script after adding, removing or renaming herbs or aliases in part 10, then run `tools/build_herb_index_en.py` to regenerate the English index from it (entry names come from the English `### N.N Pinyin (English)` headings).
- `tools/build_figure_index.py` regenerates the `🖼️ 示意图目录` section of the root `README.md` (between its two HTML comment markers) from every `![…](../images/x.svg)` embed in the chapters, using each SVG's `<title>` as the name and the nearest preceding heading as the link target. Never hand-edit that section; rerun the script after adding or removing a diagram, or renaming the heading it sits under.
- `tools/build_offline.py` merges every Markdown file into one offline HTML (needs `pandoc`); `tools/build_pdf.py` prints that HTML to PDF with Playwright. Both stamp a version (`YYYY.MM.DD-<commit>`, plus repo URL, source commit and build time) visibly (a 版本信息 page up front, a footer on every PDF page) and invisibly (white 1px text, HTML meta tags, PDF document properties) so a copy can later be traced to its source. `.github/workflows/offline.yml` runs both on each push to `main` and uploads the results to the `offline-latest` release. Output goes to `dist/` (git-ignored).

Write all content in Simplified Chinese, matching the existing tone.

## Structure

- `README.md` — top-level entry point: table of contents for the eleven parts, a quick-lookup table (`快速索引`) of deep links into chapters, recommended reading order, disclaimer, and emergency phone numbers.
- `docs/NN-<主题>/` — one directory per part (`01-日常疾病和伤害` … `11-工业革命重建`). Each contains a `README.md` that indexes its chapters, plus chapter files named `NN-<标题>.md`. Some parts start at `00-基础…` for foundational material; others start at `01-`.
- Part 01's display name is 《急救与家庭健康》; its directory keeps the original name `01-日常疾病和伤害` so existing links don't break. Use the display name in link text and headings, the directory name only in paths.

Adding or renaming a chapter means updating three places: the chapter file itself, its part's `README.md`, and the part's bullet list in the root `README.md` (and the quick-lookup table if relevant).

Parts 01 and 03 group their chapters into themed subsections (01: 急救 / 常见病与长期健康 / 特殊人群; 03: 基础 / 户外安全 / 极端环境 / 长期生存), both in the part `README.md` and in the root `README.md`. File numbers follow the order chapters were written, not these groups, so place a new chapter under the right group in both places. The part 03 README is an index plus short summaries; put substantive content in chapters rather than duplicating it there.

## Keeping READMEs in sync with content

The READMEs do more than index files — they summarize what each chapter teaches, assign difficulty/risk ratings, and lay out learning paths. So **changing a chapter's conclusions silently invalidates its READMEs**, and the result is worse than a stale description: the entry point tells readers to do something the chapter now says not to.

After changing what a chapter concludes or recommends, grep both the root `README.md` and the part's `README.md` for the topic and reconcile:

- Chapter descriptions and bullet lists (e.g. a bullet promising "阿司匹林的制备" after the chapter established it can't be made).
- `学习路线` / `推荐阅读顺序` steps (e.g. a learning path still budgeting "1-3个月" for a procedure that was deleted).
- `难度`/`风险`/成功率 ratings and tables, which are easy to leave pointing at content that no longer dominates the chapter.
- The `最后更新时间` line at the bottom of the root `README.md` and `docs/06-制药技术/README.md`.

## Facts are duplicated across files

The same number or instruction often appears in several places, and the copies drift apart. Examples: rewarming water temperature in both `02-外伤处理.md` and `04-雪地极地求生.md`; the lightning crouch in both `02-气象灾害.md` and `05-山地求生.md`; burn-ointment advice in two part READMEs; emergency phone numbers in the root `README.md`, `docs/01-.../README.md` and `docs/02-.../README.md`; fever thresholds in a chapter and its README.

When changing a specific value or a short piece of advice, grep the whole repo for that value (not just the topic) and update every copy, or the handbook will contradict itself.

## Units

Numeric values use SI unit symbols with a space between number and symbol (`1.5 m`, `500 g`, `220 V`, `kWh`, `mL`), not Chinese unit names. Exceptions: time in running prose stays Chinese (`冲洗15分钟`, `等待3天`) but uses symbols inside formulas, data and compound units (`m/s`, `km/h`); `°C` and `%` attach without a space. 市制/英制 units (斤, 亩, 里, 英寸, 磅…) are converted to SI (per-亩 rates become per-ha, ×15); they appear only in the conversion tables in `08-基础科学知识/00-度量衡与科学方法.md` and the historical-units section of `08-基础科学知识/09-计量基准的重建.md`. Angles use `°`, liquor strength uses `%vol`. The symbol glossary is the `📏 单位符号说明` section of the root `README.md` — add any new symbol there (its last column links to how each unit is reconstructed in `09-计量基准的重建.md`).

## Linking conventions

- Links use relative paths with the literal Chinese file/directory names (e.g. `../04-动植物培育/04-药用植物.md`).
- Anchor links rely on GitHub's heading slugs, so the fragment must match the full heading text exactly (e.g. `## 烫伤与烧伤` → `#烫伤与烧伤`). When renaming a heading, grep for links targeting it.

## Diagrams

Diagrams are hand-written SVG line drawings in `docs/images/` (lowercase English file names), embedded after the relevant text and outside code fences as `![中文说明](../images/xxx.svg)` plus an italic `*图: …*` caption. Each SVG starts with a white background `<rect>` (for GitHub dark mode) and a `<title>`, uses Chinese labels, and contains no scripts or external references (`tools/check_docs.py` enforces this; `tools/build_offline.py` inlines the images). Every label and number in a diagram must match the chapter text — when the text changes, update the diagram too. After adding or removing a diagram, run `tools/build_figure_index.py`. In the PDF, print CSS shrinks a diagram taller than a page to fit one page, so keep labels at 12 px or larger in tall diagrams. Render to PNG with headless Chromium and look at it before committing.

## Chapter style

The style differs by when a part was written; follow the conventions of the part you are editing:

- Parts 01–02 (and `03-野外生存/00-基础生存技能.md`) open with a `## 目录` of in-page anchor links and use numbered step lists under `##`/`###` headings.
- Parts 05–06 (and parts 08–11) open with a `>` tagline and a prominent `⚠️` warning section, use numbered `## 一、…` / `### 1.1 …` headings, fenced code blocks for step-by-step procedures, checklists (`- [ ]`), difficulty/risk tables with ⭐/☠️ ratings, and end with a `## 相关章节` section of ⏮️/⏭️/🔗 cross-links followed by a bolded closing line.
- Safety framing is a deliberate part of the content: medical chapters direct readers to professional care, and the pharmaceutical/metallurgy parts stress that procedures are for civilization-collapse scenarios only. Preserve these warnings when editing, and keep dangerous-procedure content at the educational level of the existing chapters.

## English edition

`en/` is an English translation that mirrors the Chinese files one to one; `en/paths.tsv` maps every Chinese path to its English path (English diagrams are `en/images/<same name>.svg`). Every Chinese file and diagram has an English version.

- An English file must have exactly the same headings as its Chinese original (same number, levels and order); `tools/check_docs.py` enforces this so that anchors can be mapped by position.
- When adding a new chapter, its English version may at first link to Chinese originals with Chinese anchors; after translating, run `tools/en_links.py`: it rewrites those links (and their anchors) to the English file; `check_docs.py` fails while any such link is left.
- When changing a Chinese chapter that already has an English version, make the same change in English (and in the English diagram), or note it for the next translation batch. Content, numbers and safety warnings must stay identical; China-specific facts (phone numbers, regulations) are kept as written, with one note in `en/README.md`.
- Style: plain imperative British English; drug INNs (paracetamol, adrenaline); Chinese herbs as Pinyin + Latin binomial + English common name; same SI unit rules as the Chinese text.

## Contributing workflow

Per the README: feature branch → commit (commit messages are written in Chinese, e.g. `添加某某内容`) → pull request.
