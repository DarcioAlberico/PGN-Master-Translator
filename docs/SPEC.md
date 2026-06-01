# Especificação Funcional e Técnica

## 1. Resumo

**Produto:** PGN Master Translator

**Tipo:** aplicativo desktop local

**Objetivo:** importar arquivos PGN anotados, traduzir os comentários textuais com terminologia enxadrística consistente, permitir revisão humana e exportar novos PGNs sem modificar o conteúdo enxadrístico das partidas.

O aplicativo é voltado a jogadores, treinadores, autores e revisores que trabalham com bases PGN comentadas em outros idiomas. O foco inicial é Windows e tradução para português brasileiro, com arquitetura preparada para outros idiomas e provedores.

## 2. Decisões de Produto

### 2.1 Premissas adotadas

- O arquivo original nunca é sobrescrito.
- A aplicação traduz comentários textuais, não lances SAN, tags PGN, NAGs, resultados ou variantes.
- O idioma de destino padrão é `pt-BR`, mas deve ser configurável.
- O usuário pode processar um arquivo ou uma pasta.
- O processamento deve continuar após reiniciar o aplicativo.
- Toda tradução editada manualmente mantém histórico.
- Chaves de API não são armazenadas no banco SQLite nem gravadas em logs.

### 2.2 Correções em relação ao rascunho inicial

`python-chess` é adequado porque modela headers, comentários, NAGs e árvore de variantes. Entretanto:

- O round-trip preserva a estrutura lógica do PGN, mas pode normalizar espaços, quebras de linha e representação de NAGs. O MVP não promete preservação byte a byte.
- Comentários delimitados por `{ ... }` não são aninháveis segundo a especificação PGN. Uma chave `{` dentro de um comentário perde o significado especial. Arquivos malformados devem gerar diagnóstico, não uma promessa de recuperação perfeita.
- O identificador de comentário não pode ser apenas o número do meio-lance (`ply`), pois variantes diferentes podem ter o mesmo `ply`.
- Um event bus genérico e a combinação de `asyncio` com threads adicionariam complexidade prematura. O desktop inicial deve usar uma fila tipada, `ThreadPoolExecutor` e polling com `root.after(...)`.
- `PyQt6-WebEngine` não deve ser misturado com CustomTkinter no MVP. Um tabuleiro visual será uma evolução isolada.
- `pandas` não é necessário para o fluxo inicial de revisão. CSV pode usar a biblioteca padrão e XLSX pode usar `openpyxl`, reduzindo dependências e tamanho do instalador.

### 2.3 Metas mensuráveis

- Importar uma pasta com 10.000 partidas sem carregar a base inteira em memória.
- Manter a interface responsiva durante importação, tradução e exportação.
- Retomar uma fila interrompida sem retransmitir itens já concluídos.
- Exportar PGNs que possam ser reabertos pelo próprio parser sem perda da árvore de lances.
- Permitir revisão e edição de qualquer tradução antes da exportação.

## 3. Escopo

### 3.1 MVP

- Criar e abrir um projeto local.
- Importar um ou vários arquivos `.pgn`.
- Ler múltiplas partidas por arquivo em streaming.
- Exibir erros de parsing por arquivo e partida.
- Extrair comentários da linha principal e das variantes.
- Cadastrar glossário global e termos específicos do projeto.
- Traduzir comentários com um backend configurável.
- Disponibilizar backend simulado para testes automatizados.
- Integrar DeepL por API oficial como primeiro backend remoto.
- Manter cache, tentativas, falhas e progresso por item.
- Pausar, retomar e cancelar filas.
- Revisar original e tradução lado a lado.
- Editar tradução e registrar revisão manual.
- Exportar um novo arquivo PGN traduzido.
- Exportar e importar pacote CSV de revisão.
- Armazenar chave do provedor no gerenciador seguro do sistema operacional.

### 3.2 Versão 1.0 após o MVP

