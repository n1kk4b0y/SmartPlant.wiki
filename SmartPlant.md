[Plano do projeto](https://github.com/n1kk4b0y/SmartPlant/wiki) · [Abrir o SmartPlant](https://smartplant-ifrj.vercel.app/) · [Testes](https://github.com/n1kk4b0y/SmartPlant/wiki/Testes) · [Kanban](https://github.com/users/n1kk4b0y/projects/4)

O SmartPlant reúne as hortas e os jardins do IFRJ Campus Niterói. Para saber quem cuida de uma horta, abra **Espaços verdes**, encontre o cartão e selecione **Ver espaço**. A ficha reúne localização, culturas, coordenação, membros, atividades, rotinas e ocorrências de rega.

## Acesso e perfis

O Supabase Auth autentica a conta. A função `smartplant_profile` consulta o perfil autorizado. O cadastro em **Pessoas** registra o participante. A conta de acesso e a autorização dependem de configuração própria. **Primeiro acesso** orienta o cadastro do proprietário. Se a conta não tiver perfil habilitado, a equipe responsável deve revisar o vínculo antes de conceder acesso.

| Perfil | Ações disponíveis na interface |
|---|---|
| Proprietário ou administrador | Gerenciar pessoas, espaços, participações, atividades, rotinas e ocorrências. |
| Coordenador | Gerenciar participações, atividades, rotinas e ocorrências. Consultar pessoas e espaços. A permissão para cadastrar espaços diverge da HU03. |
| Bolsista | Aceitar ou concluir atividades conforme a situação e concluir regas pendentes ou atrasadas. |
| Voluntário | Aceitar ou concluir atividades conforme a situação e consultar regas. |

Essas são as opções exibidas pela interface. As políticas de segurança por linha (RLS) do PostgreSQL controlam o acesso aos registros. A suíte com o serviço real verificou autenticação e leitura. A autorização de escrita por perfil requer validação em homologação.

## Como acompanhar uma horta

1. **Visão geral.** Consulte espaços, membros ativos, atividades pendentes e regas em aberto. A contagem de membros considera pessoas distintas. A de regas inclui ocorrências atrasadas e pendentes.
2. **Pessoas e Participações.** Confira se a pessoa já está cadastrada. Com permissão de gestão, use **+ Membro** na ficha do espaço ou abra **Participações**. Selecione a pessoa, o espaço e o papel. Confira a situação e a data de início.
3. **Atividades.** Filtre por espaço ou pesquise pelo título. Uma atividade pendente oferece **Aceitar**. Depois do aceite, a ação passa a **Concluir**. Itens concluídos ou cancelados deixam de oferecer o avanço. A lista é geral e ainda não separa tarefas por responsável.
4. **Rotinas de rega.** Consulte quais dias, turno e orientações se aplicam ao espaço. A rotina define a frequência e cada ocorrência representa uma data prevista.
5. **Ocorrências de rega.** Confira a data antes de concluir. Ao registrar a rega de um dia, as demais conservam a própria situação. A coleta obrigatória de descrição e data efetiva ainda está pendente na HU07.

### Exemplo reproduzível com dados fictícios

No cenário local, Ana coordena a Horta Solar e Bia participa como bolsista. Em **Atividades**, buscar **couve** reduz quatro registros a **Plantar couve**. O [CT33](https://github.com/n1kk4b0y/SmartPlant/blob/main/smart_plant/tests/ao-vivo.spec.js) reproduz essa busca. O CT21 verifica o aceite e o CT25 confere que a conclusão da rega de 16/12 mantém a de 21/12 pendente. Veja [como executar no Playwright](https://github.com/n1kk4b0y/SmartPlant/wiki/Testes).

## Arquitetura e modelo de dados

A [interface React](https://github.com/n1kk4b0y/SmartPlant/blob/main/smart_plant/src.jsx) usa JavaScript e Vite. O [componente de acesso](https://github.com/n1kk4b0y/SmartPlant/blob/main/smart_plant/Auth.jsx) usa o Supabase Auth. O cliente consulta o PostgreSQL pela API do Supabase e relê os registros após a gravação. Se uma atividade mudar entre a consulta e o aceite, a atualização verifica o identificador e a situação anterior para evitar sobrescrever a mudança.

| Tabela | O que representa |
|---|---|
| `usuarios` | Pessoas e seus dados de vínculo institucional. |
| `espacos_verdes` | Hortas e jardins, com referência à pessoa que coordena cada espaço. |
| `participacoes_espaco` | Relação muitos para muitos entre pessoas e espaços. A combinação de pessoa, espaço e papel é única. |
| `atividades_pontuais` | Tarefas vinculadas a um espaço, com data, prioridade e situação. |
| `rotinas_rega` | Programação de regas para um espaço. |
| `ocorrencias_rega` | Datas e situações individuais de cada rotina. |

[Esquema SQL](https://github.com/n1kk4b0y/SmartPlant/blob/main/database/Script%20de%20Implementacao.sql) · [Modelo relacional](https://github.com/n1kk4b0y/SmartPlant/blob/main/modelos/modelo_relacional_uml.png) · [Diagramas](https://github.com/n1kk4b0y/SmartPlant/tree/main/modelos) · [Configuração e execução](https://github.com/n1kk4b0y/SmartPlant/blob/main/smart_plant/README.md)

## Demonstração e segurança

A execução comum com `npm run dev` aponta para a base principal. Para demonstrar cadastros, edições ou mudanças de situação, prefira os testes locais com dados descartáveis. Mantenha credenciais, sessões e capturas com dados pessoais fora da Wiki.

Consulte o [plano e os limites do MVP](https://github.com/n1kk4b0y/SmartPlant/wiki) e as [dívidas técnicas](https://github.com/n1kk4b0y/SmartPlant/blob/main/D%C3%ADvidas%20t%C3%A9cnicas).