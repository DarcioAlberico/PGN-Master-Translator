# Roadmap e Plano Detalhado de Implementação

## 1. Estratégia de Entrega

O desenvolvimento deve entregar valor em fatias verticais: primeiro um núcleo executável por linha de comando, depois a UI e, por último, integrações adicionais. Isso reduz o risco de descobrir problemas de integridade PGN quando a interface já estiver extensa.

**Premissas de estimativa:**

- um desenvolvedor;
- Windows como plataforma de validação inicial;
- Python com `pyproject.toml`, ambiente virtual e dependências bloqueadas;
- sprints semanais;
- MVP revisável ao fim da semana 7;
- versão 1.0 distribuível ao fim da semana 10.

## 2. Marcos

| Marco | Período | Entrega |
| --- | --- | --- |
| M0 | Semana 1 | bootstrap, qualidade e decisões registradas |
| M1 | Semanas 1-2 | importador PGN, modelo de comentários e persistência |
| M2 | Semanas 3-4 | motor de tradução, glossário, cache e fila recuperável |
| M3 | Semana 5 | shell desktop e acompanhamento de processamento |
| M4 | Semanas 6-7 | revisor lado a lado, histórico e exportação PGN validada |
| MVP | Fim da semana 7 | fluxo local completo com backend fake, DeepL e CSV |
| M5 | Semana 8 | pacote XLSX e operações em massa |
| M6 | Semana 9 | provedores remotos e mini-tabuleiro |
| M7 | Semana 10 | hardening, estresse e build Windows |
| 1.0 | Fim da semana 10 | aplicativo distribuível |

## 3. M0: Fundação

**Objetivo:** criar um projeto executável, testável e fácil de empacotar.

### Tarefas

- Criar `pyproject.toml` com layout `src/`.
- Definir versão suportada de Python após smoke test com `python-chess`, SQLAlchemy, Alembic, CustomTkinter, keyring e PyInstaller.
- Configurar `pytest`, coverage, Ruff e mypy ou Pyright.
- Criar entrypoint `python -m pgn_master_translator`.
- Criar configuração de logs com redaction.
- Criar diretórios de fixtures PGN.
- Registrar ADRs curtos:
  - arquitetura em camadas;
  - origem imutável e exportação canônica;
  - threads, fila tipada e `root.after(...)`;
  - SQLite por projeto;
  - segredo em keyring.
- Inicializar Alembic e configurar batch mode para SQLite.
- Criar pipeline local de qualidade: lint, type check e testes.

### Critérios de aceite

- O comando de entrada inicia uma aplicação mínima.
- Testes unitários executam com um único comando.
- Migração vazia sobe e desce em banco temporário.
- Um teste comprova redaction de segredo em log.

## 4. M1: Importador PGN e Persistência

**Objetivo:** construir a base confiável que identifica todos os comentários traduzíveis.

### Tarefas

#### Domínio

- Criar entidades `Project`, `SourceFile`, `Game`, `Comment` e `ParseDiagnostic`.
- Criar enum `CommentSlot`.
- Implementar valor `NodePath`.
- Definir ports de parser e repositório.

#### Infraestrutura PGN

- Implementar detecção simples de encoding com `utf-8-sig` como primeira tentativa e fallback configurável.
- Implementar leitura iterativa com `chess.pgn.read_game(...)`.
- Extrair headers, resultado, erros, comentários e árvore de localização.
- Registrar `root_comment`, `post_move_comment` e `starting_comment`.
- Armazenar `ply`, SAN, UCI e FEN como metadados auxiliares.
- Calcular hash do arquivo e hash do texto original.
- Criar fixtures:
  - partida simples;
  - múltiplas partidas por arquivo;
  - comentários antes e depois do lance;
  - variantes aninhadas;
  - NAGs;
  - FEN inicial customizada;
  - UTF-8 com acentos;
  - PGN malformado.

#### Persistência

