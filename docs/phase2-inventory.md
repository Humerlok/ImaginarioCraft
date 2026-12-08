# Inventário da Fase 2 — Capacidades Comuns

Este documento consolida o levantamento inicial previsto na **Fase 2** de [PLAN.md](../PLAN.md) e [HANDSOFF.md](../HANDSOFF.md), comparando **PhotoCraft** (`../photocraft`) e **VectorCraft** (`../vectorcraft`) antes de qualquer movimentação de código para o workspace `ImaginarioCraft`.

> **Diretriz de migração:** capacidades classificadas como **Comum e equivalente** ou **Mesma função com comportamentos divergentes** entram no núcleo compartilhado (criando implementação comum nova em `ImaginarioCraft` quando houver divergência, sem copiar automaticamente um dos produtos). Capacidades exclusivas permanecem como extensões ou adaptadores de cada modo (**Foto** / **Vetor**).

---

## 1. Fundação Técnica e Alinhamento de Dependências

| Aspecto | Imaginário Craft | PhotoCraft | VectorCraft | Observação / Ação |
| :--- | :--- | :--- | :--- | :--- |
| **Toolchain Rust** | `1.100.0` (`rust-toolchain.toml`) | `1.100.0` (`rust-toolchain.toml`) | `1.100.0` (`rust-toolchain.toml`) | Já alinhados; ambos usam edição `2024`. |
| **Lints (`Cargo.toml`)** | `unsafe_code = "forbid"`, clippy nega `unwrap_used`, `expect_used`, `panic`, `todo`, `unimplemented`, `unreachable` | `unsafe_code = "forbid"`, clippy nega `cognitive_complexity`, `too_many_arguments`, `wildcard_imports` (`todo = "warn"`) | `unsafe_code = "deny"`, clippy nega `unwrap_used`, `expect_used`, `panic`, `todo`, `unimplemented`, `unreachable` | Manter `forbid(unsafe_code)` e regras estritas no workspace novo (`clippy.toml` libera `unwrap`/`expect`/`panic` em testes). |
| **Formatação** | `rustfmt.toml` (`max_width = 160`) | `rustfmt.toml` | `rustfmt.toml` | Seguir `max_width = 160` no workspace `ImaginarioCraft`. |
| **`craft-libs` rev** | — | `5a1966b61206ab083157d44650c0d719176a3dde` | `d133aa765b2092bca1322314fac24a002dcdb219` | **Divergência crítica:** alinhar revisão única de `craft-libs` antes de compartilhar crates. |
| **`egui` / `eframe`** | — | `0.37.0` (`storytold/egui.git` rev `6efc317...`) | `0.37.0` (`storytold/egui.git` rev `6efc317...`) | Já alinhados no mesmo fork e revisão. |
| **`winit` / `wgpu`** | — | `winit` rev `3fd7ae6...` / `wgpu 30.0.1` | `winit` rev `3fd7ae6...` / `wgpu 30.0.1` | Já alinhados. |
| **Crates compartilhados no lockfile** | — | `kurbo` (`0.13.1` / `0.11.3`), `skrifa` (`0.47.0` / `0.44.0` / `0.42.1`), `harfrust` (`0.13.3` / `0.12.0`), `vello_cpu` (`0.2.0` / `0.0.8`) | `kurbo` (`0.13.1` / `0.11.3`), `skrifa` (`0.47.0` / `0.44.0` / `0.42.1`), `harfrust` (`0.13.3` / `0.12.0`), `vello_cpu` (`0.2.0`) | Unificar versões diretas e transitivas ao convergir `craft-libs`. |

---

## 2. Área Prioritária: Cor

### Onde vive
- **PhotoCraft:** `crates/color` (`photocraft-color`), `crates/ui-egui` (`panels/color.rs`, `panels/color_panel_ui.rs`, `panels/swatches_ui.rs`, `panels/color_hud.rs`, `state/color_panel.rs`, `dialogs/color_picker_ui.rs`, `canvas/eyedropper_tool.rs`, `tools/eyedropper_ui.rs`).
- **VectorCraft:** `crates/color` (`vectorcraft-color`), `crates/ui-egui` (`panels/color.rs`, `panels/color_wheel.rs`, `panels/color_guide.rs`, `panels/swatches.rs`, `dialogs/color_picker.rs`, `dialogs/eyedropper.rs`, `dialogs/recolor.rs`, `dialogs/spot_colors.rs`).

### Comparação técnica

| Subcapacidade | PhotoCraft | VectorCraft | Classificação |
| :--- | :--- | :--- | :--- |
| **Modelos de cor** | Foco em armazenamento de pixels (`SampleType`: `U8`, `U16`, `F32`; `ColorMode`: `Bitmap`, `Grayscale`, `Indexed`, `Rgb`, `Cmyk`, `Lab`, `Multichannel`, `Duotone`; `PixelFormat`). | Foco em cor de autoria por objeto (`enum Color { Rgb, Cmyk, Gray, Lab }` em `f32`, preservando o modelo escolhido para evitar drift), `Paint`, `Gradient` (incl. `Freeform`), `oklab`, `css`. | **Mesma função com comportamentos divergentes** (núcleo comum de modelos básicos + adaptadores raster/vetor). |
| **Gerenciamento ICC (`craft-cms`)** | `convert::CmykSpace` usando `craft-cms` (`Builtin::CoatedCmyk` ↔ `Builtin::Srgb`, relative colorimetric + BPC) com cache thread-local `ACTIVE_CMYK`. | `cms.rs` usando `craft-cms` + `moxcms` (`0.8`): 4 espaços RGB (`sRGB`, `Wide Gamut RGB`, `Display P3`, `ProPhoto RGB`), 4 espaços CMYK (`Generic`, `FOGRA51`, `FOGRA52`, `Device CMYK`), 4 intents ICC, aviso de gamut (`ΔE2000 > 2.0`), soft-proof e simulação de daltonismo. | **Mesma função com comportamentos divergentes** (unificar API de perfis/intents em contrato comum). |
| **Seletor e Painel de Cor** | Baseado em `craft::color_ui::ui` (`ColorPanel`, `ColorPickerDialog`), alvo Foreground/Background; força modo Grayscale quando um canal alpha está selecionado (`ColorPanelState`). | Baseado em `craft::color_ui::ui` (`ColorPanelLayout::FillStroke`), além de `ColorWheel` próprio (anel HSB/Box, sliders OKLCH/HSL, contraste WCAG, gamut warning, color vision preview, cores do documento). | **Mesma função com comportamentos divergentes** (seletor e painel comuns com extensões por modo). |
| **Amostras / Paletas** | `SwatchesPanel` (`craft::color_ui`), import/export `.aco`, `.act`, `.ase`. | `SwatchLibrary` + `palette_io.rs` (`craft_cms::palette`): `.vcswatches` (JSON lossless), `.gpl`, `.ase`, `.acb` (leitura), `.css` (escrita); suporta cores globais, spot e gradientes. | **Comum e equivalente** (base `.ase`/`.gpl` e UI de pastas/amostras) + extensões (`.aco`/`.act` em Foto; `.vcswatches`/`.acb`/spot em Vetor). |
| **Conta-gotas** | `craft::color_ui::ui::EyedropperTool`: amostra pixel para Foreground/Background, suporta Color Samplers persistidos (`Shift+click`) e HUD de cor. | `Eyedropper` + `dialogs/eyedropper.rs`: sample size (`1x1`, `3x3`, `5x5`) + árvore `Picks Up / Applies` (aparência, fill, stroke, overprint, character, paragraph). | **Mesma função com comportamentos divergentes** (amostragem base comum + extensão de atributos em Vetor e samplers em Foto). |
| **Formatos e Estado** | `.pcraft`, PSD, formatos raster; preferências de painel em `ColorPanelState`. | `.vectorcraft`, PDF, SVG, EPS/AI, `.vcswatches`; preferências de modo/roda/gamut persistidas. | Adaptadores preservam serialização e estado salvo de ambos. |