- Exportar e importar pacote XLSX.
- Disponibilizar adaptador experimental para Google via `deep-translator`.
- Adicionar busca e substituição em massa com pré-visualização.
- Exibir mini-tabuleiro sincronizado com o comentário selecionado.
- Empacotar instalador Windows reproduzível.
- Executar testes de estresse e recuperação de falhas.

### 3.3 Evoluções posteriores

- Integrações contextuais com OpenAI, Ollama e outros LLMs.
- Perfis de tradução por tipo de material: livro, aula, análise de engine e anotação informal.
- Métrica de confiança por heurística ou por provedor.
- Suporte validado a macOS e Linux.
- Colaboração por pacotes de revisão com resolução avançada de conflitos.
- Memória de tradução com sugestões reaproveitáveis.

### 3.4 Fora de escopo inicial

- Editar lances ou variantes da partida.
- Avaliar posições com engine de xadrez.
- Sincronização em nuvem.
- Conta de usuário, permissões ou edição colaborativa em tempo real.
- Preservação byte a byte da formatação original.
- Recuperação automática confiável de qualquer PGN inválido.

## 4. Casos de Uso

### UC-01: Importar base PGN

1. O usuário cria ou abre um projeto.
2. Seleciona arquivos ou uma pasta.
3. O aplicativo calcula o hash de cada arquivo e ignora duplicatas já importadas.
4. O parser percorre as partidas em streaming.
5. O aplicativo registra headers, comentários, árvore de localização e diagnósticos.
6. A UI apresenta quantidade de partidas válidas, partidas com avisos e comentários traduzíveis.

### UC-02: Traduzir comentários em lote

1. O usuário seleciona idioma de origem, idioma de destino, provedor e glossário.
2. O aplicativo cria uma fila persistente.
3. Cada comentário é resolvido por cache ou enviado ao provedor.
4. Resultados são persistidos antes de atualizar o progresso.
5. Falhas transitórias recebem retry com backoff; falhas permanentes ficam visíveis para ação manual.
6. A fila pode ser pausada, retomada ou cancelada.

### UC-03: Revisar tradução

1. O usuário abre uma partida.
2. A UI lista comentários na ordem PGN e informa a variante correspondente.
3. Ao selecionar um item, exibe original, tradução ativa, termos do glossário aplicados e contexto.
4. O usuário edita a tradução e salva.
5. O sistema cria uma nova revisão sem apagar o texto anterior.

### UC-04: Exportar PGN

1. O usuário escolhe arquivo, pasta de destino e política para itens sem tradução.
2. O aplicativo recria cada partida a partir da estrutura parseada.
3. Apenas slots de comentário traduzidos são substituídos.
4. O arquivo é escrito em UTF-8 em novo caminho.
5. O aplicativo faz uma leitura de validação do PGN exportado e registra o relatório.

### UC-05: Revisar por planilha

1. O usuário exporta um CSV ou XLSX com identificadores estáveis.
2. O revisor altera apenas a coluna de tradução.
3. O aplicativo valida projeto, comentário, revisão base e conflitos.
4. Alterações válidas geram revisões manuais.
5. Conflitos são exibidos e nunca sobrescritos silenciosamente.

## 5. Requisitos Funcionais

