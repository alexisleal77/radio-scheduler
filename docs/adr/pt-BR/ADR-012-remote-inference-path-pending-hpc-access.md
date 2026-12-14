# ADR-012: Caminho de inferência remota para o OTel 2.0, pendente de acesso a HPC institucional

*Tradução de [`docs/adr/ADR-012-remote-inference-path-pending-hpc-access.md`](../ADR-012-remote-inference-path-pending-hpc-access.md) — a versão em inglês é a canônica.*

## Status

Proposed — ainda a ser discutida com os orientadores de tese. Esta ADR compromete uma arquitetura (uma fronteira substituível de provedor de inferência), não um provedor específico. Nenhum provedor citado abaixo é adotado; cada um é registrado com seu status real e atual.

## Data

2026-10-17

## Contexto

A arquitetura conceitual do HARNESS6G (o próprio Capítulo 4 da proposta) exige um engineering harness que coordene especificação de tarefa, configuração do ambiente de geração, geração de candidatos por um modelo especializado em telecomunicações, execução controlada, testes funcionais, feedback, correção, benchmarking e uma avaliação final protegida. Esse capítulo define *papéis e responsabilidades* — ele não compromete nenhum provedor de inferência, modelo ou API específicos. Nenhuma parte desta ADR revisita ou estreita essa arquitetura conceitual.

Até esta ADR, nada neste repositório se conecta a qualquer modelo especializado: `src/radio_scheduler/harness6g/` roda exclusivamente em modo demo/replay (fixtures de candidato fixas, escritas à mão, nunca uma chamada real a um modelo), e o baseline da Entrega C (`src/radio_scheduler/baseline/`) exercita apenas um agente de código de propósito geral (Claude Code), invocado como subprocesso de CLI local, nunca por uma API de inferência de rede. Uma auditoria dirigida (09/10/2026) confirmou zero menções prévias no repositório a qualquer API de inferência de terceiro específica; "OTel 2.0" aparece apenas como exemplo nomeado de um modelo especializado ainda não qualificado, em `docs/design.md`, `docs/proposal-traceability.md`, `src/radio_scheduler/harness6g/README.md` e `docs/CHECKPOINT.md`.

**A situação real e atual (esclarecida pelo pesquisador após a primeira versão desta ADR):**

- O OTel 2.0 já está disponível localmente (na própria máquina do pesquisador), mas **não roda lá** — a causa (limitação de hardware vs. um problema corrigível de configuração/dependência) não foi diagnosticada e é explicitamente deixada aberta por esta ADR, não presumida como um beco sem saída de hardware.
- Uma alocação de HPC (computação de alto desempenho) institucional é **esperada em breve**, mas ainda não está disponível e não tem data, capacidade ou política de acesso confirmadas.
- Uma API de inferência hospedada por terceiro (um exemplo chamado "Featherless" surgiu em uma versão anterior desta ADR) foi cogitada apenas como uma possível ponte temporária enquanto as duas opções acima não estão disponíveis — não como uma escolha avaliada ou confirmada. A própria proveniência desse nome no planejamento deste projeto não é clara (um rastreamento dirigido encontrou-o introduzido em uma única instrução conversacional, não em nenhum artefato prévio do repositório ou em uma decisão de sourcing confirmada), então esta ADR não nomeia nenhuma API de terceiro específica como adotada, nem mesmo como candidata principal. Ela é registrada aqui apenas como uma *categoria* de opção (qualquer API de inferência hospedada), a ser revisitada e nomeada concretamente só quando de fato avaliada.

**Motivação e urgência.** O desenvolvimento precisa de um caminho concreto de inferência remota para começar a exercitar a etapa de geração de candidatos do HARNESS6G de ponta a ponta — sem isso, a etapa de geração do harness permanece uma abstração não testada. Como nenhum dos três caminhos acima está atualmente disponível e confirmado ao mesmo tempo, a contribuição útil desta ADR agora **não** é "escolher um provedor", mas **"construir a fronteira de modo que qualquer caminho que se torne real primeiro possa ser plugado sem reescrever a orquestração do HARNESS6G."** Essa fronteira é a decisão real desta ADR.