---

## 3. Área Prioritária: Texto

### Onde vive
- **PhotoCraft:** `crates/text` (`photocraft-text`), `crates/doc` (`TextLayer`), `crates/engine-vector`, `crates/ui-egui` (`text.rs`, `panels/type_panels_ui.rs`, `tools/type_tool.rs`, `state/text_edit.rs`).
- **VectorCraft:** `crates/text` (`vectorcraft-text`), `crates/doc` (`TextObject`), `crates/render`, `crates/pdf`, `crates/svg`, `crates/ui-egui` (`panels/character.rs`, `panels/paragraph.rs`, `panels/glyphs.rs`, `panels/opentype.rs`, `panels/text_styles.rs`, `find_font.rs`, `font_menu.rs`, `type_editing.rs`).

### Comparação técnica

| Subcapacidade | PhotoCraft | VectorCraft | Classificação |
| :--- | :--- | :--- | :--- |
| **Catálogo e Descoberta de Fontes** | `FontDb` com fontes bundled (`Inter`, `JetBrains Mono`), `craft-font-catalog` (feature `system` no nativo), `craft-font-manager`, `craft_fonts` (`CRAFT_FONTS_DIR`), lookup por nome PostScript. | `FontDb::global` com `craft` (`font-catalog-system`), `craft-font-store`, `craft-fonts-build`, fontes bundled OFL (feature `bundled-fonts`), fallback chains, suporte a fontes variáveis (`skrifa`). | **Comum e equivalente** (serviço unificado de catálogo/descoberta/fallback de fontes). |
| **Shaping e Layout** | `parley` (`0.11`, com `complex-scripts` no nativo) + `skrifa` (`0.47`); texto em ponto e caixa (parágrafo), regras de leading/indentação estilo Photoshop. | Shaping próprio sobre `harfrust` + `skrifa` + `unicode-bidi` + `icu_segmenter` + `unicode-segmentation` + `craft-proof` (hifenização); suporta Point, Area (linhas/colunas/flow), OnPath, texto vertical, `ruby`, `warichu`, `kashida`. | **Mesma função com comportamentos divergentes** (contrato comum para texto básico/edição/hit-test; layout avançado vetorial fica extensível). |
| **Glifos Coloridos e Especiais** | `color_glyphs.rs` integrado ao pipeline de rasterização. | `colr.rs` (usa `vello_cpu`), `svg_glyph.rs`, `bitmap.rs`. | **Mesma função com comportamentos divergentes** (serviço comum de resolução de glifos + adaptador de saída). |
| **Saída (Renderização vs Contornos)** | Rasterização anti-aliased em `photocraft_raster::Surface` (`render.rs`, `raster.rs`), suportando qualquer `PixelFormat`. | Extração de contornos `kurbo::BezPath`, rendering via `vello_cpu`, e subsetting/incorporação para PDF/SVG via `subsetter` + `write-fonts`. | **Específica de Foto** (saída em pixels/Surface) e **Específica de Vetor** (contornos e subsetting PDF/SVG). |
| **Formatos e Persistência** | `.pcraft` e `TySh`/`EngineData` de PSD (`craft-psd`), `warp` raster. | `.vectorcraft`, SVG (`@font-face`), PDF (fontes incorporadas), `retype`, estilos de texto. | Adaptadores preservam `TextLayer` (Foto) e `TextObject` (Vetor). |

---

## 4. Área Prioritária: Vetor

### Onde vive
- **PhotoCraft:** `crates/geom` (`photocraft-geom`), `crates/doc` (`vector.rs`: `Subpath`, `Path`, `VectorMask`, `ShapeLayer`), `crates/vector` (`photocraft-vector`), `crates/engine-vector`, `crates/ui-egui` (`tools/direct_select.rs`, `tools/shape_controls.rs`, `tools/shape_paint_ui.rs`, `tools/shape_stroke_ui.rs`, `tools/vector_ui.rs`).
- **VectorCraft:** `craft-geom` (externo em `craft-libs`, baseado em `kurbo`), `crates/pathops` (`vectorcraft-pathops`), `crates/tools` (`vectorcraft-tools`), `crates/doc`, `crates/render` (`vello_cpu`).

### Comparação técnica

