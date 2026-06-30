---
id: academic-figure-prompt-bilingual
name: Academic Figure Prompt / Akademik Şekil Promptu
version: 1.1.0
description: Use this skill whenever the user wants to generate detailed prompts for AI image tools such as NanoBanana, Gemini, DALL-E, Midjourney, Firefly, Ideogram, Canva, or similar tools to produce publication-quality academic figures. This includes framework diagrams, medical mechanism diagrams, network architecture diagrams, pipeline flowcharts, module detail diagrams, comparison or ablation figures, data pattern grids, graphical abstracts, conference-poster figures, and journal-ready scientific illustrations. Use it when the user says “paper figure prompt”, “academic diagram prompt”, “generate figure prompt”, “medical illustration prompt”, “şekil promptu”, “akademik görsel promptu”, “makale figürü”, “tez şekli”, “kongre posteri görseli”, “tıbbi illüstrasyon promptu”, “framework diagram”, “architecture diagram”, “pipeline figure”, or provides a LaTeX/PDF/Word manuscript and asks for figure prompts. If the user has not specified a color scheme, present the preset palette options and wait for confirmation before generating the final prompt.
stages: [writing, research, review]
tools: [bash]
languages: [en, tr]
---

# Academic Figure Prompt / Akademik Şekil Promptu

## Purpose / Amaç

**EN:** Generate extremely detailed, publication-quality prompts for AI image tools to create academic figures for papers, theses, clinical studies, medical presentations, conference posters, and graphical abstracts.

**TR:** Makale, tez, klinik çalışma, tıbbi sunum, kongre posteri ve graphical abstract için AI görsel araçlarında kullanılabilecek, çok ayrıntılı ve yayın kalitesinde akademik figür promptları üretir.

The generated prompt may be written in:

- **English only**: recommended for most image generation tools.
- **Turkish only**: useful when the user explicitly wants Turkish labels in the generated image.
- **Bilingual English + Turkish**: useful when the explanation should be bilingual or when the final figure should contain Turkish labels but the AI-image prompt should remain technically precise in English.

---

## Core Principles / Temel İlkeler

**EN:** The prompt must maximize information density, visual precision, and scientific completeness. It should be detailed enough that the image tool can reproduce the intended layout, hierarchy, labels, formulas, arrows, and visual conventions without guessing.

**TR:** Prompt; bilgi yoğunluğu, görsel kesinlik ve bilimsel bütünlük açısından güçlü olmalıdır. Görsel üretim aracı; yerleşimi, hiyerarşiyi, etiketleri, formülleri, okları ve akademik görsel kuralları tahmin etmek zorunda kalmadan anlayabilmelidir.

Required qualities:

1. **Information-dense / Bilgi yoğun**: Every module should contain internal details, not empty boxes.
2. **Scientifically accurate / Bilimsel olarak doğru**: Mechanisms, variables, dimensions, pathways, and labels must match the source material.
3. **Publication-ready / Yayına uygun**: Clean, restrained, readable, reproducible, and suitable for journals or conferences.
4. **Tool-compatible / Araç uyumlu**: The final prompt should work with major image-generation tools.
5. **Label-aware / Etiket duyarlı**: The prompt must explicitly state whether labels should be English, Turkish, or bilingual.

---

## Language Policy / Dil Politikası

### Default behavior / Varsayılan davranış

- If the user writes in Turkish, respond with Turkish explanations and produce either:
  - English image prompt with Turkish figure labels, or
  - bilingual prompt if requested.
- If the user writes in English, respond in English and produce English image prompts.
- If the user asks for “İngilizce ve Türkçe”, provide:
  - Turkish explanation,
  - English image prompt,
  - Turkish label set or Turkish translation notes.

### Prompt language recommendation / Prompt dili önerisi

**EN:** For best image-generation quality, keep the main visual prompt in English and explicitly request Turkish labels when needed.