| ID | Requisito | Prioridade |
| --- | --- | --- |
| RF-001 | Criar, abrir e fechar projeto local | Obrigatório |
| RF-002 | Importar arquivo ou pasta PGN sem sobrescrever a origem | Obrigatório |
| RF-003 | Processar arquivos com múltiplas partidas de forma incremental | Obrigatório |
| RF-004 | Registrar erros de parser por partida e impedir exportação silenciosamente corrompida | Obrigatório |
| RF-005 | Extrair comentários de raiz, pós-lance e início de variante | Obrigatório |
| RF-006 | Preservar headers, lances, variantes e NAGs semanticamente | Obrigatório |
| RF-007 | Configurar idiomas de origem e destino | Obrigatório |
| RF-008 | Fornecer interface comum para provedores de tradução | Obrigatório |
| RF-009 | Aplicar glossário global e glossário do projeto | Obrigatório |
| RF-010 | Persistir fila, progresso, falhas e tentativas | Obrigatório |
| RF-011 | Pausar, retomar e cancelar processamento | Obrigatório |
| RF-012 | Reutilizar tradução por cache compatível com contexto e configuração | Obrigatório |
| RF-013 | Exibir original e tradução lado a lado | Obrigatório |
| RF-014 | Editar tradução e preservar histórico | Obrigatório |
| RF-015 | Exportar novo PGN e validar sua releitura | Obrigatório |
| RF-016 | Exportar e importar CSV de revisão com detecção de conflito | Obrigatório |
| RF-017 | Armazenar segredo em keyring do sistema operacional | Obrigatório |
| RF-018 | Proteger diretivas técnicas embutidas, como `[%eval ...]`, contra tradução | Obrigatório |
| RF-019 | Validar delimitadores reservados antes da exportação de comentários | Obrigatório |
| RF-020 | Exportar e importar XLSX | Versão 1.0 |
| RF-021 | Exibir mini-tabuleiro sincronizado | Versão 1.0 |
| RF-022 | Traduzir com contexto via LLM | Evolução |

## 6. Requisitos Não Funcionais

| ID | Requisito | Critério |
| --- | --- | --- |
| RNF-001 | Responsividade | Nenhum callback da UI executa operação longa; progresso continua atualizando durante lote |
| RNF-002 | Integridade | Origem imutável; exportação ocorre em novo arquivo; exportado passa por reparse |
| RNF-003 | Recuperação | Após reinício, itens concluídos permanecem concluídos e itens em execução retornam para pendente |
| RNF-004 | Memória | Importação itera arquivo a arquivo e partida a partida |
| RNF-005 | Segurança | API keys ficam fora do SQLite, CSV, XLSX e logs |
| RNF-006 | Observabilidade | Logs possuem nível, timestamp, job, item e categoria de erro, sem dados secretos |
| RNF-007 | Testabilidade | Core, persistência e serviços podem rodar sem abrir janela |
| RNF-008 | Portabilidade | Paths usam `pathlib`; comportamento de encoding é explícito |
| RNF-009 | Migrações | Schema versionado por Alembic com estratégia compatível com SQLite |
| RNF-010 | Empacotamento | Build Windows em diretório (`onedir`) validado em máquina limpa |

## 7. Arquitetura

### 7.1 Estilo

Usar arquitetura em camadas com ports and adapters e controllers leves para a UI. Não implementar MVVM completo: CustomTkinter não fornece data binding nativo e a complexidade não se paga no início.

```text
CustomTkinter Views
        |
UI Controllers / Presenters
        |
Application Use Cases
        |
Domain Models + Ports
        |
Adapters: PGN, Translation Providers, SQLite, Keyring, CSV/XLSX
```

### 7.2 Regra de dependência

- `domain` não importa UI, SQLAlchemy, CustomTkinter ou SDK de provedor.
- `application` coordena casos de uso usando interfaces do domínio.
- `infrastructure` implementa interfaces e contém integrações externas.
- `ui` chama casos de uso e renderiza estado.
- Workers não alteram widgets diretamente.

### 7.3 Concorrência

Para o desktop inicial:

- Uma única thread cria `Tk` e executa `mainloop()`.
- Operações longas usam `ThreadPoolExecutor`.
- Workers publicam eventos tipados em `queue.Queue`.
- A UI chama `root.after(...)` periodicamente para drenar a fila.
- Escritas SQLite passam por um componente serializador de persistência.
- Sessões SQLAlchemy são curtas e nunca compartilhadas entre threads.
- O número de traduções simultâneas é limitado por provedor.

`asyncio` só deve ser introduzido se um adaptador futuro apresentar benefício concreto e ficar encapsulado dentro desse adaptador.

## 8. Componentes

### 8.1 Parser e exportador PGN

**Responsabilidade:** importar, diagnosticar, localizar comentários e exportar PGN traduzido.