| Subcapacidade | PhotoCraft | VectorCraft | Classificação |
| :--- | :--- | :--- | :--- |
| **Modelo de Path e Geometria** | `photocraft-geom` + `photocraft-doc::vector` (`Subpath`, `Path`, `PathOp`, `FillRule`, `ShapeStroke`). | `craft-geom` sobre `kurbo` (`0.13`): `Anchor`, `SubPath`, `PathData`, `BezPath`, `FillRule`, `corners`. | **Mesma função com comportamentos divergentes** (convergir base geométrica via `craft-geom`/`kurbo` com adaptadores para `.pcraft`/PSD). |
| **Formas Primitivas (Live Shapes)** | `shapes.rs`: retângulo com raios de canto, elipse, polígono, estrela, linha. | `craft_geom::shapes` + `vectorcraft-tools` (`shape.rs`, `pie.rs`, `corners.rs`, `three_point_arc.rs`). | **Comum e equivalente** nas formas básicas; extras permanecem em Vetor. |
| **Edição e Ferramentas Base** | `vector::edit` (Direct Selection, Convert Point, hit-testing), `direct_select.rs`, `shape_*`. | `tools` (`pen.rs`, `quickpen.rs`, `direct.rs`, `select.rs`, `shape.rs`, `curvature_circle.rs`, `cut.rs`, `builder.rs`, etc.). | **Mesma função com comportamentos divergentes** na base (Pen, Direct Selection, Shape); ferramentas avançadas são **Específicas de Vetor**. |
| **Operações de Path e Booleanas** | Combinação booleana de subpaths durante rasterização (`PathOp::Combine`, etc.). | `vectorcraft-pathops`: booleanas preservando curvas cúbicas via `linesweeper`, Pathfinder, Shape Builder, Live Paint, `offset_path`, `outline_stroke`, `simplify`, `smooth`, `fit_cubics`, `trap`. | **Específica de Vetor** (operadores geométricos avançados e Pathfinder/Shape Builder). |
| **Máscaras e Trace** | `VectorMask` com `feather` gaussiano; `trace.rs` (máscara de seleção raster → path); `map.rs` (Distort/Perspective/Warp). | Clipping paths e máscaras vetoriais de objetos/camadas; `vectorcraft-trace` (vetorização de imagem). | **Específica de Foto** (`VectorMask` com feather raster e trace de seleção) / **Específica de Vetor** (clipping vetorial e trace de imagem). |
| **Renderização** | Rasterizador scanline exato por área (`photocraft-vector::Rasterizer`) gerando `Surface` esparsa por tiles. | `vectorcraft-render` usando `vello_cpu`. | **Específica de Foto** vs **Específica de Vetor**. |

---

## 5. Área Prioritária: Infraestrutura de Testes

### Onde vive
- **PhotoCraft:** `crates/testkit` (`photocraft-testkit`), `xtask/`, dev-dependencies em `crates/ui-egui` e `crates/engine*`.
- **VectorCraft:** `crates/testkit` (`vectorcraft-testkit`), `xtask/`, dev-dependencies em `crates/ui-egui` e `crates/doc`.

### Comparação técnica

| Subcapacidade | PhotoCraft | VectorCraft | Classificação |
| :--- | :--- | :--- | :--- |
| **`testkit` do workspace** | Focado em execução/infra: `corpus` (`full_sweep`), `gpu` (lock Vulkan no Linux), `perf` (`memory-stats`), `sweep`. | Focado em conteúdo e asserções: `fixtures` (`DocBuilder`), `strategies` (`proptest` para geometria e comandos), `invariants` (round-trip), `geom` (Hausdorff, amostragem de curvas), `raster` (comparação perceptual), `temp_dir` seguro. | **Complementares:** unificar utilitários genéricos (`temp_dir`, `geom`, `raster` diff, `strategies`) em um `testkit` compartilhado. |
| **Testes de UI e Contratos** | `egui_kittest` (`0.37`, `wgpu`, `snapshot`, `eframe`), `craft::layers::testing`, `craft::settings::testing`. | `egui_kittest` (`0.37`, `wgpu`, `snapshot`), `craft` (`ui-testing`, `screen-testing`), `craft-testkit` (`geom`). | **Comum e equivalente** (harness comum de UI + testes de contrato para adaptadores Foto/Vetor). |
| **Geradores e Fixtures de Formatos** | `photocraft-io` (`testgen`), `photocraft-raw` (`testgen`), `craft-psd` (`testgen`), `engine-core` (`failpoints`). | `testkit` (`pdf`, `ai`, `ase`, `tiff`, `fonts`), `wat` (fixtures WebAssembly), `vectorcraft-text` (`test-fonts`). | Manter geradores de formato específico isolados por modo; compartilhar utilitários genéricos (ex.: `.ase`, fontes de teste). |
| **Automação `xtask`** | `layers`, `shards`, `corpus`, `perf`, `psd_write_oracle`, `panel_commands`, `i18n_report`. | `layers`, `shards`, `test_lint`, `ui_commands`, `doc_tests`, `pngsuite`, `test262`. | **Comum e equivalente** na validação de camadas (`layers`), sharding e checagem de comandos UI. |

---

## 6. Matriz Resumo e Próximos Passos

| Passo | Foco | Ação imediata recomendada |
| :--- | :--- | :--- |
| **1** | **Alinhamento de `craft-libs`** | Convergir PhotoCraft e VectorCraft para uma revisão única de `craft-libs` (atualmente `5a1966b` vs `d133aa7`), destravando o compartilhamento de `craft-cms`, `craft-color-ui`, `craft-font-catalog`, `craft-geom` e `craft-testkit`. |
| **2** | **Contrato de Cor** | Definir crate comum inicial em `ImaginarioCraft` para modelos básicos de cor, interface de gerenciamento ICC (`craft-cms`), amostras portáveis (`.ase`/`.gpl`) e contrato do conta-gotas, com adaptadores para `photocraft-color` e `vectorcraft-color`. |
| **3** | **Contrato de Texto** | Definir serviço comum de catálogo/descoberta de fontes e metadados tipográficos sobre `craft-font-catalog`/`craft-font-store`, mantendo `Surface` raster (Foto) e `BezPath`/subsetting (Vetor) como saídas especializadas. |
| **4** | **Contrato de Vetor** | Prototipar interseção de formas primitivas e edição básica de âncoras/subpaths alinhada a `craft-geom`/`kurbo`, preservando `VectorMask` (Foto) e `pathops`/ferramentas avançadas (Vetor). |
| **5** | **Testkit Compartilhado** | Extrair utilitários agnósticos de editor (`temp_dir`, comparação perceptual de imagens, asserções geométricas e harness de testes de contrato) para validar os adaptadores Foto e Vetor a cada migração. |

---

## 7. Lacuna 1 (Prioridade Alta): Modelo de Documento e Árvore de Conteúdo

### Localização nos dois projetos
- **PhotoCraft:** `crates/doc` (`photocraft-doc`: `lib.rs`, `layer_tree.rs`, `comps.rs`, `mode.rs`, `vector.rs`, `effects.rs`, `adjust.rs`, `text.rs`, `slices.rs`, `variables.rs`, `video.rs`) e `crates/format` (`photocraft-format`: `lib.rs`, `manifest.rs`, `migrate.rs`, `store.rs`, `autosave.rs`, `atomic.rs`, `zip.rs`).
- **VectorCraft:** `crates/doc` (`vectorcraft-doc`: `lib.rs`, `document.rs`, `node.rs`, `node/*`, `artboard.rs`, `selection.rs`, `limits.rs`, `appearance.rs`, `symbols.rs`, `text/*`, `live/*`) e `crates/format` (`vectorcraft-format`: `lib.rs`, `legacy.rs`, `stream.rs`, `unpack.rs`, `atomic.rs`).