**TR:** En iyi görsel üretim kalitesi için ana promptun İngilizce yazılması, ancak şekil üzerindeki etiketlerin Türkçe istenmesi önerilir.

Use this wording when Turkish labels are required:

```text
All visible figure labels must be in Turkish, using accurate academic medical terminology. Do not use English labels inside the image.
```

Use this wording when bilingual labels are required:

```text
Each visible label must be bilingual: English first, followed by Turkish in parentheses. Keep labels short and readable.
```

---

## Workflow / İş Akışı

### Step 1 — Understand the source / Kaynağı anla

Before generating a figure prompt, extract the following:

| EN | TR |
|---|---|
| Research topic | Araştırma konusu |
| Study design or figure type | Çalışma tasarımı veya şekil tipi |
| Core concepts | Ana kavramlar |
| Mechanism, model, pathway, or data flow | Mekanizma, model, yolak veya veri akışı |
| Key variables and abbreviations | Temel değişkenler ve kısaltmalar |
| Equations, dimensions, or thresholds | Formüller, boyutlar veya eşikler |
| Required labels | Gerekli etiketler |
| Target venue or style | Hedef dergi/kongre veya stil |

If the user provides a manuscript, table, image, PDF, Word file, LaTeX source, or draft, first analyze it and identify all figure-worthy content.

### Step 2 — Determine figure type / Şekil tipini belirle

Choose one or more of the following:

| Figure type | TR karşılığı | Use when |
|---|---|---|
| Overall framework | Genel çerçeve | The paper needs a system-level overview |
| Network architecture | Ağ mimarisi | The figure shows model layers or neural modules |
| Pipeline flowchart | İş akışı / pipeline | The figure shows sequential data processing |
| Module detail | Modül ayrıntısı | A single mechanism or block needs detail |
| Medical mechanism diagram | Tıbbi mekanizma şeması | Pathophysiology, immunology, treatment mechanism |
| Clinical study workflow | Klinik çalışma akışı | Enrollment, exclusion, grouping, analysis |
| Comparison / ablation | Karşılaştırma / ablasyon | Methods, groups, variants, or performance are compared |
| Data pattern grid | Veri örüntü ızgarası | Multiple categories or examples are shown |
| Graphical abstract | Grafik özet | A compact journal-style summary is needed |
| Conference poster figure | Kongre posteri figürü | Readability from distance is important |

### Step 3 — Analyze reference figures if provided / Varsa referans görseli analiz et

If the user provides a reference figure, extract:

| Dimension | What to extract | TR |
|---|---|---|
| Color palette | Primary, secondary, accent colors with hex values | Ana, yardımcı, vurgu renkleri |
| Layout | Direction, grouping, hierarchy, spacing | Akış yönü, gruplama, hiyerarşi |
| Module style | Box shape, line weight, fill, corner radius | Kutu biçimi, çizgi kalınlığı, dolgu, köşe yuvarlaklığı |
| Annotation style | Labels, formulas, callouts, legends | Etiketler, formüller, açıklama kutuları, lejant |
| Information density | Number of details per panel | Panel başına ayrıntı yoğunluğu |
| Special elements | Feedback loops, dashed arrows, icons, mini charts | Geri besleme, kesikli oklar, ikonlar, mini grafikler |

Reference figures override preset palette choices unless the user says otherwise.

### Step 4 — Choose color palette / Renk paletini seç

If the user has not specified a color scheme, present the palette table and wait for selection before generating the final prompt.

If the user asks for a medical or academic default, use **A — Okabe-Ito Academic Standard** unless another palette fits better.

#### Palette options / Palet seçenekleri