**Uma distinção necessária que esta ADR preserva:** o Capítulo 4 da proposta (arquitetura conceitual do HARNESS6G: papéis, responsabilidades, fluxo de dados entre geração/execução/avaliação) não é o mesmo documento que o Capítulo 5 (a metodologia de avaliação: pacotes de teste protegidos, critérios de aceitação, como um candidato terminal é julgado). Esta ADR não toca diretamente em nenhum dos dois — é uma decisão sobre *o formato da camada abaixo das definições de papéis do Capítulo 4 que eventualmente alcançará um backend de inferência concreto*, ortogonal ao protocolo de avaliação do Capítulo 5. Qualquer que seja o caminho de inferência eventualmente usado, ele não deve exigir reescrever os papéis do Capítulo 4, a metodologia de avaliação do Capítulo 5, ou o próprio código de orquestração do HARNESS6G — apenas um pequeno cliente específico do provedor.

## Decisão

**Nenhum provedor de inferência é adotado por esta ADR.** O que é decidido é a arquitetura que mantém a escolha eventual substituível, e o status honesto de cada opção em consideração.

1. **Separação preservada: Radio Scheduler vs. HARNESS6G vs. provedor de inferência.** O Radio Scheduler (`domain`, `scenario_generator`, `scheduling_interface`, `reference_implementations`, `simulation_loop`, `benchmark`) permanece o ambiente experimental e não é tocado por esta decisão. A lógica de coordenação do HARNESS6G (`src/radio_scheduler/harness6g/`) é uma camada distinta que *consome* um provedor de inferência, mas nunca deve ser reescrita para acomodar as particularidades de um provedor específico. Qualquer cliente de inferência — seja ele eventualmente falando com um OTel 2.0 hospedado em HPC, uma instalação local do OTel 2.0 corrigida, ou uma API de terceiro hospedada — pertence ao seu próprio subpacote, provisoriamente `src/radio_scheduler/inference_providers/`, nunca incorporado aos próprios arquivos de orquestração do `harness6g`, e nunca importado pelos módulos do Radio Scheduler listados acima (a mesma disciplina de dependência de mão única que a ADR-011 já estabeleceu para o próprio `harness6g`).

2. **Independência da arquitetura em relação ao provedor.** O formato de integração é um objeto de configuração mais uma função de invocação de assinatura fixa — `(prompt, context, timeout_seconds) -> InvocationResult`, reaproveitando o tipo `InvocationResult` já definido em `src/radio_scheduler/baseline/runner.py` — de modo que a orquestração do HARNESS6G chama um *callable injetado*, nunca o SDK, sistema de submissão de job, ou formato de requisição de um provedor específico diretamente. Isso espelha o padrão que `src/radio_scheduler/baseline/configuration.py` e `runner.py` já usam para o baseline do Claude Code, desenhado explicitamente para que um novo par configuração/invocação possa ser adicionado "sem mudar tarefa, interface ou critérios de avaliação." O mesmo formato serve igualmente a um cliente de submissão de job em HPC, um cliente de processo local, ou um cliente de API HTTP — a escolha eventual entre as três opções abaixo só muda qual módulo concreto implementa essa única assinatura de função.

3. **Credenciais de autenticação/acesso, qualquer que seja sua forma (chave de API, token de alocação de HPC, credenciais SSH), são lidas exclusivamente de variáveis de ambiente ou mecanismo equivalente fora de banda, nunca aceitas como argumento de função de fora do módulo cliente, nunca impressas, registradas em log, ou serializadas em qualquer registro `evidence/*.json`.** Isso se aplica uniformemente independente de qual opção abaixo for eventualmente escolhida.

4. **Nenhuma dependência nova é adicionada por esta ADR.** Qualquer cliente futuro permanece dentro da política stdlib-only deste projeto (ADR-004), a menos que um requisito confirmado e concreto (do provedor eventualmente escolhido) demonstre o contrário — isso seria sua própria ADR de acompanhamento.

## Opções em consideração (nenhuma adotada; cada uma registrada com seu status real)