### Responsabilidade e Modelo Estrutural

| Subcapacidade | PhotoCraft (`photocraft-doc`) | VectorCraft (`vectorcraft-doc`) | Classificação |
| :--- | :--- | :--- | :--- |
| **Documento raiz (`Document`)** | `Document` com `id: DocId`, `name`, `size: Size`, `resolution_dpi`, `mode: ColorMode`, `depth: SampleType`, `icc_profile`, `layers: LayerTree` (bottom-to-top), `channels`, `guides`, `selection: Option<Surface>`, `paths`/`work_path`/`clipping_path`, `patterns`, `layer_comps`, `slices`, `variables`, `timeline`, `file_encoding`. | `Document` com `version: u32`, `title`, `template`, `units`, `ruler_origin`, `rulers: RulerMode`, `color_mode`, `artboards: Vec<Artboard>`, `layers: Vec<Arc<Node>>` (bottom-to-top, CoW via `Arc`/`Shared<T>`), `swatches`, `graphic_styles`, `char_styles`/`para_styles`, `symbols`, `images`, `patterns`, `text_threads`, `saved_selections`, `unknown` (`serde_json::Map`). | **Divergente** (árvores e recursos distintos; contrato comum apenas para metadados/fachada de documento). |
| **Nós da árvore (`Layer` vs `Node`)** | `Layer` (`id: LayerId`, `name: String`, `visible`, `locks: Locks` (`transparency`, `pixels`, `position`, `artboard`, `all`), `blend`, `opacity`, `fill_opacity`, `clipped`, `mask: Option<LayerMask>`, `vector_mask: Option<VectorMask>`, `effects`, `label: LabelColor`, `content: LayerContent`, `frame`, `psd_blocks`, `link_group`, `blend_if`, `advanced`, `xmp`). | `Node` (`id: NodeId`, `name: Option<String>`, `visible`, `locked: bool`, `opacity`, `blend`, `isolate`, `knockout`, `knockout_shape`, `appearance: Shared<Appearance>`, `kind: NodeKind`, `bbox_angle`, `extras: Extras`). | **Divergente** (propriedades comuns — `id`, `name`, `visible`, `opacity`, `blend`, lock básico — podem compor contrato comum de nó/camada). |
| **Conteúdo (`LayerContent` vs `NodeKind`)** | `LayerContent`: `Raster(Surface)`, `Group(Group)`, `Adjustment(Adjustment)`, `Fill(Fill)`, `Text(TextLayer)`, `Shape(ShapeLayer)`, `Smart(SmartObject)`. | `NodeKind`: `Layer`, `Group` (com `clip`), `Path` (com `live`, `clipping`, `guide`), `Compound`, `Text(Box<TextObject>)`, `Image(Box<ImageObject>)`, `SymbolInstance`, `Blend`, `Envelope`, `Mesh`, `Repeat`, `PlacedDocument`, `Intertwine`, `RulerGuide`. | **Foto** (`Raster`, `Adjustment`, `Fill`, `Smart`, `LayerMask`) / **Vetor** (`Compound`, `SymbolInstance`, `Blend`, `Envelope`, `Mesh`, `Repeat`, `Intertwine`, `PlacedDocument`). |
| **Índices e IDs** | `LayerTree` com `OnceLock<LayerIndex>` (invalidado via `DerefMut`); IDs globais atômicos (`NEXT_ID`, `ensure_ids_above`) para `LayerId`, `DocId`, `SmartContentsId`. | `id_index` interno no `Document` + `next_id: u64` por documento limitado por `MAX_NEXT_ID` (`1 << 62`); `Node` imutável compartilhado com `Arc<Node>` para undo barato. | **Divergente** (contrato comum de identidade/endereço na árvore sem impor CoW vs árvore mutável aos motores). |
| **Seleção** | `Document::selection: Option<Surface>` (máscara de cobertura raster) + `quick_mask`, além de seleção de camadas/paths na sessão. | `Selection` estruturado (`objects: Vec<NodeId>`, `anchors`, `segments`, `key`, `target`, `slices`, `guides`, `key_guide`, `key_anchor`, `symbol_part`, `on_path_member`). | **Foto** (máscara raster `Surface`) vs **Vetor** (seleção de nós/âncoras/segmentos), com camada comum apenas para "itens selecionados na árvore". |
| **Artboards e Guias** | `Artboard` vive dentro de `Group.artboard` (em `comps.rs`); `Guides` ficam em `Document.guides`. | `artboards: Vec<Artboard>` no `Document` (com `id`, `rect`, `locked`, `color`, `guide_label`, `video_safe_areas`, `video_ruler_pixel_aspect_ratio`); guias são `NodeKind::RulerGuide` nas camadas (serializadas em `saved_guides`). | **Divergente** (representação diferente; conceito comum de artboard/guia pode ser exposto por adaptador na UI). |
| **Limites e Validação** | `photocraft-format`: `MAX_GROUP_DEPTH`, `FormatError::LimitExceeded`, `NonFinite`, `TooNew`. | `vectorcraft-doc::limits`: `MAX_COORD = 4.0e6`, `MAX_NEXT_ID = 1 << 62`, `FORMAT_VERSION = 3`; `vectorcraft-format`: `MAX_JSON`, `MAX_BLOB`, `MAX_BLOBS` contra decompression bombs. | **Comum** na política de segurança (rejeitar `NaN`/infinito, limites de profundidade/tamanho e versões futuras). |
| **Serialização, Migração e Recovery** | `.pcraft` (`craft-pcraft-format`): bundle ZIP ou diretório (`manifest.json`, `tiles/<blake3>.zst`, `blobs/<blake3>.zst`, previews), escrita incremental (`PcraftWriter`), `save.lock`, `atomic_write`, `autosave`/`RecoveryStore`, `migrate.rs`. | `.vectorcraft` (`craft-vectorcraft-format`): JSON UTF-8 (opcionalmente gzip + `BLOB_MAGIC` tail para blobs grandes a partir da v4), versões v1–v4 com `legacy.rs` e `document.unknown` para round-trip, `atomic.rs` e `pdf`/`preview`/`profiles` opcionais. | **Foto** (`.pcraft`) e **Vetor** (`.vectorcraft`) preservados por contrato; utilitários de escrita atômica e política de recovery são **comuns**. |

