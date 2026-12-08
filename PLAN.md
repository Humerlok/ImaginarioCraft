# Imaginário Craft — plano de integração

## Objetivo

Unificar PhotoCraft e VectorCraft em um único aplicativo desktop escrito em Rust, para Windows e Linux. A primeira experiência terá uma janela com uma área de trabalho ativa: Foto ou Vetor.

## Direção inicial

- Seguir o tema visual Dracula na interface, adaptando sua paleta ao sistema de temas Egui e identificando a referência em https://draculatheme.com/.
- Abrir `.pcraft` no modo Foto e `.vectorcraft` no modo Vetor.
- Preservar os formatos nativos e seus fluxos atuais de edição e salvamento.
- Ao trocar de modo ou documento com alterações pendentes, oferecer Salvar, Descartar ou Cancelar.
- Manter os aplicativos existentes funcionando durante a migração.
- Não introduzir JavaScript, TypeScript ou webview.

## Fases

1. **Fundação:** os projetos já compartilham Rust `1.100.0` e edição 2024. Padronizar no novo workspace Rust `1.100.0`, rustfmt em 160 colunas e lints combinados (incluindo `unsafe_code = "forbid"` e prevenção de panics em código de produção); confirmar o resolver e o grafo Cargo. Na integração de dependências, alinhar as revisões de `craft` e as versões de `egui`, `eframe` e `wgpu`. Manter o bootstrap compilável antes de trazer os editores.
2. **Crates compartilhados:** convergir cor, texto e utilitários de teste em crates comuns; adicionar testes de equivalência para proteger o comportamento dos dois editores.
3. **Extensibilidade:** consolidar infraestrutura de plug-ins e sandbox WebAssembly, preservando extensões específicas para filtros raster e efeitos vetoriais.
4. **Documento e engine:** criar uma fachada comum de documento, sessão, histórico, comandos e automação, mantendo modelos e operações especializados onde necessário.
5. **Interface unificada:** compor um shell Egui com tela inicial, seletor de modo, roteamento de arquivos e painéis/ferramentas próprios de cada área de trabalho.
6. **Migração de produto:** integrar builds e empacotamento no binário `imaginario-craft`; validar em Windows e Linux antes de decidir o destino dos binários antigos.

## Critérios de conclusão do primeiro marco

- O aplicativo abre documentos válidos dos dois formatos, seleciona o modo certo e salva novamente sem perda de conteúdo.
- Troca de modo e abertura de outro arquivo respeitam alterações não salvas.
- O workspace passa por `cargo fmt --check`, Clippy e verificações relevantes de cada crate migrado.
- PhotoCraft e VectorCraft continuam iniciando até a integração estar validada.

## Decisões adiadas

Formato híbrido, conversão entre raster e vetor, versão Web e CLI unificada ficam fora deste marco inicial.