| Opção | Status | O que precisaria ser verdade para avançar |
|---|---|---|
| **A. HPC institucional** | Esperada em breve; ainda não disponível. Sem data, capacidade ou política de acesso confirmadas. | Alocação concedida; mecanismo de acesso/fila/submissão de job entendido; confirmação de que o OTel 2.0 pode de fato ser implantado e rodar dentro das restrições daquele ambiente. |
| **B. Execução local do OTel 2.0** | Já tentada; atualmente falha. Causa raiz (limitação de hardware vs. problema corrigível de configuração/dependência) ainda não diagnosticada. | Um diagnóstico de por que não roda hoje — esta ADR não presume que a causa é um hardware irresolúvel, nem que é uma correção trivial; é explicitamente desconhecida até ser investigada. |
| **C. Uma API de inferência hospedada por terceiro** (categoria apenas; nenhum provedor específico nomeado ou adotado) | Não avaliada. Nenhum detalhe técnico, precificação, ou disponibilidade de nenhuma API específica foi confirmado. O único nome cogitado anteriormente ("Featherless") entrou no planejamento deste projeto sem uma origem rastreável e confirmada e não é tratado como uma decisão. | Um provedor específico identificado e avaliado (documentação oficial revisada, precificação/disponibilidade/detalhes de API confirmados), somente se as opções A e B permanecerem indisponíveis por um prazo que justifique uma ponte temporária. |

Por causa da decisão de independência arquitetural acima (item 2), espera-se que qualquer que seja a opção que se torne viável primeiro exija apenas um novo par configuração/invocação em `inference_providers/`, não uma mudança na lógica de orquestração do HARNESS6G — essa expectativa é, ela mesma, parte do que esta ADR compromete, e está listada nos Critérios de validação.

## Itens abertos — não resolvidos por esta ADR

- **Para a Opção A:** cronograma de alocação de HPC, capacidade, mecanismo de acesso, e se os requisitos de recurso do OTel 2.0 cabem naquele ambiente — tudo não confirmado.
- **Para a Opção B:** a causa real da falha de execução local — não confirmada e não diagnosticada por esta ADR. (Uma investigação de acompanhamento, não este documento, é o próximo passo correto se a Opção B for perseguida.)
- **Para a Opção C:** nenhum provedor específico, endpoint, identificador de modelo, formato de payload, esquema de autenticação, limite de taxa, precificação, ou garantia de disponibilidade foi confirmado para nenhuma API de terceiro hospedada. Nenhum nome de provedor deve ser tratado como decidido até que um seja de fato avaliado contra esses critérios.

## Riscos

- **Opção A (HPC):** risco de cronograma — "em breve" não é uma data confirmada; o desenvolvimento pode permanecer bloqueado nesse caminho por mais tempo do que esperado. A política institucional (limites de alocação, filas, regras de uso aceitável) é desconhecida e pode restringir como o OTel 2.0 de fato roda mesmo depois que o acesso existir.
- **Opção B (local):** risco de gastar esforço diagnóstico em uma limitação de hardware que não pode ser resolvida sem um upgrade de máquina — esta ADR explicitamente não presume esse resultado, mas é uma possibilidade real que o pesquisador deveria pesar antes de investir tempo significativo.
- **Opção C (API hospedada, qualquer que seja o provedor):** custo (provavelmente uma API paga, sem orçamento aprovado), disponibilidade (dependência de terceiro fora do controle deste projeto), e reprodutibilidade (a versão/configuração de serviço de um modelo hospedado remotamente pode mudar com o tempo sem um incremento de versão visível, em tensão com os compromissos de reprodutibilidade deste projeto, ex.: o contrato de determinismo com seed do `scenario_generator`, ADR-007). Um risco adicional, de gestão de projeto, específico desta opção: um nome de provedor chegar a esta ADR sem uma origem confirmada é, em si, um sinal de que esse caminho precisa de mais rigor antes de ser tratado como real, não de menos.

## Consequências

**Positivas:**
- A decisão de independência arquitetural (item 2) significa que o desenvolvimento da etapa de geração de candidatos do HARNESS6G pode avançar — construindo e testando a fronteira `inference_providers` e um callable de invocação stubado/falso — sem esperar que a Opção A, B, ou C seja resolvida.
- Reaproveita um padrão já comprovado (`baseline/configuration.py` + `runner.py`) em vez de inventar um novo, mantendo o código consistente.
- Evita ancorar prematuramente o projeto a um provedor não avaliado (o risco específico que motivou esta reescrita).