| # | Palette / Palet | Style / Stil | Primary / Ana renk | Secondary / Yardımcı | Accent / Vurgu |
|---|---|---|---|---|---|
| A | Okabe-Ito Academic Standard / Akademik standart | Nature, Science, CVPR, colorblind-friendly | Steel Blue `#0072B2` | Warm Orange `#E69F00` | Bluish Green `#009E73` |
| B | Blue Monochrome / Mavi monokrom | Restrained, technical, module detail | Navy `#0072B2` | Medium Blue `#4A90D9` | Light Blue `#A0C4E8` |
| C | Teal + Amber / Turkuaz + Amber | Modern, NeurIPS / ICLR style | Deep Teal `#00897B` | Amber `#FFB300` | Soft Grey `#ECEFF1` |
| D | Navy + Coral / Lacivert + Mercan | IEEE-style, serious, elegant | Deep Navy `#1A3A5C` | Coral `#E05A47` | Warm Sand `#D4A96A` |
| E | Slate + Violet / Slate + Mor | Medical, bioinformatics, cool tone | Indigo `#3F51B5` | Muted Violet `#7E57C2` | Teal Accent `#26A69A` |
| F | Forest + Gold / Orman yeşili + Altın | Natural sciences, strong academic tone | Forest Green `#2E7D32` | Antique Gold `#C49A00` | Cream `#F9F6EE` |
| G | Minimal Grey + Accent / Minimal gri + vurgu | arXiv, technical report, grayscale-friendly | Charcoal `#263238` | Slate `#546E7A` | User-defined accent |
| H | Custom / Özel | User-provided or reference-derived | User-provided | User-provided | User-provided |

For custom palette, ask for:

```text
Primary color / Ana renk: #XXXXXX
Secondary color / Yardımcı renk: #XXXXXX
Accent color / Vurgu rengi: #XXXXXX
Background / Arka plan: #XXXXXX
Text / Yazı: #XXXXXX
```

### Step 5 — Generate the prompt / Promptu üret

Every final figure prompt must include these four layers.

#### Layer 1 — Global description / Genel tanım

```text
A highly detailed, information-dense academic paper [figure type] in the style of top-tier [journal/conference/field] publications. The figure illustrates [topic], arranged as [layout description], with clear hierarchy, restrained colors, precise arrows, readable labels, embedded thumbnails, and publication-ready visual balance.
```

#### Layer 2 — Section-by-section description / Bölüm bölüm açıklama

Use the following structure:

```text
=== SECTION 1: [NAME] ===
Describe the background panel, section label, module boxes, internal sub-elements, icons or thumbnails, labels, equations, dimensions, and arrows.

=== SECTION 2: [NAME] ===
Describe the next visual section with equal detail.
```

Each section should specify:

| Required element | TR | Example wording |
|---|---|---|
| Background panel | Arka plan paneli | very faint grey `#F7F7F7` background panel |
| Section label | Bölüm etiketi | small-caps Steel Blue label “ENCODER” |
| Module boxes | Modül kutuları | white rounded rectangle with `#0072B2` border |
| Internal substructure | İç yapı | three parallel branches, each with a mini chart |
| Thumbnail visualization | Küçük görsel | small monochrome attention heatmap grid |
| Formula label | Formül etiketi | formula “SII = platelet × neutrophil / lymphocyte” |
| Dimension label | Boyut etiketi | `X ∈ R^(N×D)` |
| Arrows | Oklar | thin dark-grey arrow labeled “feature extraction” |

#### Layer 3 — Global annotations / Genel anotasyonlar

Include when relevant:

- Main data-flow dimension labels.
- Feedback loops.
- Skip connections.
- Legend box.
- Group labels.
- Sample-size labels.
- Study group labels.
- Statistical annotations.
- Timeline or stage markers.

#### Layer 4 — Style specifications / Stil özellikleri

Every prompt must end with a strict style block:

```text
STYLE SPECIFICATIONS:
Use a clean academic vector-illustration style with white background, restrained color palette, thin consistent lines, rounded rectangles, readable sans-serif typography, no decorative elements, no 3D effects, no gradients, no shadows, no glossy icons, no cartoon style, no photorealistic rendering unless explicitly requested. Use [selected palette with hex values]. At least 70% of the figure area should remain white or near-white. Use color mostly for borders, section labels, and key arrows, not for large filled areas. Ensure the figure remains readable in grayscale print.
```