### Dependências e Testes Existentes
- **Dependências:** `photocraft-doc` depende de `photocraft-geom`, `photocraft-color`, `photocraft-raster`, `serde`, `serde_json`, `craft-tracked`, `craft-ui-macros`. `vectorcraft-doc` depende de `craft-geom`, `vectorcraft-color`, `kurbo`, `image`, `craft-image-codecs`, `tiff`, `craft-stream-codecs`, `serde`, `serde_json`, `sha2`, `thiserror`, `chrono`, `craft-i18n`.
- **Testes existentes:** 9 arquivos de módulo/integração de testes nos crates `doc` (incluindo `tests/lookups.rs`, `tests/slices.rs`, `tests/units.rs` e testes inline em `vectorcraft-doc`), além das suítes de round-trip e migração em `photocraft-format` e `vectorcraft-format`.

---

## 8. Lacuna 2 (Prioridade Alta): Engine, Sessão e Histórico

### Localização nos dois projetos
- **PhotoCraft:** `crates/engine` (`photocraft-engine`: fachada), `crates/engine-core` (`photocraft-engine-core`: `lib.rs`, `session/*`, `doc_state.rs`, `registry.rs`, `jobs.rs`, `error.rs`, `damage.rs`, `state.rs`, `param_check.rs`, `hooks.rs`, `slots.rs`, `action_history.rs`), `crates/engine-paint`, `crates/engine-vector` e `crates/ops` (`photocraft-ops`: `History`, `HistoryState`, `LayerTarget`).
- **VectorCraft:** `crates/engine` (`vectorcraft-engine`: `lib.rs`, `session/*`, `doc_state.rs`, `history.rs`, `interaction.rs`, `cmd.rs`, `error.rs`, `guard.rs`, `journal.rs`, `schemas.rs`, `steps.rs`, `command_sets.rs`) e `crates/apischema` (`ParamSchema`).

### Responsabilidade e Comparação Técnica

| Subcapacidade | PhotoCraft (`photocraft-engine-core` / `ops`) | VectorCraft (`vectorcraft-engine`) | Classificação |
| :--- | :--- | :--- | :--- |
| **Sessão e múltiplos documentos (`Session`, `DocState`)** | `Session` mantém `docs: Vec<Tracked<DocState>>`, `active: Option<usize>`, `open_document_order`, `active_generation`, `active_layer_changes`, `pcraft_caches`, `clipboard`/`style_clipboard` (`Tracked`), `slots` por crate, `authorize`/`automation_gate`. `DocState` registra `revision`, `saved_revision`, `view_revision`, `pixel_revision`. | `Session` mantém `docs: Vec<DocState>`, `active: Option<usize>`, `prefs`, `paint: PaintDefaults`, `clipboard: Clipboard`, `tool: Box<dyn Tool>` (com `lender`/`held_input`), `last_view: ViewInfo`, `toasts`. `DocState` guarda `saved_doc: Arc<Document>` (`is_dirty` via comparação estrutural), `revision`, `selections`, `reverts`, `history_restores`. | **Divergente** (contrato comum de fachada de sessão multi-documento, documento ativo, dirty state e revisão, com adaptadores por modo). |
| **Registro de comandos e parâmetros** | `CommandSpec` (`id`, `label`, `menu`, `shortcut`, `params: &'static str`, `enabled`, `run`, `journal: bool`) instalado via `Install` (tabelas, `order`, `hooks`, `slots`, `incomplete`). Suporta `Session::execute` e `Session::precheck`. | `CommandSpec` análogo, acrescido de `schema: Option<&'static vectorcraft_apischema::ParamSchema>` validado em `Session::execute` (salvo durante `replay`). Comandos seguem convenções de menu/atalhos e `command_sets`. | **Comum e equivalente** no padrão `CommandSpec` (`id`, `menu`, `shortcut`, `enabled`, `run`, `journal`) + **Divergente** na validação (`ParamSchema` formal vs `param_check` textual). |
| **Undo / Redo e orçamento de memória** | `photocraft-ops::History`: snapshots completos de `Arc<Document>` (tiles CoW), `max_states` + orçamento de bytes (`tiles::Tiles`), modo `non_linear`, `Clear History` desfazível, `History::rollback`, `ActionHistory`, e Snapshots do painel History. | `vectorcraft-engine::History`: snapshots `Arc<Document>` + `Arc<Selection>` com contagem diferencial (`retained_bytes_each`), orçamento global compartilhado entre documentos (`history_budget` com `MIN_STEPS`), preservação de `Unrecorded` e `color_mode_paints`. | **Divergente** (mesma base conceitual CoW por snapshot `Arc<Document>`, com políticas específicas: `non_linear`/snapshots em Foto vs orçamento global cross-doc em Vetor). |
| **Agrupamento e Previews ao vivo** | Parâmetro `"coalesce": "<key>"` em qualquer comando para fundir edições consecutivas no mesmo passo; `live_commit` / `filter_mask_layer` / `ActionHistory`. | `Interaction` (snapshot baseline para drags de ferramenta e previews de diálogo com Cancel/Commit restaurando `doc`, `selection` e `PaintDefaults`), além de `UndoGroup` para agrupar edições contínuas (ex.: scrub numérico). | **Divergente** (`Interaction` + `UndoGroup` vs `"coalesce"`). Um contrato comum de transação/preview pode atender aos dois modos. |
| **Erros e recuperação de falha** | `EngineError` (`UnknownCommand` com sugestões, `NotInstalled`, `InstallConflict`, `Disabled`, `BadParams`, `NoDocument`, `NoLayer`, `UnknownLayer`, `PsdApprovalRequired`, `PsdHardBudget`, `SourceChanged`, `BatchLimit`, `Cancelled`). | `EngineError` (`UnknownCommand`, `UnknownCommandNear`, `Disabled`, `BadParams`, `NoDocument`, `NoNode`, `ReadOnlyLocation`, `Cancelled`, `Busy`, `PluginBusy`, `Internal`). `guard::catch_panic` envolve entradas públicas fazendo rollback automático em caso de panic. | **Comum** no núcleo de erros de comando (`UnknownCommand`, `Disabled`, `BadParams`, `NoDocument`, `Cancelled`) e na prática de `catch_panic` + rollback. |
| **Jobs em segundo plano e cancelamento** | Sistema genérico `jobs` (`Session::start`, `Session::poll_jobs`, `JobId`, `JobCtx` com progresso, `Interrupt`, modo cooperativo `StepWork` para wasm, `JobCtx::commit` sem cancelamento após efeito externo, bloqueio de edições concorrentes). | Não há fila genérica de `JobId` para comandos; usa `cancel` cooperativo, workers dedicados (`font_search`, `link_search`, `link_scan`, carregamento em background de plug-ins, fila `held_input` de ferramenta). | **Foto** (infraestrutura genérica `jobs`/`StepWork`) / **Comum** se adotada como mecanismo compartilhado para operações longas e exportações. |
| **Eventos, damage e notificações** | `damage::step_damage` calcula retângulos alterados por comparação `Arc::ptr_eq` de tiles CoW (`last_damage`, `damage_span`, `damage_log`), `Tracked` para reatividade da UI e `view_revision`/`pixel_revision`. | Sem `damage` retangular de tiles; reatividade via `revision` do `DocState`, `layers_reveal`, `history_restores`, `toasts` (`app.toast`) e `plugin_events`. | **Foto** (`damage` por tiles e `Tracked`) / **Comum** no conceito de geração/revisão, fila de toasts e journal de comandos. |

