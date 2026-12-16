# SmartPlant — Plano do Projeto

[Aplicação publicada](https://smartplant-ifrj.vercel.app/) · [Guia do sistema](https://github.com/n1kk4b0y/SmartPlant/wiki/SmartPlant) · [Testes](https://github.com/n1kk4b0y/SmartPlant/wiki/Testes) · [Kanban](https://github.com/users/n1kk4b0y/projects/4) · [Código](https://github.com/n1kk4b0y/SmartPlant)

O SmartPlant ajuda a equipe do IFRJ Campus Niterói a identificar quem participa de cada horta, quais atividades ainda precisam de atenção e quais regas já foram concluídas.

## Situação em 16/12/2026

| Área | O que a equipe pode demonstrar | Limites da versão |
|---|---|---|
| Contas e vínculos | Login, consulta por perfil e participação em espaços. | Cadastrar uma pessoa e autorizar uma conta são operações separadas. |
| Espaços verdes | Painel, ficha da horta, cadastro e edição por administrador. | O coordenador gerencia participações e atividades. A criação de espaços diverge da HU03 (CT17). |
| Agenda | Busca, filtro por espaço, aceite e conclusão por situação. | A listagem é geral. Atribuição individual e a tela pessoal “Minhas Tarefas” são evoluções. |
| Regas | Rotina recorrente e acompanhamento por data. | A conclusão ainda permite omitir a descrição e a data efetiva da HU07 (CT29). |
| Indicadores e evidências | Contadores do painel e registros de execução dos testes. | Fotos de campo, notificações, conquistas e relatórios avançados seguem no planejamento. |

**Testes de sistema.** Na [rodada de 15/12](https://github.com/n1kk4b0y/SmartPlant/blob/main/tests/RELATORIO.md), 31 de 33 casos passaram. Os seis testes unitários passaram e são contabilizados separadamente. A equipe executou a interface localmente em 29 cenários controlados e em quatro cenários de leitura com o Supabase real.

**Versões.** Na conferência de 16/12, a Vercel servia uma versão anterior às validações de nome em branco e área máxima testadas na [versão do repositório](https://github.com/n1kk4b0y/SmartPlant/commit/9ce84390308959b19f41adfef1f899ca68b8c2fd). Para repetir esses testes, use o [guia de execução](https://github.com/n1kk4b0y/SmartPlant/blob/main/tests/README.md) com a pasta `smart_plant`.

As seções de releases e sprints registram o planejamento da disciplina. A tabela acima indica o que se pode demonstrar nesta revisão.

## 1. Identificação do Projeto

**Nome:** SmartPlant — Sistema Web para Gestão dos Espaços Verdes do IFRJ Campus Niterói

**Curso:** Bacharelado em Engenharia da Computação

**Disciplina:** Engenharia de Software — Projeto Integrador

**Semestre:** 2026.2

**Repositório:** https://github.com/n1kk4b0y/SmartPlant

### 1.1 Objetivo geral do MVP

Desenvolver um sistema Web responsivo para centralizar a gestão dos espaços verdes do IFRJ Campus Niterói, permitindo organizar participantes, cadastrar hortas e jardins, distribuir atividades, programar regas e acompanhar a execução das tarefas.

O MVP deverá oferecer um fluxo funcional que contemple desde o cadastro e a organização dos espaços até a atribuição, execução e conclusão das atividades.

### 1.2 Solução proposta

O SmartPlant pretende solucionar as dificuldades de organização e acompanhamento das atividades realizadas nas hortas e jardins do IFRJ Campus Niterói.

A solução permitirá que coordenadores gerenciem os espaços verdes e seus participantes, enquanto os colaboradores poderão consultar suas tarefas, confirmar atribuições e registrar atividades concluídas.

O planejamento considera os seguintes módulos.

- **M1 — Contas, vínculos e permissões:** cadastro e autenticação de usuários e gerenciamento de permissões.
- **M2 — Espaços verdes e participantes:** cadastro de hortas e jardins e gerenciamento dos participantes vinculados.
- **M3 — Agenda e programação de regas:** criação de atividades e programação de regas.
- **M4 — Execução e evidências:** consulta, aceite e conclusão de tarefas.
- **M5 — Comunicação e lembretes:** avisos e comunicados internos.
- **M6 — Monitoramento e indicadores:** histórico, filtros e acompanhamento das atividades.
- **M7 — Engajamento e reconhecimento:** sistema de pontos, selos e conquistas, previsto para evolução futura.

---

## 2. Organização do Desenvolvimento

O desenvolvimento será organizado em três releases, distribuídas em quatro sprints, totalizando cinco semanas de trabalho.

A Release 1 terá duração de duas semanas e deverá entregar a primeira versão funcional do MVP. A Release 2 será composta por duas sprints de uma semana cada, destinadas à ampliação das funcionalidades. A Release 3 terá uma sprint de uma semana, voltada à estabilização e consolidação da solução.

### 2.1 Cronograma geral

| Release | Sprint | Duração | Objetivo |
|---|---|---|---|
| Release 1 | Sprint R1 | 2 semanas | Construção do fluxo principal do MVP |
| Release 2 | Sprint 1R2 | 1 semana | Evolução da agenda e das regas |
| Release 2 | Sprint 2R2 | 1 semana | Comunicação e monitoramento |
| Release 3 | Sprint 1R3 | 1 semana | Correções, testes e consolidação |
| **Total** | **4 sprints** | **5 semanas** | **Entrega do MVP** |

---

## 3. Planejamento das Releases e Sprints

### 3.1 Release 1 — Primeira versão funcional

**Duração:** 2 semanas  
**Sprint:** Sprint R1

**Objetivo:** implementar a estrutura fundamental do sistema e disponibilizar o fluxo principal de gerenciamento dos espaços verdes e das atividades.

**Requisitos previstos**

| Requisito | Descrição |
|---|---|
| RF01 | Cadastro de usuários e credenciais de acesso |
| RF02 | Cadastro e edição de espaços verdes |
| RF03 | Associação de participantes aos espaços e definição de papéis |
| RF04 | Cadastro inicial de atividades e programação simplificada de regas |
| RF05 | Disponibilização da tela Minhas Tarefas |
| RF06 | Registro da conclusão de tarefas |
| RF07 | Registro de ciência ou aceite de tarefa |

**Tarefas previstas**

1. Preparar e organizar a estrutura inicial do projeto.
2. Implementar o cadastro e a autenticação de usuários.
3. Implementar os papéis de coordenador e participante.
4. Desenvolver o cadastro, a consulta e a edição dos espaços verdes.
5. Implementar o vínculo de participantes aos espaços.
6. Desenvolver o cadastro de atividades pontuais.
7. Implementar o cadastro inicial de regas e suas ocorrências.
8. Desenvolver a tela Minhas Tarefas.
9. Implementar o aceite e a conclusão das atividades.
10. Realizar testes de integração do fluxo principal.

**Entrega esperada**

Primeira versão funcional do SmartPlant, permitindo cadastrar usuários, organizar espaços verdes, vincular participantes, atribuir atividades e registrar sua conclusão.

**Critério de conclusão da release**

O fluxo principal deverá funcionar de ponta a ponta, respeitando as permissões de acesso e mantendo os registros das atividades realizadas.

---

### 3.2 Release 2 — Evolução das funcionalidades

A Release 2 será dividida em duas sprints, com o objetivo de ampliar os recursos disponíveis e melhorar o acompanhamento das atividades.

#### Sprint 1R2 — Evolução da agenda e das regas

**Duração:** 1 semana

**Requisitos contemplados:**

- RF04 — Evolução da programação de atividades e regas.
- RF07 — Registro de ciência ou aceite da tarefa, conforme a matriz de requisitos.
- A edição e o cancelamento de atividades e rotinas complementam a agenda.

**Tarefas previstas**

1. Aprimorar a programação de regas recorrentes.
2. Implementar o controle individual das ocorrências de rega.
3. Permitir a edição de atividades cadastradas.
4. Implementar o cancelamento de atividades e rotinas.
5. Preservar o histórico de atividades e ocorrências.
6. Testar as alterações na agenda e no controle de regas.

**Entrega esperada**

Agenda aprimorada, com controle individual das ocorrências de rega, possibilidade de edição e cancelamento e preservação do histórico.

#### Sprint 2R2 — Comunicação e monitoramento

**Duração:** 1 semana

**Módulos contemplados:**

- M5 — Comunicação e lembretes.
- M6 — Monitoramento, histórico e indicadores.

**Tarefas previstas**

1. Implementar avisos internos sobre novas atribuições.
2. Implementar comunicados direcionados aos participantes de um espaço.
3. Desenvolver consulta ao histórico de atividades.
4. Implementar filtros por período, tipo, responsável e situação.
5. Exibir contagens de atividades previstas, concluídas, pendentes e atrasadas.
6. Apresentar informações básicas sobre regas previstas e realizadas.
7. Realizar testes das funcionalidades de comunicação e monitoramento.

**Entrega esperada**

Versão ampliada do sistema, oferecendo comunicação interna, consulta ao histórico e indicadores básicos para acompanhamento dos espaços verdes.

---

### 3.3 Release 3 — Estabilização e consolidação

#### Sprint 1R3 — Testes, correções e finalização

**Duração:** 1 semana

**Objetivo:** consolidar as funcionalidades desenvolvidas nas releases anteriores, corrigindo defeitos e tratando possíveis dívidas técnicas.

**Tarefas previstas**

1. Revisar os requisitos implementados e verificar sua rastreabilidade.
2. Corrigir defeitos identificados durante os testes.
3. Revisar as permissões de acesso de coordenadores e participantes.
4. Verificar a persistência e integridade dos registros.
5. Testar o fluxo completo de cadastro, atribuição e conclusão.
6. Verificar a responsividade das interfaces.
7. Melhorar pontos de usabilidade identificados pela equipe.
8. Revisar e atualizar a documentação técnica.
9. Realizar testes finais de aceitação do MVP.

**Entrega esperada**

Versão consolidada do SmartPlant, com os requisitos previstos para o MVP implementados, testados e documentados.

**Critério de conclusão da release**

As funcionalidades essenciais deverão estar operacionais, os defeitos críticos deverão estar corrigidos e a documentação deverá estar atualizada.

---

## 4. Priorização e Limites do MVP

A priorização seguirá as necessidades identificadas no documento de referência do projeto.

| Módulo | Prioridade | Planejamento |
|---|---|---|
| M1 — Contas, vínculos e permissões | Essencial | Release 1 |
| M2 — Espaços verdes e participantes | Essencial | Release 1 |
| M3 — Agenda e regas | Essencial | Releases 1 e 2 |
| M4 — Execução e evidências | Essencial | Release 1 |
| M5 — Comunicação e lembretes | Desejável | Release 2 |
| M6 — Monitoramento e indicadores | Desejável | Release 2 |
| M7 — Engajamento e reconhecimento | Futuro | Fora do MVP |

As funcionalidades avançadas de integração com e-mail e WhatsApp, mapas, relatórios gerenciais completos e sistema de pontos e conquistas não fazem parte das entregas obrigatórias do MVP.

A implementação de fotografias nas tarefas será mantida como funcionalidade opcional, condicionada à disponibilidade de tempo e capacidade técnica da equipe.

---

## 5. Documentação e Artefatos do Projeto

| Assunto | Material |
|---|---|
| Uso e acesso | [Sistema publicado](https://smartplant-ifrj.vercel.app/) e [guia dos perfis e fluxos](https://github.com/n1kk4b0y/SmartPlant/wiki/SmartPlant) |
| Requisitos | [Histórias de usuário](https://github.com/n1kk4b0y/SmartPlant/blob/main/docs/Hist%C3%B3rias%20de%20Usu%C3%A1rio), [casos de uso](https://github.com/n1kk4b0y/SmartPlant/blob/main/docs/Casos%20de%20Uso) e [rastreabilidade](https://github.com/n1kk4b0y/SmartPlant/blob/main/docs/Rastreabilidade) |
| Documentação técnica | [Engenharia de Software](https://github.com/n1kk4b0y/SmartPlant/blob/main/docs/Documentacao_Tecnica_Projeto_Gestao_espaco_verde.docx) e [Banco de Dados II](https://github.com/n1kk4b0y/SmartPlant/blob/main/docs/Documentacao_Tecnica_Projeto_Integrador_BDII_Espa%C3%A7o_Verde.docx) |
| Arquitetura e dados | [Arquitetura do MVP](https://github.com/n1kk4b0y/SmartPlant/wiki/SmartPlant#arquitetura-e-modelo-de-dados), [modelos](https://github.com/n1kk4b0y/SmartPlant/tree/main/modelos) e [scripts de banco](https://github.com/n1kk4b0y/SmartPlant/tree/main/database) |
| Aplicação | [Código React](https://github.com/n1kk4b0y/SmartPlant/tree/main/smart_plant) e [execução local](https://github.com/n1kk4b0y/SmartPlant/blob/main/smart_plant/README.md) |
| Qualidade | [Wiki Testes](https://github.com/n1kk4b0y/SmartPlant/wiki/Testes), [casos de teste](https://github.com/n1kk4b0y/SmartPlant/blob/main/tests/CASOS.md), [matriz de testes](https://github.com/n1kk4b0y/SmartPlant/blob/main/tests/MATRIZ.md) e [relatório](https://github.com/n1kk4b0y/SmartPlant/blob/main/tests/RELATORIO.md) |
| Acompanhamento | [Quadro Kanban](https://github.com/users/n1kk4b0y/projects/4), [issues abertas](https://github.com/n1kk4b0y/SmartPlant/issues) e [dívidas técnicas](https://github.com/n1kk4b0y/SmartPlant/blob/main/D%C3%ADvidas%20t%C3%A9cnicas) |

---

## 6. Organização da Equipe

A equipe responsável pelo desenvolvimento do SmartPlant é composta por quatro integrantes do curso de Bacharelado em Engenharia da Computação.

| Integrante | Responsabilidade |
|---|---|
| Davi Marchon | Desenvolvimento e colaboração nas atividades do projeto |
| Pedro Rocha | Desenvolvimento e colaboração nas atividades do projeto |
| Fábio Costa | Desenvolvimento e colaboração nas atividades do projeto |
| Callebe Araujo | Desenvolvimento e colaboração nas atividades do projeto |

As responsabilidades específicas de cada tarefa serão definidas pela equipe durante o planejamento das sprints e registradas nas respectivas GitHub Issues.

Todos os integrantes poderão colaborar nas atividades de implementação, testes, documentação e revisão, conforme a necessidade do projeto.

---

## 7. Acompanhamento e Controle do Projeto

A equipe usa o [SmartPlant Project](https://github.com/users/n1kk4b0y/projects/4) para acompanhar as tarefas. Cada issue deve identificar o objetivo, o requisito ou dívida técnica, os critérios de conclusão, a release ou sprint quando aplicável e o responsável quando definido.

| Coluna no GitHub | Uso |
|---|---|
| Backlog | Demanda registrada para priorização. |
| Ready | Critérios definidos e trabalho pronto para começar. |
| In progress | Desenvolvimento em andamento. |
| In review | Entrega em conferência. |
| Done | Critérios da tarefa atendidos e verificados. |

O ciclo de testes está registrado nas issues de [planejamento](https://github.com/n1kk4b0y/SmartPlant/issues/10), [automação](https://github.com/n1kk4b0y/SmartPlant/issues/11), [execução](https://github.com/n1kk4b0y/SmartPlant/issues/12) e [documentação](https://github.com/n1kk4b0y/SmartPlant/issues/13). A conclusão dessas tarefas registra a execução da avaliação. As divergências de produto continuam documentadas no [relatório](https://github.com/n1kk4b0y/SmartPlant/blob/main/tests/RELATORIO.md).

---

## 8. Controle de Atualizações

| Versão | Descrição | Responsáveis |
|---|---|---|
| 1.0 | Elaboração inicial do Plano do Projeto e distribuição das releases e sprints | Equipe SmartPlant |
| 1.1 | Atualizações de planejamento e acompanhamento das sprints | A definir |
| 1.2 | Consolidação das entregas e atualização final | Equipe SmartPlant |
| 1.3 | 16/12/2026. Conferência do MVP, dos testes, dos links e do Kanban | Equipe SmartPlant |