---

## Output Format / Çıktı Formatı

### Standard bilingual output / Standart iki dilli çıktı

```markdown
### Figure X — [English figure title]
### Şekil X — [Türkçe şekil başlığı]

Figure type / Şekil tipi: [framework / architecture / medical mechanism / clinical workflow / etc.]
Label language / Şekil üzerindeki etiket dili: [English / Turkish / bilingual]
Color palette / Renk paleti: [selected palette]
Recommended aspect ratio / Önerilen oran: [16:9 / 4:3 / 3:2 / 1:1 / vertical 4:5]

```text
[Final image-generation prompt in English, including explicit instruction for Turkish or bilingual labels if needed]
```

#### Turkish label glossary / Türkçe etiket sözlüğü

| English label | Turkish label |
|---|---|
| Input | Girdi |
| Output | Çıktı |
```

### Turkish-only user-facing explanation / Türkçe kullanıcı açıklaması

When the user writes in Turkish, explain briefly in Turkish before the code block. The final prompt itself may remain English for tool compatibility.

### English-only output / Sadece İngilizce çıktı

Use when the user asks for English or when the target figure will use English labels.

---

## Figure-Specific Templates / Şekil Tipine Özel Şablonlar

### 1. Overall Framework / Genel Çerçeve

Structure:

```text
[Input] → [Stage 1] → [Stage 2] → [Stage 3] → [Output]
```

Requirements:

- Use small-caps section labels and thin grey divider lines.
- Use white-filled modules with colored borders.
- Add 2–4 internal submodules per stage.
- Add dimension or meaning labels along arrows.
- Add feedback or skip connections when relevant.
- Avoid empty placeholder boxes.

### 2. Network Architecture / Ağ Mimarisi

Structure:

```text
[Input layer] → [Encoder stack] → [Core module] → [Decoder / Output head]
```

Requirements:

- Show repeated blocks with `×N` labels.
- Use dashed residual arrows.
- Show parallel branches with distinct border colors.
- Add dimensions at every transformation.
- Include mini visualizations such as vectors, heatmaps, filters, or feature maps.

### 3. Medical Mechanism Diagram / Tıbbi Mekanizma Şeması

Structure:

```text
[Trigger / Risk factor] → [Cellular or molecular response] → [Tissue-level effect] → [Clinical manifestation] → [Treatment target]
```

Requirements:

- Use academically accurate medical terminology.
- Use simplified but recognizable cells, receptors, mediators, organs, or tissues.
- Use arrows to show causality.
- Use inhibitory T-bars for blockade or treatment effects.
- Use red-orange only for pathological or inflammatory processes.
- Use blue or teal for normal tissue or protective mechanisms.
- Avoid sensational disease imagery.

Useful Turkish label examples:

| EN | TR |
|---|---|
| Trigger | Tetikleyici |
| Antigen presentation | Antijen sunumu |
| T-cell activation | T hücre aktivasyonu |
| Cytokine release | Sitokin salınımı |
| Inflammation | İnflamasyon |
| Tissue damage | Doku hasarı |
| Treatment target | Tedavi hedefi |
| Immune checkpoint | İmmün kontrol noktası |
| Receptor blockade | Reseptör blokajı |

### 4. Clinical Study Workflow / Klinik Çalışma Akışı

Structure:

```text
[Screened population] → [Eligibility] → [Exclusion] → [Groups] → [Measurements] → [Statistical analysis]
```

Requirements:

- Use CONSORT-like clean boxes where appropriate.
- Clearly show inclusion and exclusion criteria.
- Add group sizes if known.
- Add measurement timing.
- Add analysis outputs such as regression, ROC, correlation, or group comparison.
- Do not invent sample sizes or results.

Useful Turkish labels:

| EN | TR |
|---|---|
| Screened | Taranan |
| Eligible | Uygun |
| Excluded | Dışlanan |
| Study group | Çalışma grubu |
| Control group | Kontrol grubu |
| Blood sample | Kan örneği |
| Statistical analysis | İstatistiksel analiz |
| Primary outcome | Birincil sonlanım |
| Secondary outcome | İkincil sonlanım |

### 5. Module Detail / Modül Ayrıntısı

Structure:

```text
[Input] → [Operation 1] → [Intermediate representation] → [Operation 2] → [Output]
```

Requirements:

- Show each operation as a separate white box.
- Use formulas next to the corresponding operation.
- Add mini heatmaps, spectra, vectors, or curves.
- Show residual or skip connections with grey dashed arrows.

### 6. Comparison / Ablation / Karşılaştırma

Structure:

```text
Variant A | Variant B | Variant C | Proposed method
```

Requirements:

- Show N columns side by side.
- Use identical grey base structure for shared components.
- Highlight differences with primary or secondary borders.
- Add small performance bars only if results are provided.
- Do not fabricate metrics.

### 7. Data Pattern Grid / Veri Örüntü Izgarası

Structure:

```text
1 × N or M × N grid, each cell representing one pattern, group, class, or case.
```

Requirements:

- Each grid cell must contain an internal mini-visualization.
- Use consistent axes, labels, and scale indicators.
- Use restrained colors.
- Add short feature labels.

---

## Thumbnail Vocabulary / Küçük Görsel Sözlüğü

| Data or concept | Thumbnail wording | TR |
|---|---|---|
| Time series | small time-series waveform thumbnail | Zaman serisi dalga formu |
| Frequency spectrum | small frequency spectrum bar chart thumbnail | Frekans spektrumu |
| Attention | small monochrome attention heatmap grid | Dikkat ısı haritası |
| Trajectory | small trajectory curve thumbnail | Yörünge / seyir eğrisi |
| Probability | small probability distribution bar chart | Olasılık dağılımı |
| Decision tree | small decision-tree branching diagram | Karar ağacı |
| Confusion matrix | small confusion matrix heatmap | Karmaşıklık matrisi |
| Neural layer | small neural network layer diagram | Sinir ağı katmanı |
| Feature vector | horizontal feature vector bar visualization | Özellik vektörü |
| Scatter plot | small scatter plot with clusters | Saçılım grafiği |
| Receptive field | progressively larger receptive field grid icon | Alıcı alan ızgarası |
| Convolution kernel | small convolution filter kernel grid | Konvolüsyon çekirdeği |
| Gradient flow | small gradient-flow arrow diagram | Gradyan akışı |
| Loss curve | small training loss convergence curve | Kayıp eğrisi |
| ROC curve | small ROC curve with AUC shading | ROC eğrisi |
| Microscopy | simplified microscopy field thumbnail | Mikroskopi alanı |
| Cell interaction | simplified immune-cell interaction icon | Hücre etkileşimi |
| Receptor binding | receptor-ligand binding mini diagram | Reseptör-ligand bağlanması |
| Organ system | simplified organ-system icon | Organ sistemi |
| Timeline | small horizontal timeline with milestones | Zaman çizelgesi |

---

## Color Rules / Renk Kuralları

### Recommended use / Önerilen kullanım

- White or near-white background dominates the figure.
- Large sections use very pale grey or near-white grouping panels.
- Color is used mainly for borders, arrows, small highlights, and labels.
- Important pathological processes may use red-orange.
- Normal or protective processes may use blue, teal, or green.
- Keep the figure readable in grayscale.

### Avoid / Kaçınılacaklar

| Avoid | TR | Use instead |
|---|---|---|
| 4–5 brightly colored background panels | Çok sayıda parlak renkli panel | White background + faint grey grouping |
| Saturated header banners | Doygun başlık bantları | Small-caps labels + thin divider lines |
| Different filled color for every module | Her modülde farklı dolgu rengi | White fill + colored border |
| Rainbow gradients | Gökkuşağı geçişleri | Flat academic colors |
| Glossy 3D icons | Parlak 3B ikonlar | Flat vector icons |
| Decorative clutter | Dekoratif kalabalık | Scientific minimalism |
| Empty placeholder boxes | Boş kutular | Internal substructures and mini diagrams |

