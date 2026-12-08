# Handoff — ponto de parada

## Estado atual

- Repositório: `Humerlok/ImaginarioCraft`.
- Branch: `main`.
- Último estado publicado: fundação Rust concluída, plano da fase 2 registrado em `PLAN.md` e inventário técnico ampliado em `docs/phase2-inventory.md`. As cinco áreas de prioridade alta estão detalhadas, incluindo renderização/viewport/composição (Lacuna 4). A seção separa fatos observados de contratos comuns ainda propostos.
- O workspace ainda é um bootstrap mínimo: `src/main.rs` apenas inicia o binário e não contém editor, UI Egui ou integração com os projetos de origem.
- PhotoCraft e VectorCraft continuam em repositórios separados, em `../photocraft` e `../vectorcraft`.

## O que já foi decidido

- O produto será nativo e escrito inteiramente em Rust.
- A primeira entrega terá Windows e Linux, com modos Foto e Vetor em uma janela.
- `.pcraft` continuará sendo o formato de Foto e `.vectorcraft` o formato de Vetor.
- A interface seguirá o tema Dracula, adaptado ao sistema de temas Egui.
- Quando duas capacidades tiverem a mesma função, mas implementações diferentes, será criada uma implementação comum nova no Imaginário Craft. Não se deve escolher ou copiar automaticamente uma das implementações existentes.
- Diferenças específicas de raster ou vetor serão mantidas por adaptadores ou extensões de modo.

## Levantamento já feito

- Os dois projetos usam Rust `1.100.0`, edição `2024`, `egui`/`eframe` `0.37.0` (`storytold/egui.git` rev `6efc317...`), `winit` (`3fd7ae6...`), `wgpu` `30.0.1` e arquitetura em camadas.
- Há crates homônimos para `color`, `doc`, `engine`, `format`, `plugins`, `testkit`, `text` e `ui-egui`, mas seus modelos e dependências ainda divergem.
- **Cor:** `photocraft-color` foca em `PixelFormat` (`U8`/`U16`/`F32`, `ColorMode`) e `CmykSpace` via `craft-cms`; `vectorcraft-color` foca em `Color` por objeto (`Rgb`, `Cmyk`, `Gray`, `Lab`), `cms.rs` (`craft-cms` + `moxcms`), `wcag`, `oklab`, `harmony`, `recolor` e `palette_io` (`.vcswatches`, `.ase`, `.gpl`, `.acb`, `.css`). Ambos usam `craft::color_ui::ui` com fluxos e estados distintos.
- **Texto:** ambos usam `craft-font-catalog` para descoberta de fontes, mas divergem em shaping/saída (`parley` `0.11` + rasterização em `Surface` no PhotoCraft vs shaping próprio com `harfrust`/`skrifa`/`icu_segmenter` + contornos `kurbo::BezPath` e `subsetter`/`write-fonts` no VectorCraft).
- **Vetor:** PhotoCraft usa `photocraft-geom` e `photocraft-doc::vector` (`Path`, `Subpath`, `VectorMask`, `ShapeLayer`) com rasterização scanline em `crates/vector`; VectorCraft usa `craft-geom`/`kurbo` `0.13`, `crates/pathops` (`linesweeper`), `vello_cpu` e `crates/tools`.
- **Testes:** `photocraft-testkit` foca em execução (`corpus`, `gpu`, `perf`, `sweep`), enquanto `vectorcraft-testkit` foca em `fixtures`, `strategies` (`proptest`), `invariants`, `geom` e `raster` diff. Ambos usam `egui_kittest` `0.37` e `xtask` (`layers`, `shards`).
- **Documento (Lacuna 1):** `photocraft-doc` usa `LayerTree` (`OnceLock<LayerIndex>`), `LayerId` atômico global, `Locks` granulares, `LayerContent`, seleção como `Option<Surface>` e `.pcraft` em ZIP/diretório com tiles `blake3.zst`; `vectorcraft-doc` usa `Arc<Node>` CoW, `Shared<T>`, `NodeKind` (incl. `Compound`, `SymbolInstance`, `Blend`, `Envelope`, `Mesh`, `Repeat`, `RulerGuide`), `Selection` estruturado, `Artboard` no `Document` e `.vectorcraft` JSON/gzip v1–v4 com tail binário.
- **Engine, Sessão e Histórico (Lacuna 2):** ambos usam `CommandSpec` com `Session::execute`. PhotoCraft usa `Vec<Tracked<DocState>>`, `damage::step_damage` por ponteiro de tiles, `photocraft-ops::History` (`non_linear`, Clear History desfazível, snapshots), `"coalesce"` e fila genérica de background `jobs` (`JobId`/`StepWork`). VectorCraft usa `Vec<DocState>`, `is_dirty` estrutural, `ParamSchema` (`vectorcraft-apischema`), `guard::catch_panic` com rollback, `History` com orçamento global cross-documento, `Interaction`/`UndoGroup` para previews e workers específicos sem fila genérica de `JobId`.
- **Arquivos, Importação e Exportação (Lacuna 3):** ambos possuem escrita atômica segura (`photocraft-format::atomic` e `vectorcraft-format::atomic`), Data Recovery em background (`Autosaver`/`RecoveryStore` com bundles `.pcraft` vs `.vectorcraft` + blobs) e codecs compartilháveis via `craft-libs` (PNG, JPEG, WebP, TIFF, GIF, BMP, TGA, JXL, HEIC/HEIF, SVG, PDF, Affinity). PhotoCraft concentra estimativa prévia de RAM (`memory.rs`), PSD/PSB completo, Camera RAW, ORA/KRA/XCF/PDN e EXR/DDS/DPX; VectorCraft concentra tabela declarativa `Format`/`FormatOption`, AI/EPS, CDR/CMX, DXF/DWG, HPGL, WMF/EMF e tetos contra bombas de descompressão.
- **Shell de Interface Egui (Lacuna 5):** ambos usam `eframe::App` + `craft::ui::shell` (`AppShell`, `DockArea`, `FloatSpace`, `WindowHost`), painéis flutuantes em `ViewportId`s nativos, `Services` injetado pelo host, `craft::keymap`, `accesskit` testado com `egui_kittest` e `craft-i18n` (divergindo na origem dos catálogos: `CRAFT_I18N_DIR` externo vs `i18n/*.tsv` Brotli locais). Em tema, PhotoCraft usa 14 paletas próprias e VectorCraft usa `Brightness` + `Accent` + `ColorScheme`; ambos convergirão para o tema **Dracula** adaptado a `craft::theme`.
- **Renderização, viewport e composição (Lacuna 4):** PhotoCraft combina `compose::viewport` (páginas reduzidas e canceláveis), composição CPU, compositor GPU paginado (`crates/gpu`), tiles/mipmaps, damage e `DeviceHealth`/fallback; VectorCraft usa `render::Renderer`/`RenderOptions`, `changed::Changed`/`view_pixels`, `CanvasView` (zoom, pan, rotação, rulers, grid e snapping) e workers com frames reaproveitados. O contrato comum proposto é `ViewportState`, `RenderRequest`/`RenderOutput`, `DamageRegion` e `RenderBackend`; ainda precisa de protótipo para não impor tiles ao vetor nem GPU obrigatória.
- Os pins de `craft-libs` continuam diferentes: PhotoCraft usa `5a1966b61206ab083157d44650c0d719176a3dde` e VectorCraft usa `d133aa765b2092bca1322314fac24a002dcdb219`.
- A revisão do inventário encontrou pendências de qualidade: esclarecer a relação entre as versões v1–v4 e `FORMAT_VERSION = 3` do `.vectorcraft`; separar classificações confirmadas de propostas de contrato; e registrar método/data para os números de testes.

