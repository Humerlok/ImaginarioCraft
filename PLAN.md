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
2. **Capacidades comuns:** mapear funções equivalentes em PhotoCraft e VectorCraft, mesmo quando estão em crates, ferramentas ou interfaces diferentes. Quando a função for a mesma mas as implementações divergirem, criar uma implementação comum nova para o Imaginário Craft; não escolher automaticamente uma implementação de origem como padrão. Reutilizar bibliotecas já compartilhadas de `craft-libs` quando servirem ao objetivo. Migrar em partes pequenas, com adaptadores para preservar os formatos e APIs existentes até a validação nos dois modos.
3. **Extensibilidade:** consolidar infraestrutura de plug-ins e sandbox WebAssembly, preservando extensões específicas para filtros raster e efeitos vetoriais.
4. **Documento e engine:** criar uma fachada comum de documento, sessão, histórico, comandos e automação, mantendo modelos e operações especializados onde necessário.
5. **Interface unificada:** compor um shell Egui com tela inicial, seletor de modo, roteamento de arquivos e painéis/ferramentas próprios de cada área de trabalho.
6. **Migração de produto:** integrar builds e empacotamento no binário `imaginario-craft`; validar em Windows e Linux antes de decidir o destino dos binários antigos.

## Critérios de conclusão do primeiro marco

- O aplicativo abre documentos válidos dos dois formatos, seleciona o modo certo e salva novamente sem perda de conteúdo.
- Troca de modo e abertura de outro arquivo respeitam alterações não salvas.
- O workspace passa por `cargo fmt --check`, Clippy e verificações relevantes de cada crate migrado.
- PhotoCraft e VectorCraft continuam iniciando até a integração estar validada.

## Planejamento detalhado da fase 2 — capacidades comuns

### Inventário e classificação

Para cada capacidade candidata, registrar onde ela vive em cada projeto, o comportamento observado, dependências, estado persistido, formatos afetados e cobertura de testes. Classificar como: comum e equivalente; mesma função com comportamentos divergentes; específica de Foto; ou específica de Vetor. Só as duas primeiras categorias entram no núcleo comum; diferenças necessárias ficam em adaptadores ou extensões do modo correspondente.

### Áreas prioritárias

- **Cor:** comparar o painel e o seletor do PhotoCraft com o diálogo e os recursos de cor do VectorCraft, incluindo RGB, CMYK, Gray, Lab, amostras, conversões, perfis ICC, conta-gotas e estado salvo. Criar uma experiência e um núcleo de cor comuns que atendam aos dois contextos; adaptadores conectam documentos raster e aparência vetorial aos seus modelos próprios.
- **Texto:** comparar catálogo de fontes, descoberta de fontes do sistema, composição e layout, edição, glifos coloridos, fontes incorporadas e saída raster/vetorial. Criar serviços comuns para as capacidades equivalentes; renderização em pixels e conversão para contornos continuam como saídas especializadas.
- **Vetor:** inventariar paths, formas, máscaras e ferramentas já existentes no PhotoCraft e compará-los às ferramentas e operações do VectorCraft. Compartilhar a nova base de geometria e ferramentas somente onde conceitos e comportamento coincidirem; ferramentas avançadas exclusivas do VectorCraft permanecem extensões do modo Vetor.
- **Testes:** identificar fixtures, geradores, invariantes e utilitários reutilizáveis. Unificar a infraestrutura genérica sem misturar amostras, formatos e testes específicos de cada editor.

### Revisão do inventário de prioridade alta

O inventário em `docs/phase2-inventory.md` agora detalha as cinco áreas de prioridade alta: documento, engine/sessão/histórico, arquivos/importação/exportação, renderização/viewport/composição e shell Egui. A seção de renderização registra os caminhos CPU/GPU, câmera, damage, composição, efeitos, perfis e recuperação, além de separar fatos observados dos contratos comuns ainda propostos.

Antes de considerar o inventário fechado:

- transformar a proposta de `ViewportState`, `RenderRequest`, `RenderOutput`, `DamageRegion` e `RenderBackend` em protótipo, validando-a nos dois modos;
- manter a numeração das lacunas coerente (`Lacuna 1` a `Lacuna 5`) ao incorporar as áreas restantes;
- esclarecer se as versões v1–v4 do `.vectorcraft` são versões do contêiner, do documento ou duas versionagens diferentes, pois o inventário também registra `FORMAT_VERSION = 3`;
- marcar cada classificação como `confirmada`, `proposta` ou `precisa de protótipo`, separando fatos observados de contratos comuns ainda sugeridos;
- registrar o comando, a data e o critério usado para os números de testes declarados, para que eles possam ser reproduzidos e atualizados.

### Sequência e integração

1. Produzir a matriz comparativa de capacidades e registrar decisões e lacunas antes de mover código.
2. Alinhar revisões de `craft-libs` e versões de `egui`, `eframe` e `wgpu` para formar um grafo de dependências compatível.
3. Definir contratos comuns pequenos para cor e texto e prototipar a integração das ferramentas vetoriais sobrepostas; implementar capacidades novas no workspace Imaginário Craft.
4. Manter adaptadores de leitura/escrita e de estado de UI para que documentos, preferências e automações existentes continuem funcionando.
5. Migrar uma capacidade por vez, integrando-a nos dois modos antes de aposentar código duplicado.

### Validação da fase

- Cada capacidade comum tem testes funcionais derivados dos comportamentos dos dois programas, além de testes de regressão para arquivos e preferências existentes.
- As cinco áreas de prioridade alta estão detalhadas e sem ambiguidades de numeração ou versionamento.
- Números, caminhos e classificações do inventário têm fonte ou método de verificação registrado.
- Para cor e texto, comparar valores, conversões e saídas visuais representativas; para vetores, comparar geometria, edição, seleção e renderização.
- O mesmo conjunto de testes de contrato roda contra os adaptadores Foto e Vetor sempre que a interface comum se aplicar.
- Executar formatação, Clippy e testes direcionados nos workspaces de origem e no novo workspace; registrar verificações ainda não executadas.
- Só remover uma implementação antiga quando os dois modos usarem a substituta comum e os testes de compatibilidade passarem.

### Diretriz de implementação

“Criar uma implementação comum” significa desenvolver a capacidade compartilhada no Imaginário Craft, aproveitando bibliotecas de `craft-libs` quando adequadas. Não significa copiar um dos dois produtos e renomeá-lo. A implementação deve atender aos requisitos de ambos sem ampliar o escopo de funções que não são equivalentes.

## Decisões adiadas

Formato híbrido, conversão entre raster e vetor, versão Web e CLI unificada ficam fora deste marco inicial.