- Criar tabelas `projects`, `source_files`, `games`, `comments` e `app_events`.
- Implementar repositories SQLAlchemy.
- Implementar serializador de escrita SQLite.
- Habilitar foreign keys e validar WAL e `busy_timeout`.
- Criar caso de uso `ImportPgnFiles`.
- Criar comando CLI temporário `import`.

### Testes

- Comparar quantidade e localização dos comentários extraídos.
- Confirmar que `ply` repetido em variantes não causa colisão.
- Confirmar que duplicata por hash não é importada novamente.
- Confirmar que parser registra jogo inválido sem modificar arquivo.
- Medir importação incremental sem carregar arquivo completo.

### Critérios de aceite

- CLI importa fixtures e apresenta resumo reproduzível.
- Cada comentário possui identidade estável.
- Jogos inválidos aparecem com diagnóstico.
- Reimportar o mesmo arquivo não duplica dados.

## 5. M2: Tradução, Glossário e Fila

**Objetivo:** traduzir em lote com retomada, cache e histórico.

### Tarefas

#### Contratos

- Criar `TranslationRequest`, `TranslationResult` e `TranslationProvider`.
- Criar categorias de erro: `transient`, `rate_limited`, `authentication`, `invalid_request`, `provider_unavailable` e `unknown`.
- Criar perfil de tradução versionado.

#### Glossário

- Criar tabelas e repositories de glossário.
- Implementar precedência projeto sobre global.
- Implementar proteção por placeholders e restauração validada.
- Proteger diretivas técnicas como `[%eval ...]`, `[%clk ...]`, `[%cal ...]` e `[%csl ...]`.
- Criar glossário inicial pequeno e editável.
- Incluir revisão do glossário no cache.

#### Tradução

- Implementar `FakeTranslationProvider`.
- Implementar `KeyringSecretStore` e fallback de segredo somente em memória para a sessão.
- Implementar adaptador DeepL oficial.
- Implementar cache com chave completa.
- Criar tabelas `translation_revisions`, `translation_cache`, `jobs` e `job_items`.
- Implementar criação e execução de job.
- Adicionar limite de concorrência configurável.
- Tratar autenticação como falha permanente e rate limit como falha transitória controlada.
- Implementar retry exponencial com jitter e limite de tentativas.
- Implementar pause, resume e cancel.
- Recuperar itens `running` como `pending` ao reabrir projeto.
- Criar comando CLI temporário `translate`.

### Testes

- Fake provider traduz lote deterministicamente.
- DeepL passa por testes de contrato com HTTP simulado.
- Segredo não aparece no SQLite nem nos logs.
- Falha de autenticação não recebe retry infinito.
- Cache evita segunda chamada ao provider.
- Mudança de glossário invalida cache compatível.
- Retry ocorre apenas para erros transitórios.
- Job interrompido retoma sem duplicar revisão já concluída.
- Pausa impede novos envios; cancelamento marca pendentes corretamente.

### Critérios de aceite

- Um lote completo roda sem UI.
- Progresso e erros ficam persistidos.
- Reiniciar o processo não perde trabalho confirmado.

## 6. M3: Shell Desktop e Tela de Fila

**Objetivo:** disponibilizar operação básica por interface gráfica sem bloquear `mainloop()`.

### Tarefas

- Criar janela principal CustomTkinter com sidebar.
- Criar views: Dashboard, Importação, Fila, Revisor, Glossário, Configurações e Logs.
- Implementar controllers que chamam casos de uso.
- Criar fila tipada de eventos da UI.
- Drenar eventos com `root.after(...)`.
- Executar casos de uso longos no `ThreadPoolExecutor`.
- Exibir progresso, taxa, cache hits, tentativas e falhas.
- Implementar ações pausar, retomar, cancelar e repetir falhas.
- Implementar seleção de arquivo e pasta.
- Exibir diagnósticos de importação.
- Criar configuração para cadastrar, remover e testar segredo do provedor.
- Adicionar aparência clara, escura e sistema.

### Testes

- Testar controller sem abrir janela usando ports simulados.
- Criar teste manual guiado para responsividade.
- Processar fake provider lento e confirmar que navegação continua funcional.

### Critérios de aceite