### Dependências, Estado Persistido e Formatos Afetados
- **Dependências:** `photocraft-engine-core` usa `craft-tracked`, `craft-ui-macros`, `craft` (`automation`, `color-ui`, `keymap`, `palette`, `platform`, `settings`, `webp`), `photocraft-ops`, `photocraft-doc`, `photocraft-io`, `photocraft-format`, `thiserror`, `serde_json`. `vectorcraft-engine` usa `vectorcraft-doc`, `vectorcraft-tools`, `vectorcraft-render`, `vectorcraft-format`, `vectorcraft-apischema`, `craft-docpath`, `craft-proof`, `thiserror`, `serde_json` (e não depende de `craft-tracked`).
- **Estado persistido / Formatos:** histórico, `selection` (em Foto) e `Interaction` são estado de sessão (não gravados em `.pcraft`/`.vectorcraft`, salvo preferências em `prefs`, `journal`/ações gravadas e estado de `WindowView`/`last_view`).
- **Testes existentes:** somam `1.152` arquivos/módulos de teste entre `photocraft/crates/engine*` e `vectorcraft/crates/engine` (cobrindo contrato do registro de comandos, `ParamSchema`, replay de journal, undo/redo/rollback, `failpoints` de alocação, panic guard e jobs em segundo plano).

---

## 9. Lacuna 3 (Prioridade Alta): Arquivos, Importação e Exportação

### Localização nos dois projetos
- **PhotoCraft:** `crates/io` (`photocraft-io`: `lib.rs`, `flat.rs`, `psd_import.rs`, `psd_export.rs`, `psd_budget.rs`, `psd_gate.rs`, `memory.rs`, `pdf.rs`, `pdf_import.rs`, `pdf_editable.rs`, `svg.rs`, `ora.rs`, `kra.rs`, `xcf.rs`, `pdn.rs`, `affinity.rs`, `raw.rs`, `tiff_layers.rs`, `linked.rs`), `crates/format` (`photocraft-format`: `atomic.rs`, `autosave.rs`, `read.rs`, `store.rs`, `zip.rs`) e `crates/raw`.
- **VectorCraft:** `crates/format` (`vectorcraft-format`: `lib.rs`, `atomic.rs`, `legacy.rs`, `stream.rs`, `unpack.rs`), `crates/engine/src/cmd/fileio/*` (`formats.rs`, `load.rs`, `save.rs`, `export.rs`, `native.rs`, `pcraftread.rs`, `pdf.rs`, `svg.rs`, `eps.rs`, `dxf.rs`, `cdr.rs`, `cmx.rs`, `hpgl.rs`, `metafile.rs`, `affinity.rs`, `psdread.rs`, `psdlayers.rs`), `crates/engine/src/cmd/recovery.rs` e `crates/engine/src/store.rs`.

### Responsabilidade e Comparação Técnica

| Subcapacidade | PhotoCraft (`photocraft-io` / `format`) | VectorCraft (`vectorcraft-format` / `fileio` / `recovery`) | Classificação |
| :--- | :--- | :--- | :--- |
| **Registro de formatos e diálogos** | Detecção por assinatura (`8BPS`, magic bytes) e extensão via `craft-file-formats` / `photocraft-codecs`; `FileEncoding` no `Document` preserva qualidade/opções para re-save. | Tabela declarativa em `fileio/formats.rs` (`Format` + `FormatOption`) alimentando `document.open`, `document.export`, `save_filters` (`SAVE_FORMATS`) e `template_filters`. | **Divergente** (registro declarativo estilo `Format` + detecção por assinatura devem convergir em um registro comum de formatos/filtros). |
| **Leitura e escrita atômicas** | `photocraft_format::atomic` (`atomic_write` com retry Windows, recusa `readonly`, `sync_file` com fallback, preservação de metadados/xattrs em `meta`, `AtomicFs` para testes). | `vectorcraft_format::atomic` (`write_atomic_with`, `write_new_with`, fallback com cópia de segurança quando rename falha em shares de rede, suporte a cancelamento). | **Comum e equivalente** (extrair crate/módulo único de escrita atômica segura combinando `AtomicFs`, retry Windows, recusa `readonly` e cancelamento). |
| **Autosave e Data Recovery** | `photocraft_format::autosave`: `RecoveryStore` e `Autosaver` em thread dedicada escrevendo bundles incrementais `<key>.pcraft/` (só tiles alterados) + `<key>.json` (`RecoveryInfo`). | `cmd::recovery`: `RecoveryStore` (`FolderStore` com lock por área, heartbeat/Web Locks, `MemoryStore` em testes) gravando `<area>/<file>.vectorcraft` + `.json` + `img-….blob` content-addressed; restaura como `"<name> [Recovered]"`. | **Divergente** (ciclo de vida e interface `RecoveryStore` são comuns; payload do snapshot continua específico por modo: `.pcraft` vs `.vectorcraft`). |
| **Formatos comuns (leitura/escrita)** | PNG, JPEG, WebP, TIFF, GIF, BMP, TGA, JXL, HEIC/HEIF (via `craft-image-codecs`/`craft-heif`), SVG, PDF (import raster/editable e export), Affinity (import read-only), `.pcraft`, PSD. | PNG, JPEG, WebP, TIFF, GIF, BMP, TGA, JXL, HEIC/HEIF (`heic-rs`), SVG/SVGZ, PDF (`craft-pdf`/`krilla`), Affinity (`craft-affinity`), `.pcraft` (leitura via `craft-doc` em `pcraftread.rs`), PSD (leitura de camadas/slices). | **Comum** na infraestrutura `craft-image-codecs` / `craft-pdf` / `craft-svg` / `craft-affinity` + **Adaptadores** para mapear em camadas raster vs objetos vetoriais. |
| **Formatos específicos** | **Foto:** `.pcraft` (escrita), PSD/PSB completo (`psd_blocks`), Camera RAW (DNG/CR2/etc.), ORA, KRA, XCF, PDN, EXR multi-part, DDS, DPX, Photoshop Raw. | **Vetor:** `.vectorcraft` / `.ait` (escrita), AI/EPS, CDR/CMX, DXF/DWG (`craft-dwg`), HPGL, WMF/EMF/EMF+ (`metafile`). | **Foto** (raster/RAW/camadas de pintura) / **Vetor** (CAD/plotter/ilustração vetorial). |
| **Limites, memória e perda de dados** | `memory.rs` + `psd_budget.rs`: estimativa de RAM/commit headroom antes de decodificar (`NATIVE_FALLBACK_BUDGET = 2 GiB`, `PsdApprovalRequired`, `PsdHardBudget`), `SourceChanged`, `TooNew`, avisos de perda em flat/ORA/Affinity. | Limites contra decompression bombs (`MAX_JSON`, `MAX_BLOB`, `MAX_BLOBS`), `MAX_STORE_FILES`/`MAX_PROFILE_FILE`, `craft-docpath` para links seguros, `ReadOnlyLocation`, avisos de recursos não suportados. | **Comum** (política de limites prévios, `SourceChanged`, rejeição de arquivos futuros e avisos explícitos de perda na exportação). |

