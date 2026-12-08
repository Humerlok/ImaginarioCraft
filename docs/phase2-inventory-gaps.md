# Lacunas do inventário da fase 2

O inventário inicial já cobre fundação técnica, cor, texto, vetor e infraestrutura de testes. Esta lista registra as áreas que ainda precisam ser comparadas entre `../photocraft` e `../vectorcraft` antes da criação dos crates comuns.

Para cada item, registrar: localização nos dois projetos, responsabilidade, API pública, estado persistido, dependências, formatos afetados, comportamento divergente, testes existentes e classificação (`comum`, `divergente`, `Foto` ou `Vetor`).

## Prioridade alta

### 1. Modelo de documento e árvore de conteúdo

- Camadas, grupos, ordem, visibilidade, bloqueio, opacidade e nomes.
- Seleção, foco, IDs, metadados, guias, artboards e limites do documento.
- Diferenças entre `LayerContent` raster/ajuste/texto/forma e objetos, grupos e artboards vetoriais.
- Serialização, migrações de versão, recuperação e compatibilidade de `.pcraft` e `.vectorcraft`.

### 2. Engine, sessão e histórico

- Sessão de documentos abertos, documento ativo e múltiplos documentos.
- Comandos, parâmetros, habilitação, atalhos, menus e resultados de erro.
- Undo/redo, agrupamento de operações, previews, cancelamento e recuperação após falha.
- Eventos, snapshots, notificações, jobs em segundo plano e estado de documento modificado.

### 3. Arquivos, importação e exportação

- Registro de formatos, detecção por extensão/conteúdo e diálogos de abrir/salvar.
- Leitura e escrita atômicas, autosave, arquivos temporários e Data Recovery.
- Formatos comuns como PNG, JPEG, SVG, PDF, TIFF e clipboard; formatos específicos PSD/PSB, AI/EPS, `.pcraft` e `.vectorcraft`.
- Política de perda de dados, limites de tamanho e mensagens para recursos não suportados.

### 4. Renderização, viewport e composição

- Câmera, zoom, pan, rotação, grade, régua, snapping e artboard/canvas.
- Separação entre renderização CPU, GPU, preview, outline e exportação.
- Tiles raster, superfícies, texturas, damage tracking, composição de camadas e efeitos.
- Perfis de cor do monitor, fallback de GPU, device loss e comparação visual entre modos.

### 5. Shell de interface Egui

- Ciclo de vida do app, menus, toolbar, painéis, diálogos, docking e múltiplas janelas.
- Tema Dracula: tokens de cor, tipografia, estados de foco, seleção, erro e contraste.
- Serviços comuns para arquivos, clipboard, preferências, notificações, cursores e abertura de links.
- Navegação por teclado, árvore de acessibilidade, internacionalização e persistência do layout.

## Prioridade média

### 6. Ferramentas e entrada de usuário

- Pointer events, teclado, gestos, pressão, inclinação, rotação e tablet.
- Seleção, transformação, mover, zoom, mão, régua, conta-gotas e atalhos temporários.
- Overlays, handles, cursores, feedback, snapping e ciclo de preview/commit/cancel.
- Contrato comum de ferramenta e adaptadores para documentos raster e vetoriais.

### 7. Automação e controle externo

- Registro de comandos, controle local, CLI, MCP, scripts e inspeção de UI.
- Esquemas de parâmetros, respostas, erros, versionamento e compatibilidade de automações.
- Limites de leitura/escrita, sandbox, raízes autorizadas e comportamento headless.
- Correspondência entre ações de GUI, comandos de engine e APIs externas.

### 8. Plug-ins e extensibilidade

- ABI, carregamento, descoberta, ciclo de vida, permissões e sandbox WebAssembly.
- Diferenças entre filtros raster, efeitos vetoriais, scripts, workers e recursos de terceiros.
- Registro de extensões, versionamento, limites de memória/tempo e recuperação de falhas.

### 9. Preferências, perfis e dados de usuário

- Diretórios, migração de preferências, perfis de documento, presets e bibliotecas.
- Fontes instaladas, swatches, brushes, símbolos, estilos, dicionários e templates.
- Configurações de idioma, aparência, desempenho, GPU, tela e acessibilidade.
- Isolamento entre preferências legadas e o novo perfil do Imaginário Craft.

### 10. Clipboard, drag and drop e integração com o sistema

- Texto, PNG, SVG, PDF, arquivos e formatos proprietários no clipboard.
- Abrir arquivos pelo shell, associação de extensões, instância única e handoff entre processos.
- Drag and drop em Windows, X11 e Wayland; comportamento de fallback e mensagens ao usuário.
- Menus nativos, título da janela, abertura de links, impressão e integração de arquivos recentes.

## Prioridade de sustentação

### 11. Plataforma e distribuição

- Inicialização, encerramento, crash guard, logs, telemetria local e relatórios de diagnóstico.
- Windows/Linux, Wayland/X11, macOS legado dos projetos, Web fora do primeiro marco e diferenças de compilação.
- Ícones, metadados, instaladores, atualizações, assinatura, permissões e diretórios de dados.
- Licenças, atribuição de assets, fontes distribuídas e dependências com licenças compatíveis.

### 12. Desempenho e robustez

- Orçamentos de frame, memória, inicialização, abertura/salvamento e exportação.
- Cancelamento, limites de entrada, arquivos hostis, fuzzing, panic guard e testes de carga.
- Métricas e critérios comuns para comparar os dois modos sem exigir o mesmo algoritmo interno.

## Ordem recomendada

1. Modelo de documento, engine/sessão e arquivos.
2. Renderização/viewport e shell Egui.
3. Ferramentas/entrada e automação.
4. Plug-ins, preferências e integração do sistema.
5. Plataforma, distribuição, desempenho e robustez.

As áreas já inventariadas em `docs/phase2-inventory.md` devem ser ligadas a estas quando houver dependência. Por exemplo, texto depende do modelo de documento e renderização; vetor depende de documento, viewport e entrada; cor depende de renderização e preferências de perfil.