**Negativas / adiadas:**
- Nenhum código deste repositório muda como resultado direto desta ADR; o próximo passo de implementação concreto se limita à fronteira agnóstica de provedor (formato de configuração/invocação, testes com um callable stubado) — um cliente real e funcional para qualquer uma das Opções A/B/C ainda exige que os itens abertos daquela opção sejam resolvidos primeiro.
- Esta ADR não diz ao pesquisador qual opção perseguir a seguir, ou em que ordem — isso permanece uma decisão aberta (ver Critérios de validação e a lista de questões abertas do relatório final).
- Contabilidade de recurso/custo além do timeout de tempo de relógio (tokens, taxa de requisição, limites de job de HPC, tetos monetários) não é modelada hoje por `TaskSpec.StoppingPolicy`/`ResourcePolicy` e é nomeada aqui como trabalho futuro necessário, ainda não projetado, e provavelmente terá aparência diferente dependendo de qual opção for eventualmente escolhida.

## Critérios de validação

- `src/radio_scheduler/inference_providers/`, uma vez implementado, não contém nenhuma importação de `domain`, `scheduling_interface`, `reference_implementations`, `simulation_loop` ou `benchmark` que aponte de volta para ele (`grep -rl "inference_providers" src/radio_scheduler/domain src/radio_scheduler/scheduling_interface src/radio_scheduler/reference_implementations src/radio_scheduler/simulation_loop src/radio_scheduler/benchmark` não retorna nada).
- Qualquer credencial (chave de API, token de HPC, ou equivalente) usada em desenvolvimento ou teste é lida somente de uma variável de ambiente ou mecanismo equivalente fora de banda, nunca aparece em um arquivo commitado, fixture de teste, log, ou registro `evidence/*.json`.
- Uma futura função de invocação para a opção que for escolhida primeiro tem uma assinatura intercambiável com a de `default_invoke_claude_code` em todo ponto de chamada que hoje aceita um callable `invoke_agent` injetado, sem modificar o código-fonte de `run_baseline` nem de `run_harness6g` — demonstrando a independência arquitetural afirmada no item 2.
- Nenhum teste automatizado faz requisição a nenhum provedor externo real (submissão de job em HPC ou API hospedada); os testes exercitam apenas um callable de invocação stubado/falso (espelhando o padrão já existente em `tests/test_baseline.py`).
- O status desta ADR só é revisitado (aceita, substituída, ou rejeitada) depois que os orientadores de tese a tiverem revisado e depois que pelo menos uma das Opções A/B/C tiver um caminho concreto e confirmado adiante — ela não deve ser silenciosamente tratada como definitiva, e nenhum provedor específico deve ser nomeado como "a" escolha até que esta ADR (ou uma sucessora) seja explicitamente atualizada para refletir isso.

## Documentos relacionados

- [`ADR-004`](ADR-004-implementation-language-and-tooling.md) — a política stdlib-only dentro da qual o escopo desta decisão permanece.
- [`ADR-011`](ADR-011-harness6g-namespace-and-boundary.md) — o precedente de dependência de mão única que esta ADR estende para um futuro subpacote `inference_providers`.
- [`src/radio_scheduler/baseline/README.md`](../../../src/radio_scheduler/baseline/README.md) e [`runner.py`](../../../src/radio_scheduler/baseline/runner.py) — o padrão de configuração/invocação já existente que o formato desta decisão espelha.
- [`docs/design.md`](../../design.md) §3 — a arquitetura do HARNESS6G, sobre a qual a fronteira de independência de provedor desta ADR se assenta sem alterá-la.
- [`docs/proposal-traceability.md`](../../proposal-traceability.md) — rastreia "qualificar e conectar um modelo especializado (ex.: OTel 2.0)" como um item aberto e dependente de decisão; esta ADR registra a fronteira que qualquer caminho eventual precisa satisfazer, sem encerrar a escolha.
