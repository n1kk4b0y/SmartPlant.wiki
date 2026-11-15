# SmartPlant — Plano do Projeto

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

O sistema será desenvolvido considerando os seguintes módulos:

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

**Requisitos contemplados:**

| Requisito | Descrição |
|---|---|
| RF01 | Cadastro de usuários e credenciais de acesso |
| RF02 | Cadastro e edição de espaços verdes |
| RF03 | Associação de participantes aos espaços e definição de papéis |
| RF04 | Cadastro inicial de atividades e programação simplificada de regas |
| RF05 | Disponibilização da tela Minhas Tarefas |
| RF06 | Registro da conclusão de tarefas |

**Tarefas previstas:**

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

**Entrega esperada:**

Primeira versão funcional do SmartPlant, permitindo cadastrar usuários, organizar espaços verdes, vincular participantes, atribuir atividades e registrar sua conclusão.

**Critério de conclusão da release:**

O fluxo principal deverá funcionar de ponta a ponta, respeitando as permissões de acesso e mantendo os registros das atividades realizadas.

---

### 3.2 Release 2 — Evolução das funcionalidades

A Release 2 será dividida em duas sprints, com o objetivo de ampliar os recursos disponíveis e melhorar o acompanhamento das atividades.

#### Sprint 1R2 — Evolução da agenda e das regas

**Duração:** 1 semana

**Requisitos contemplados:**

- RF04 — Evolução da programação de atividades e regas.
- RF07 — Edição e cancelamento de atividades e rotinas de rega.

**Tarefas previstas:**

1. Aprimorar a programação de regas recorrentes.
2. Implementar o controle individual das ocorrências de rega.
3. Permitir a edição de atividades cadastradas.
4. Implementar o cancelamento de atividades e rotinas.
5. Preservar o histórico de atividades e ocorrências.
6. Testar as alterações na agenda e no controle de regas.

**Entrega esperada:**

Agenda aprimorada, com controle individual das ocorrências de rega, possibilidade de edição e cancelamento e preservação do histórico.

#### Sprint 2R2 — Comunicação e monitoramento

**Duração:** 1 semana

**Módulos contemplados:**

- M5 — Comunicação e lembretes.
- M6 — Monitoramento, histórico e indicadores.

**Tarefas previstas:**

1. Implementar avisos internos sobre novas atribuições.
2. Implementar comunicados direcionados aos participantes de um espaço.
3. Desenvolver consulta ao histórico de atividades.
4. Implementar filtros por período, tipo, responsável e situação.
5. Exibir contagens de atividades previstas, concluídas, pendentes e atrasadas.
6. Apresentar informações básicas sobre regas previstas e realizadas.
7. Realizar testes das funcionalidades de comunicação e monitoramento.

**Entrega esperada:**

Versão ampliada do sistema, oferecendo comunicação interna, consulta ao histórico e indicadores básicos para acompanhamento dos espaços verdes.

---

### 3.3 Release 3 — Estabilização e consolidação

#### Sprint 1R3 — Testes, correções e finalização

**Duração:** 1 semana

**Objetivo:** consolidar as funcionalidades desenvolvidas nas releases anteriores, corrigindo defeitos e tratando possíveis dívidas técnicas.

**Tarefas previstas:**

1. Revisar os requisitos implementados e verificar sua rastreabilidade.
2. Corrigir defeitos identificados durante os testes.
3. Revisar as permissões de acesso de coordenadores e participantes.
4. Verificar a persistência e integridade dos registros.
5. Testar o fluxo completo de cadastro, atribuição e conclusão.
6. Verificar a responsividade das interfaces.
7. Melhorar pontos de usabilidade identificados pela equipe.
8. Revisar e atualizar a documentação técnica.
9. Realizar testes finais de aceitação do MVP.

**Entrega esperada:**

Versão consolidada do SmartPlant, com os requisitos previstos para o MVP implementados, testados e documentados.

**Critério de conclusão da release:**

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

Os seguintes documentos e recursos deverão permanecer vinculados ao planejamento:

| Artefato | Link |
|---|---|
| Repositório do projeto | https://github.com/n1kk4b0y/SmartPlant |
| Documentação técnica | [Inserir link do documento] |
| Especificação dos requisitos | [Inserir link da especificação] |
| Decisões arquiteturais | [Inserir link das decisões arquiteturais] |
| Matriz de rastreabilidade | [Inserir link da matriz] |
| Quadro Kanban | [Inserir link do GitHub Projects] |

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

O acompanhamento da execução será realizado por meio do GitHub Projects, utilizando um quadro Kanban associado ao repositório SmartPlant.

As tarefas serão registradas como GitHub Issues, relacionadas aos requisitos funcionais e identificadas conforme a release e a sprint correspondentes.

O quadro deverá utilizar os seguintes estados:

- **TO DO:** tarefas planejadas e ainda não iniciadas.
- **DOING:** tarefas em execução.
- **DONE:** tarefas concluídas e verificadas.

Cada tarefa deverá possuir uma descrição objetiva, requisito relacionado, release, sprint, responsável quando definido e critérios de conclusão.

O planejamento será atualizado sempre que ocorrerem mudanças relevantes no escopo, nas prioridades ou na distribuição das atividades.

Uma tarefa somente será considerada concluída quando os critérios de aceitação definidos em sua Issue forem atendidos.

---

## 8. Controle de Atualizações

| Versão | Descrição | Responsáveis |
|---|---|---|
| 1.0 | Elaboração inicial do Plano do Projeto e distribuição das releases e sprints | Equipe SmartPlant |
| 1.1 | Atualizações de planejamento e acompanhamento das sprints | A definir |
| 1.2 | Consolidação das entregas e atualização final | Equipe SmartPlant |