- Importação e tradução são acionáveis pela UI.
- Nenhum worker acessa widget diretamente.
- Janela permanece responsiva durante lote artificialmente lento.

## 7. M4: Revisor, Histórico e Exportação

**Objetivo:** fechar o fluxo do MVP.

### Tarefas

#### Revisor

- Listar arquivos, partidas e comentários.
- Implementar filtros por status e busca textual.
- Exibir original, tradução ativa, variante, SAN, jogadores e evento.
- Editar tradução e registrar origem `manual`.
- Exibir histórico de revisões.
- Adicionar atalhos: salvar, próximo, anterior e marcar revisado.

#### Exportação PGN

- Criar port de exportação.
- Recriar jogos semanticamente com `python-chess`.
- Substituir apenas slots com tradução ativa.
- Validar delimitador `}` e impedir alteração silenciosa pelo exportador.
- Definir política para comentário pendente: manter original, remover ou bloquear. Usar `manter original` como padrão.
- Escrever novo arquivo UTF-8.
- Fazer reparse do exportado.
- Comparar árvore de lances, headers relevantes, variantes e NAGs.
- Registrar `export_runs`.

#### CSV

- Exportar pacote CSV com IDs estáveis e revisão base.
- Importar CSV com validação e pré-visualização.
- Detectar conflito de revisão.
- Aplicar alterações em transação.

### Testes

- Round-trip com fixtures complexas.
- Confirmar que somente texto de comentário muda.
- Confirmar reparse do exportado.
- Confirmar histórico após edição.
- Confirmar conflito de CSV.

### Critérios de aceite do MVP

- Usuário importa PGN, traduz, revisa, exporta e reabre resultado.
- Reinício em qualquer ponto não perde alterações persistidas.
- Fixture complexa mantém semântica dos lances, variantes e NAGs.

## 8. M5: XLSX e Operações em Massa

**Objetivo:** melhorar produtividade editorial.

### Tarefas

- Implementar adapter XLSX com `openpyxl`.
- Reutilizar o mesmo modelo de pacote e validação do CSV.
- Adicionar filtros de exportação:
  - somente falhas;
  - somente traduções automáticas ainda não revisadas;
  - jogador;
  - evento;
  - rating mínimo;
  - arquivo de origem.
- Implementar busca e substituição com:
  - filtro;
  - pré-visualização;
  - confirmação;
  - nova revisão para cada alteração;
  - opção de desfazer por lote.
- Criar relatório de progresso por projeto.

### Critérios de aceite

- CSV e XLSX usam as mesmas regras de integridade.
- Busca e substituição nunca altera original e sempre cria histórico.

## 9. M6: Provedor Experimental e Mini-tabuleiro

**Objetivo:** ampliar opções de tradução e melhorar revisão enxadrística.

### Tarefas

#### Provedores

- Implementar adaptador Google via `deep-translator` como experimental.
- Documentar limitações e permitir desabilitar provider experimental.

#### Tabuleiro

- Criar spike técnico isolado.
- Priorizar solução leve baseada em posição FEN já armazenada.
- Evitar adicionar um segundo toolkit de UI.
- Integrar apenas após medir impacto no instalador e na responsividade.

### Critérios de aceite

- Google experimental pode ser habilitado ou desabilitado sem afetar DeepL.
- Tabuleiro acompanha comentário selecionado sem travar a UI.

## 10. M7: Hardening e Distribuição

**Objetivo:** preparar release Windows reproduzível.

### Tarefas

- Criar benchmark com pelo menos 10.000 partidas.
- Medir tempo de importação, memória, tamanho do banco e exportação.
- Simular:
  - encerramento abrupto;
  - timeout do provedor;
  - rate limit;
  - resposta inválida;
  - disco indisponível;
  - CSV/XLSX conflitante.
- Revisar migrações Alembic em banco existente.
- Configurar build PyInstaller `onedir`.
- Incluir arquivos de dados do CustomTkinter explicitamente.
- Validar build em máquina Windows limpa.
- Criar documentação de uso e troubleshooting.
- Criar checklist de release.