**Biblioteca:** `python-chess`.

**Regras:**

- Abrir arquivos em modo texto com encoding detectado ou configurado.
- Tentar `utf-8-sig`, depois fallback configurável, registrando a decisão.
- Iterar com `chess.pgn.read_game(...)` até retornar `None`.
- Armazenar `game.errors` como diagnóstico.
- Não traduzir tags, SAN, NAGs nem diretivas técnicas embutidas em comentários.
- Preservar diretivas técnicas como `[%eval ...]`, `[%clk ...]`, `[%cal ...]` e `[%csl ...]`.
- Validar traduções que contenham `}`: esse delimitador não pode ser exportado literalmente dentro de um comentário PGN.
- Tratar jogos com erro como bloqueados para exportação automática, a menos que uma política explícita seja adicionada no futuro.

**Slots traduzíveis:**

| Slot | Origem lógica |
| --- | --- |
| `root_comment` | comentário antes do primeiro lance |
| `post_move_comment` | comentário associado ao nó após o lance |
| `starting_comment` | comentário que abre uma variante |

**Identidade estável do comentário:**

```text
source_file_id
game_index
node_path
slot
source_text_hash
```

`node_path` é a sequência de índices da variante desde a raiz, por exemplo `0/1/0`. Armazenar também `ply`, SAN, UCI e FEN ajuda na exibição e no diagnóstico, mas esses campos não substituem `node_path`.

**Observação:** uma exportação canônica por `python-chess` pode alterar a formatação textual sem alterar a semântica da partida.

### 8.2 Motor de tradução

**Responsabilidade:** traduzir comentários usando contratos uniformes e resultados auditáveis.

```python
class TranslationProvider(Protocol):
    provider_id: str

    def translate(self, request: TranslationRequest) -> TranslationResult:
        ...
```

`TranslationRequest` deve conter:

- texto protegido;
- idioma de origem e destino;
- termos relevantes do glossário;
- perfil de tradução;
- contexto opcional;
- identificador idempotente.

`TranslationResult` deve conter:

- texto traduzido;
- provedor e modelo quando aplicável;
- metadados de uso quando disponíveis;
- duração;
- categoria de erro quando houver;
- timestamp.

**Provedores planejados:**

| Provedor | Uso | Marco |
| --- | --- | --- |
| `fake` | testes determinísticos e desenvolvimento offline | MVP |
| `deepl` | primeiro adaptador remoto suportado oficialmente | MVP |
| `google_unofficial` | adaptador opcional via `deep-translator`, marcado experimental | Versão 1.0 |
| `openai` | tradução contextual por LLM | Evolução |
| `ollama` | tradução local contextual | Evolução |

### 8.3 Glossário

O glossário possui dois níveis:

- global da aplicação;
- específico do projeto, com precedência sobre o global.

Cada termo informa texto de origem, texto preferido no idioma alvo, regra de caixa, observação e estado ativo.

Para tradutores tradicionais, termos e diretivas técnicas devem ser protegidos por placeholders antes do envio e restaurados após a resposta. A restauração deve validar placeholders ausentes, duplicados ou alterados. Para LLMs, o glossário também deve ser enviado como instrução estruturada. O cache inclui a revisão do glossário.

Exemplos iniciais:

| Origem | Destino recomendado |
| --- | --- |
| en passant | en passant |
| fianchetto | fianchetto |
| zugzwang | zugzwang |
| fork | garfo |
| pin | cravada |
| discovered attack | ataque descoberto |

O conteúdo definitivo deve ser revisado por usuário especialista; o software não deve tornar o dicionário imutável.

### 8.4 Contexto de tradução

No MVP, o contexto é armazenado e o contrato já o suporta, mas provedores tradicionais podem ignorá-lo.

Para LLMs:

- limitar contexto à variante atual;
- incluir comentários anteriores próximos;
- incluir headers relevantes como jogadores, evento e abertura se disponíveis;
- separar texto a traduzir de contexto somente informativo;
- versionar o formato de prompt;
- incluir `context_hash` na chave de cache.