## Próximo ponto de retomada

Concluir o levantamento das lacunas restantes em `docs/phase2-inventory-gaps.md` antes de criar os crates comuns:

1. **Validar prioridade alta:** prototipar os contratos de renderização/viewport/composição, corrigir a numeração das lacunas e resolver a ambiguidade de versionamento do `.vectorcraft`; depois seguir para as lacunas de prioridade média (itens 6–10) e sustentação (itens 11–12).
2. **Alinhar `craft-libs`:** convergir PhotoCraft e VectorCraft para uma revisão única de `craft-libs` (resolvendo a diferença entre `5a1966b...` e `d133aa7...`) para destravar o compartilhamento de `craft-cms`, `craft-color-ui`, `craft-font-catalog`, `craft-geom` e `craft-testkit`.
3. **Definir os primeiros contratos comuns em `ImaginarioCraft`:** iniciar por **Cor** (modelos base, interface ICC, amostras portáveis e conta-gotas), **Testkit** e fachada de **Sessão/Documento**, mantendo adaptadores para ambos os modos antes de remover código duplicado.

## Verificações

No workspace Imaginário Craft:

```sh
cargo check
cargo fmt --check
cargo clippy -- -D warnings
```

Antes de remover qualquer implementação antiga, executar os testes de contrato nos adaptadores Foto e Vetor e confirmar que PhotoCraft e VectorCraft continuam compilando e iniciando.

## Arquivos de referência

- `PLAN.md`: plano completo da integração e critérios da fase 2.
- `docs/phase2-inventory.md`: inventário técnico e matriz comparativa da fase 2 (Cor, Texto, Vetor, Testes, Documento, Engine/Sessão/Histórico e dependências).
- `docs/phase2-inventory-gaps.md`: lista priorizada das lacunas restantes para comparação antes da criação dos crates comuns.
- `AGENTS.md`: regras de contribuição e convenções do workspace.
- `README.md`: visão do produto e comandos iniciais.