### Critérios de aceite

- Benchmark não excede limites definidos após primeira medição.
- Build inicia e completa fluxo básico em máquina limpa.
- Migração preserva projeto criado na versão anterior.

## 11. Backlog Pós-1.0

### LLMs contextuais

- Criar prompt versionado.
- Implementar adapter OpenAI.
- Implementar adapter Ollama.
- Exibir estimativa de custo quando disponível.
- Tratar contexto como dado auditável.
- Comparar qualidade com conjunto editorial de referência.

### Preservação textual avançada

- Medir demanda real por diff mínimo.
- Avaliar tokenizer PGN próprio para substituição cirúrgica apenas dos comentários.
- Manter `python-chess` como validador semântico.

### Colaboração

- Criar resolução visual de conflitos.
- Assinar pacote de revisão com versão e hash.
- Permitir merge por lote.

## 12. Sequência de PRs Recomendada

| PR | Conteúdo | Dependência |
| --- | --- | --- |
| PR-01 | bootstrap, qualidade, entrypoint e logging | nenhuma |
| PR-02 | domínio PGN, fixtures e adapter `python-chess` | PR-01 |
| PR-03 | SQLAlchemy, Alembic e repositories de importação | PR-02 |
| PR-04 | caso de uso de importação e CLI temporária | PR-03 |
| PR-05 | contrato de provider, fake provider, glossário e proteção de diretivas | PR-03 |
| PR-06 | keyring, DeepL, jobs, cache, retry e retomada | PR-05 |
| PR-07 | shell CustomTkinter e fila tipada de eventos | PR-04, PR-06 |
| PR-08 | tela de importação e fila | PR-07 |
| PR-09 | revisor e histórico | PR-06, PR-07 |
| PR-10 | exportação PGN e validação de round-trip | PR-04, PR-09 |
| PR-11 | pacote CSV e conflitos | PR-09 |
| PR-12 | XLSX e operações em massa | PR-11 |
| PR-13 | Google experimental | PR-06, PR-08 |
| PR-14 | tabuleiro leve | PR-09 |
| PR-15 | benchmark, build e documentação de release | anteriores |

## 13. Primeira Semana em Detalhe

### Dia 1

- Criar estrutura `src/`, `tests/` e `pyproject.toml`.
- Configurar lint, type check e testes.
- Criar entrypoint mínimo.

### Dia 2

- Criar fixtures PGN.
- Implementar entidades e `NodePath`.
- Definir port do parser.

### Dia 3

- Implementar adapter `python-chess`.
- Extrair headers, diagnostics e slots de comentário.
- Cobrir variantes e NAGs com testes.

### Dia 4

- Inicializar SQLAlchemy e Alembic.
- Criar primeira migração.
- Implementar repositories básicos.

### Dia 5

- Implementar importação incremental.
- Criar CLI temporária.
- Medir fixture grande gerada para validar uso incremental de memória.
- Revisar decisões encontradas durante a implementação.

## 14. Estratégia de Testes

| Camada | Ferramenta | Cobertura |
| --- | --- | --- |
| Unidade | `pytest` | domínio, cache key, glossário, estados e redaction |
| Integração | `pytest` + SQLite temporário | migrations, repositories, retomada e conflito |
| Contrato | testes compartilhados por provider | sucesso, autenticação, timeout, rate limit e resposta inválida |
| Round-trip | fixtures PGN | árvore de lances, headers, variantes, NAGs e comentários |
| UI controller | doubles dos use cases | eventos, progresso e comandos |
| Manual guiado | build Windows | responsividade e fluxo ponta a ponta |
| Estresse | script dedicado | 10.000+ partidas, memória e tempo |

## 15. Definition of Done

Uma tarefa só está concluída quando:

- comportamento está coberto por teste compatível com o risco;
- lint e type check passam;
- migração existe quando schema muda;
- logs não expõem segredo;
- documentação é atualizada quando contrato ou fluxo muda;
- erro relevante possui mensagem acionável para o usuário;
- alteração foi validada no fluxo headless antes de depender da UI.