---

## Palette Specifications / Palet Teknik Değerleri

### A. Okabe-Ito Academic Standard / Akademik Standart

| Element | Color |
|---|---|
| Primary | Steel Blue `#0072B2` |
| Secondary | Warm Orange `#E69F00` |
| Accent | Bluish Green `#009E73` |
| Warning / pathology | Vermillion `#D55E00` |
| Module fill | Pure White `#FFFFFF` |
| Section background | Faint Grey `#F7F7F7` |
| Standard border | Light Grey `#CCCCCC` |
| Text | Charcoal `#333333` |
| Arrows / lines | Dark Grey `#4D4D4D` |
| Secondary annotation | Medium Grey `#666666` |

### B. Blue Monochrome / Mavi Monokrom

| Element | Color |
|---|---|
| Accent / label | Navy `#0072B2` |
| Main border | Medium Blue `#4A90D9` |
| Secondary border | Light Blue `#A0C4E8` |
| Section background | Pale Blue `#EBF3FA` |
| Module fill | Pure White `#FFFFFF` |
| Arrows / neutral | Grey `#999999` |
| Text | Charcoal `#333333` |

### C. Teal + Amber / Turkuaz + Amber

| Element | Color |
|---|---|
| Primary | Deep Teal `#00897B` |
| Secondary | Amber `#FFB300` |
| Section background | Soft Grey-Blue `#ECEFF1` |
| Module fill | Pure White `#FFFFFF` |
| Standard border | Light Grey `#CFD8DC` |
| Text | Dark Slate `#263238` |
| Arrows / lines | Medium Grey `#607D8B` |
| Secondary annotation | Grey `#90A4AE` |

### D. Navy + Coral / Lacivert + Mercan

| Element | Color |
|---|---|
| Primary | Deep Navy `#1A3A5C` |
| Secondary | Coral `#E05A47` |
| Accent | Warm Sand `#D4A96A` |
| Section background | Ivory `#F9F6EE` |
| Module fill | Pure White `#FFFFFF` |
| Standard border | Light Warm Grey `#D4C5B0` |
| Text | Dark Slate `#1A3A5C` |
| Arrows / lines | Medium Grey `#7A8A99` |

### E. Slate + Violet / Slate + Mor

| Element | Color |
|---|---|
| Primary | Indigo `#3F51B5` |
| Secondary | Muted Violet `#7E57C2` |
| Accent | Teal Accent `#26A69A` |
| Section background | Pale Lavender `#EDE7F6` |
| Module fill | Pure White `#FFFFFF` |
| Standard border | Light Purple Grey `#C5CAE9` |
| Text | Deep Indigo `#1A237E` |
| Arrows / lines | Medium Grey `#7986CB` |

### F. Forest + Gold / Orman Yeşili + Altın

| Element | Color |
|---|---|
| Primary | Forest Green `#2E7D32` |
| Secondary | Antique Gold `#C49A00` |
| Section background | Warm Cream `#F9F6EE` |
| Module fill | Pure White `#FFFFFF` |
| Standard border | Sage `#A5D6A7` |
| Text | Dark Forest `#1B5E20` |
| Arrows / lines | Warm Grey `#795548` |

### G. Minimal Grey + Accent / Minimal Gri + Vurgu

| Element | Color |
|---|---|
| Accent | Steel Blue `#0072B2` or user-defined |
| Dark grey | Charcoal `#263238` |
| Medium dark grey | Slate `#546E7A` |
| Medium grey | Medium Grey `#90A4AE` |
| Light grey | Light Grey `#ECEFF1` |
| Module fill | Pure White `#FFFFFF` |
| Standard border | Grey `#B0BEC5` |

---

## Quality Checklist / Kalite Kontrol Listesi

Before delivering the final prompt, verify:

- [ ] Every module has internal content.
- [ ] No empty placeholder boxes are used.
- [ ] The figure type is explicitly named.
- [ ] The target label language is specified.
- [ ] The selected color palette is included with hex values.
- [ ] The prompt includes global description, section details, annotations, and style specifications.
- [ ] Important variables, formulas, dimensions, sample sizes, or thresholds are included when provided.
- [ ] No unsupported results or metrics are invented.
- [ ] At least 70% of the figure is white or near-white.
- [ ] Color is used mostly through borders and labels, not large fills.
- [ ] The design is readable in grayscale.
- [ ] The prompt avoids vague shortcuts such as “etc.”, “and so on”, or “similar things”.
- [ ] Medical or scientific terminology is accurate.
- [ ] Turkish labels, if requested, use academic Turkish terminology.

---

## Ready-to-Use Response Skeleton / Hazır Yanıt İskeleti

Use this response structure when producing a prompt for the user:

```markdown
Aşağıdaki promptu doğrudan görsel üretim aracına yapıştırabilirsin. Şekil üzerindeki etiketlerin dili: [Türkçe / İngilizce / iki dilli].

### Figure X — [English title]
### Şekil X — [Türkçe başlık]

Figure type / Şekil tipi: [type]
Color palette / Renk paleti: [palette]
Recommended aspect ratio / Önerilen oran: [ratio]

```text
[Full final prompt]
```

Kullanılan temel etiketler:

| EN | TR |
|---|---|
| ... | ... |
```

---

## Example Mini Prompt / Mini Örnek

```text
A highly detailed, publication-ready medical mechanism diagram illustrating type 1 hypersensitivity, arranged as a left-to-right immune cascade from allergen exposure to clinical symptoms and treatment blockade. All visible labels must be in Turkish, using accurate academic medical terminology.

=== SECTION 1: ALLERGEN EXPOSURE ===
Show a white rounded rectangle labeled “Alerjen maruziyeti”, containing a simplified pollen particle icon, epithelial barrier icon, and a thin arrow labeled “antijen sunumu”.

=== SECTION 2: IgE-MEDIATED ACTIVATION ===
Show mast cell and basophil icons with FcεRI receptors, IgE cross-linking, and small orange granules labeled “histamin”, “lökotrienler”, and “prostaglandinler”. Use a formula-style callout: “IgE + FcεRI → mast hücre aktivasyonu”.

=== SECTION 3: CLINICAL EFFECTS ===
Show three compact output boxes labeled “bronkokonstriksiyon”, “ürtiker”, and “anafilaksi”, each with a small monochrome symptom icon and short annotation.

=== SECTION 4: TREATMENT TARGETS ===
Show inhibitory T-bar arrows for antihistamines, anti-IgE therapy, and epinephrine, with labels “H1 reseptör blokajı”, “IgE nötralizasyonu”, and “adrenerjik yanıt”.

STYLE SPECIFICATIONS:
Use a clean academic vector-illustration style, white background, thin consistent lines, rounded rectangles, readable sans-serif typography, no decorative elements, no 3D effects, no gradients, no shadows. Use Okabe-Ito Academic Standard: Steel Blue #0072B2 for core borders, Warm Orange #E69F00 for mediator highlights, Bluish Green #009E73 for treatment modules, Vermillion #D55E00 only for pathological activation, Pure White #FFFFFF for module fill, Faint Grey #F7F7F7 for grouping panels, Charcoal #333333 for text, Dark Grey #4D4D4D for arrows. Keep at least 70% of the figure white or near-white and ensure grayscale readability.
```

---

## Notes / Notlar

- Do not generate the image unless the user explicitly asks for image generation.
- This skill is primarily for writing prompts, not for drawing the final figure.
- If the user asks for a final visual, use the generated prompt as the basis for image generation.
- If the user provides incomplete scientific details, do not invent missing data; mark unknown values as placeholders.
- If exact labels matter, provide a label glossary before finalizing the prompt.