### Dependências e Testes Existentes
- **Dependências compartilháveis:** `craft-image-codecs`, `craft-cms`, `craft-pdf`, `craft-svg`, `craft-affinity`, `craft-psd`, `craft-docpath`, `craft-tiff`, `craft-jxl`, `craft-stream-codecs`, `thiserror`.
- **Testes existentes:** `26` arquivos de teste correspondentes ao filtro de arquivo/save/open/recovery/import/export (além de `testgen` em `photocraft-io`/`photocraft-raw`/`craft-psd`, testes de injeção de falha `AtomicFs` e `MemoryStore`/`Refusing` para Data Recovery).

---

## 10. Lacuna 4 (Prioridade Alta): Renderização, Viewport e Composição

### Localização nos dois projetos
- **PhotoCraft:** `crates/compose` (`composite.rs`, `render.rs`, `viewport.rs`, `reduced/`), `crates/gpu` (`Compositor`, `paging.rs`, `textures.rs`, `plan/`, `health.rs`), `crates/paint` (`tile.rs`, `mip_cache.rs`, `render.rs`) e `crates/ui-egui` (canvas, preview e workers).
- **VectorCraft:** `crates/render` (`renderer.rs`, `frame.rs`, `geometry.rs`, `changed.rs`, `options.rs`, `live.rs`, `lru.rs`), `crates/ui-egui` (`canvas.rs`, `render_worker.rs`, `background.rs`, `graphics.rs`, `paint_preview.rs`) e `crates/engine` (estado de view e preferências).

### Responsabilidade e comparação técnica

| Subcapacidade | PhotoCraft | VectorCraft | Classificação |
| :--- | :--- | :--- | :--- |
| **Composição** | `photocraft-compose` percorre a árvore de camadas, combina blend/opacity/masks/effects e produz `Buffer`/`Surface`; `photocraft-gpu` baixa o mesmo plano para passes wgpu. | `vectorcraft-render::Renderer` transforma nós, paths, textos, imagens e efeitos em frames rasterizados via `vello_cpu`, com opções de prova, outline e antialias. | **Mesma função com comportamentos divergentes**: contrato comum de saída e opções; motores especializados por modo. |
| **Viewport e câmera** | `compose::viewport::render_page` renderiza uma região com fator de redução, alinha páginas e permite cancelamento; o canvas usa previews e caches de tiles/mipmaps. | `ui-egui::canvas` mantém `CanvasView` (zoom, centro, rotação), fit, pan, rulers, grid, snapping e navegação por mouse/toque; o renderer recebe uma transformação `Affine`. | **Comum e equivalente** na navegação e conversão documento↔tela; regras de seleção e ferramentas continuam adaptadas. |
| **Atualização incremental** | Tiles COW, páginas GPU paginadas, cache LRU e `damage` por tiles limitam upload/composição às regiões alteradas; há reuso de stack e redução em células. | `render::changed` calcula `Changed::Nothing/Area/Everything`, mede bounds antes/depois e `view_pixels` converte a área para pixels; `KeptFrame`/LRU reaproveitam trabalho no worker. | **Mesma função com comportamentos divergentes**: novo contrato comum de `DamageRegion`/invalidação é **proposto**. |
| **GPU, texturas e fallback** | wgpu é o caminho de alto desempenho; páginas e chunks respeitam limites de textura, `DeviceHealth` detecta falhas e o chamador pode cair no compositor CPU quando há `Unsupported`. | A renderização principal é CPU (`vello_cpu`); eframe/wgpu apresenta a imagem. `graphics.rs` e o host web tratam perda de contexto/dispositivo e reinício. | **Específica de Foto** (compositor GPU de documento) / **comum de plataforma** (perda de dispositivo e fallback). |
| **Efeitos e perfis de visualização** | Blend modes, máscaras, ajustes, fills, efeitos e perfis de cor entram no plano de composição; Camera Raw tem pipeline separado. | Efeitos de objeto, prova/overprint, separações, trim view, display profile e opções de antialias entram em `RenderOptions`. | **Mesma função com comportamentos divergentes**; perfil de monitor e prova devem ter serviço comum, com extensões de saída. |
| **Testes de imagem e desempenho** | Testes de paridade CPU/GPU, device loss, pipelines, viewport reduzido, tiles e benchmarks de composição/stack. | Testes de render por blend, clip, frame buffer, zoom, tile edge, changed area, golden PNG e benchmarks do renderer. | **Comum e equivalente**: harness de imagens, tolerância, golden e benchmark pode ser compartilhado. |

### Contrato comum proposto

Criar no Imaginário Craft uma camada agnóstica de editor com:

1. `ViewportState` (zoom, centro, rotação, escala de tela e conversão de coordenadas), sem assumir pixels ou paths.
2. `RenderRequest` (documento, região, tamanho, qualidade, perfil/prova e modo de preview) e `RenderOutput` (pixels/textura, região coberta, escala e metadados).
3. `DamageRegion` com `None`, retângulo/regiões e `Everything`, alimentado por adaptadores Photo/Vetor.
4. `RenderBackend` com capacidades declaradas, cancelamento, métricas e fallback CPU/GPU; a escolha concreta fica no host.