Não enviar uma partida inteira por padrão: isso aumenta custo, latência e risco de alterar o foco da tradução.

### 8.5 Persistência

**Stack:** SQLite, SQLAlchemy 2.x e Alembic.

**Configuração recomendada:**

- banco por projeto;
- `PRAGMA foreign_keys=ON`;
- avaliar e validar `journal_mode=WAL`;
- configurar `busy_timeout`;
- commits curtos;
- migrações Alembic com batch mode para alterações compatíveis com SQLite.

**Tabelas principais:**

| Tabela | Finalidade |
| --- | --- |
| `projects` | metadados e preferências do projeto |
| `source_files` | caminho, hash, encoding e data da importação |
| `games` | índice no arquivo, headers serializados, resultado e diagnóstico |
| `comments` | texto original imutável, localização na árvore e metadados enxadrísticos |
| `translation_revisions` | histórico de traduções automáticas e manuais |
| `translation_cache` | reaproveitamento por chave compatível |
| `glossary_terms` | termos globais ou do projeto |
| `jobs` | fila, configuração, estado e totais |
| `job_items` | estado por comentário, tentativas e erro |
| `export_runs` | caminho gerado, política e resultado da validação |
| `app_events` | log funcional consultável pela UI |

**Chave de cache:**

```text
hash(
  source_text
  + source_language
  + target_language
  + provider_profile
  + glossary_revision
  + context_mode_version
  + context_hash
)
```

### 8.6 Fila de processamento

**Estados do job:**

```text
draft -> queued -> running -> paused -> running
                         \-> cancelling -> cancelled
                         \-> completed
                         \-> completed_with_errors
```

**Estados do item:**

```text
pending -> running -> cached | succeeded | retry_wait | failed | cancelled
```

Ao iniciar o aplicativo, itens persistidos como `running` devem voltar para `pending`. Pausar interrompe novos envios, mas deixa a chamada já iniciada terminar. Cancelar segue a mesma regra e marca itens ainda não iniciados como `cancelled`.

### 8.7 Importação e exportação de revisão

O pacote CSV ou XLSX inclui:

- `project_id`;
- `comment_id`;
- `base_revision_id`;
- arquivo e partida;
- localização na árvore;
- jogadores e evento;
- lance SAN;
- texto original;
- tradução;
- status;
- observação do revisor.

Na importação:

- validar IDs e colunas;
- rejeitar linha de outro projeto;
- detectar revisão concorrente;
- mostrar pré-visualização;
- aplicar em transação;
- gerar novas revisões manuais.

### 8.8 UI

**Dashboard**

- abrir ou criar projeto;
- resumo de arquivos, partidas, comentários e progresso;
- ações recentes;
- atalhos para importar, traduzir, revisar e exportar.

**Importação**

- selecionar arquivo ou pasta;
- escolher encoding quando necessário;
- acompanhar progresso e diagnósticos;
- filtrar arquivos duplicados ou inválidos.

**Fila**

- criar job;
- selecionar provedor, idiomas e glossário;
- acompanhar progresso, taxa, cache hits e falhas;
- pausar, retomar e cancelar;
- repetir falhas selecionadas.

**Revisor**

- navegar por arquivo e partida;
- filtrar pendentes, falhas, automáticas e revisadas;
- exibir árvore simplificada da variante;
- comparar original e tradução;
- editar e salvar revisão;
- avançar para o próximo item por atalho.

**Glossário e configurações**

- gerenciar termos;
- configurar aparência clara, escura ou sistema;
- cadastrar segredo no keyring;
- solicitar segredo apenas para a sessão se o keyring não estiver disponível;
- testar conexão do provedor;
- definir pasta padrão de exportação.

**Logs**

- filtrar por nível, job e categoria;
- exportar relatório de suporte sem segredo.

## 9. Estrutura de Código Proposta

```text
src/
  pgn_master_translator/
    __main__.py
    bootstrap.py
    domain/
      models.py
      enums.py
      errors.py
      ports/
        pgn.py
        translation.py
        repositories.py
        secrets.py
    application/
      import_pgn.py
      run_translation_job.py
      review_translation.py
      export_pgn.py
      exchange_review_package.py
    infrastructure/
      db/
        models.py
        repositories.py
        session.py
        migrations/
      pgn/
        python_chess_adapter.py
        encoding.py
      translation/
        fake_provider.py
        deepl_provider.py
        google_unofficial_provider.py
      exchange/
        csv_adapter.py
        xlsx_adapter.py
      secrets/
        keyring_store.py
    ui/
      app.py
      controllers/
      views/
      components/
      event_queue.py
    settings.py
tests/
  unit/
  integration/
  fixtures/
docs/
```

## 10. Critérios de Aceite do MVP

1. Importar fixture com múltiplas partidas, variantes, NAGs e comentários em diferentes slots.
2. Exibir a mesma quantidade de comentários traduzíveis esperada pela fixture.
3. Traduzir lote com backend `fake` sem congelar a janela.
4. Fechar o app durante o lote, reabrir e concluir itens pendentes sem duplicar revisões concluídas.
5. Editar tradução manualmente e consultar a revisão anterior.
6. Exportar PGN traduzido sem modificar lances, headers, variantes ou NAGs semanticamente.
7. Reabrir o exportado e comparar a árvore de lances com a origem.
8. Exportar CSV, alterar tradução, reimportar e registrar nova revisão.
9. Detectar conflito quando uma revisão foi alterada após a exportação do CSV.
10. Confirmar que chave de API não aparece no banco, nos relatórios ou nos logs.

## 11. Riscos e Mitigações

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| PGNs de origem malformados | perda parcial de conteúdo | diagnosticar, bloquear exportação automática e manter origem intacta |
| Normalização textual no round-trip | diff grande apesar de semântica igual | declarar comportamento, validar árvore e avaliar writer cirúrgico somente se necessário |
| SQLite com múltiplas escritas | locks e filas lentas | serializar escrita, manter transações curtas e medir WAL |
| Limite ou instabilidade de API | lote incompleto | retry com backoff, rate limit por provedor, checkpoint e repetição seletiva |
| Tradução incorreta de termos técnicos | retrabalho humano | placeholders, glossário editável e histórico |
| Tradução contém delimitador `}` | comentário exportado truncado ou alterado | validar antes da exportação, sinalizar revisão e nunca alterar silenciosamente |
| Instalador excessivamente grande | distribuição difícil | evitar dependências pesadas no MVP e usar build `onedir` |
| Segredo exposto | incidente de segurança | keyring, redaction e testes automatizados |

## 12. Decisões Pendentes

Estas decisões não bloqueiam a fundação, mas devem ser confirmadas antes do respectivo marco:

1. Necessidade de habilitar Google experimental já na versão 1.0 ou somente depois do primeiro release.
2. Idiomas além de `pt-BR` necessários no primeiro release.
3. Necessidade real de preservar a formatação textual original, além da semântica PGN.
4. Formato preferido para distribuição Windows: pasta portátil ou instalador.
5. Regra editorial final do glossário português.

## 13. Referências Técnicas

- [Especificação PGN: comentários não aninham](https://www.saremba.de/chessgml/standards/pgn/pgn-complete.htm#c5)
- [`python-chess`: parsing e escrita PGN](https://python-chess.readthedocs.io/en/latest/pgn.html)
- [`python-chess`: código do exporter PGN](https://python-chess.readthedocs.io/en/stable/_modules/chess/pgn.html)
- [`tkinter`: threading model](https://docs.python.org/3/library/tkinter.html#threading-model)
- [`queue`: troca segura de dados entre threads](https://docs.python.org/3/library/queue.html)
- [Alembic: migrações em batch para SQLite](https://alembic.sqlalchemy.org/en/latest/batch.html)
- [CustomTkinter: empacotamento com PyInstaller](https://customtkinter.tomschimansky.com/documentation/packaging)