Esses contratos são **propostas, ainda precisam de protótipo**. Não devem impor tiles ao vetor nem transformar o documento raster em uma árvore vetorial. A validação mínima é reproduzir: (a) redução alinhada e paridade CPU/GPU do PhotoCraft; (b) `Changed`/`view_pixels`, zoom/rotação e golden renders do VectorCraft; (c) perda de dispositivo com recuperação sem corromper o documento.

### Lacunas e riscos

- Definir se `ViewportState` persistirá no documento, na sessão ou apenas na janela; ambos os projetos têm preferências e estado transitório misturados.
- Separar composição final, overlays de seleção/guias e decoração Egui para evitar que damage de UI invalide pixels do documento.
- Medir custo e formato de texturas compartilhadas; o caminho GPU do PhotoCraft não deve virar dependência obrigatória do VectorCraft.
- Fixar política de cor (alpha, espaço linear, perfil de monitor e prova) antes de comparar imagens entre modos.

### Dependências e evidências

- **PhotoCraft:** `compose::viewport` e `gpu::lib` documentam redução, páginas, chunks, COW, reuso de stack, limites de textura, `Unsupported` e `DeviceHealth`; `gpu/tests/it` cobre paridade e device loss.
- **VectorCraft:** `render::renderer`, `render::changed` e `render::options` documentam render por região, transformação, bounds e opções; `ui-egui::canvas` e `render_worker` documentam câmera, pan e reaproveitamento de frames.

---

## 11. Lacuna 5 (Prioridade Alta): Shell de Interface Egui

### Localização nos dois projetos
- **PhotoCraft:** `crates/ui-egui` (`app.rs`, `dock.rs`, `panel_docking.rs`, `theme.rs`, `i18n.rs`, `menus.rs`, `dialogs.rs`, `services.rs`, `shortcuts.rs`, `os_window.rs`, `control.rs`) e `apps/photocraft/src/main.rs` (`single_instance.rs`, `window_frame.rs`, `crash_guard.rs`, `services.rs`).
- **VectorCraft:** `crates/ui-egui` (`app.rs`, `panel_docking.rs`, `theme.rs`, `i18n.rs`, `menus.rs`, `dialogs.rs`, `services.rs`, `shortcuts.rs`, `os_window.rs`, `toolbar.rs`, `workspaces.rs`, `control.rs`) e `apps/vectorcraft/src/main.rs` (`single_instance.rs`, `window_frame.rs`, `hang_watch.rs`, `clipboard.rs`).

### Responsabilidade e Comparação Técnica

| Subcapacidade | PhotoCraft (`photocraft-ui-egui`) | VectorCraft (`vectorcraft-ui-egui`) | Classificação |
| :--- | :--- | :--- | :--- |
| **Ciclo de vida, Shell e Docking** | `PhotocraftApp` implementa `eframe::App` usando `craft::ui::shell::embed::before_ui`, `panel_docking` + `dock.rs` (`Remember Workspace Changes`, `task_bar`) e janelas nativas para painéis flutuantes. | `VectorcraftApp` integra `AppShell` (`craft::ui::shell`), `WindowHost`, `DockArea`, `FloatSpace` e `workspaces.rs`, com painéis flutuantes em `ViewportId`s nativos e `single_instance` no desktop. | **Comum e equivalente** na infraestrutura `craft::ui::shell` / `DockArea` / `WindowHost`; o shell do Imaginário Craft unificará o host com seletor de modo Foto/Vetor. |
| **Tema e Tokens Visuais** | `theme.rs` define 14 paletas próprias (`Pro`, `ProMedium`, `Studio`, `Classic`, `Adwaita`, `SolarizedDark`, `Breeze`, `Soft`, etc.) sobre `craft::theme` (`ThemeId`, `ColorToken`). | `theme.rs` parametriza `Brightness` (4 níveis) + `Accent` (6 cores) + `ColorScheme` (`Modern`/`Classic`) sobre `craft::theme` (`AppSizes`, `ModeChoice`, `Tone`). | **Divergente** (o Imaginário Craft definirá o tema **Dracula** adaptado ao sistema `craft::theme` / `egui::Visuals` como direção padrão). |
| **Serviços de Plataforma (`Services`)** | `Services` injeta `files` (`craft::host::Files`), diálogos, clipboard, stylus/tablet, status bar, `notices`, `FormatChoices`. | `Services` injeta `ClipboardBackend` (+ `clipboard_probe` assíncrono no Linux), `PenSource`, `read`/`read_head`/`write`/`exists`, `SaveWriteFn`/`SaveStreamFn`, `reveal`, `browsable_url` (`http`/`https`/`mailto`), `Toast`. | **Comum e equivalente** (contrato único de `Services` para host desktop Windows/Linux). |
| **Teclado, Acessibilidade e i18n** | `craft::keymap` + `shortcuts.rs`; `accesskit` via `eframe` (roles/toggles testados em `egui_kittest`); `craft-i18n` embute catálogos externos de `CRAFT_I18N_DIR` (`storytold/craft-i18n`) com suporte RTL (`direction`). | `craft::keymap` + `shortcuts.rs`; `accesskit` via `eframe` + `egui_kittest`; `craft-i18n` embute `i18n/*.tsv` locais comprimidos com Brotli no `build.rs`, incluindo `@msg`/`@msgplural` para mensagens de erro/status. | **Comum** em `keymap` e `accesskit`; **Divergente** na origem/empacotamento dos catálogos `craft-i18n` (externo vs TSV local Brotli). |
| **Persistência de Layout e Menus** | `dock::snapshot`/`persist`/`restore` grava `panel_layout` em `prefs`; `menus.rs` e `menu_catalog.rs` ligam comandos de `CommandSpec` aos menus (e menu nativo no macOS). | `panel_docking` + `workspaces.rs` + `layout_migration.rs` persistem workspace/abas/painéis; `menus.rs` monta barra de menus a partir do registro de comandos. | **Comum e equivalente** (persistência declarativa de layout por modo sobre `craft::ui::docking`). |

### Dependências e Testes Existentes
- **Dependências compartilháveis:** `craft` (`ui`, `docking`, `theme`, `keymap`, `menu`, `layers`, `color-ui`, `dialogs`, `window`, `automation`), `egui` `0.37`, `eframe` `0.37`, `craft-i18n`.
- **Testes existentes:** `1.352` arquivos de teste nos dois crates `ui-egui` (cobrindo `egui_kittest` + `accesskit`, layout/docking, atalhos, i18n, temas, diálogos e `control` channel).
