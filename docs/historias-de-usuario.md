# n.Call — Histórias de Usuário: Escalas, Associação e Agenda

> Protótipo de validação. Todos os dados são **mock** (sem backend/API). Textos em pt-BR.
> Telas implementadas em `app.html` (menu **Escalas**) reutilizando o design system existente.

## Personas

- **Enfermeiro(a) responsável pela escala** (coordenador(a) / líder de plantão): cadastra os padrões de escala, associa profissionais e gerencia a agenda do dia a dia. É quem "caça" vagas abertas e faz ajustes rápidos no corre do plantão.
- **Enfermeiro(a) da equipe**: profissional que é alocado a uma escala e aparece na agenda.

## Convenções

- Formato: **Como** \<persona\>, **quero/preciso/gostaria de** \<ação\>, **para** \<benefício\>.
- Cada história tem **Critérios de aceite** verificáveis.
- Prioridade: `Must` (essencial), `Should` (importante), `Could` (desejável).

---

## Épico 1 — Cadastro de Escalas (CRUD)

> Uma **escala** é um *padrão recorrente* que define quem trabalha em qual turno e em quais dias (ex.: "Dia 1" = diurno nos dias ímpares; "Noite 2" = noturno nos dias pares).

### US-01 — Listar escalas cadastradas · `Must`
**Como** enfermeiro(a) responsável pela escala,
**quero** visualizar todas as escalas em uma tabela,
**para** ter uma visão geral dos padrões de plantão da equipe.

**Critérios de aceite**
- A tabela exibe as colunas: ID, Nome, Turno, Horário, Recorrência, Unidade/Setor, Status e Ações.
- O status é exibido como badge: **Ativa** (verde) ou **Inativa** (âmbar).
- O rodapé mostra a contagem no padrão "1 a N de N registros".
- O layout espelha exatamente o padrão da tela **Enfermeiros** (mesma toolbar, tabela e paginação).

### US-02 — Cadastrar uma nova escala · `Must`
**Como** enfermeiro(a) responsável pela escala,
**preciso** cadastrar uma nova escala informando turno, horário, recorrência, unidade e setores,
**para** montar a grade recorrente da equipe.

**Critérios de aceite**
- O botão azul **+ Cadastrar** abre um modal no mesmo padrão dos demais cadastros.
- Campos: **Nome**, **Turno** (Diurno/Noturno), **Horário início** e **Horário fim**, **Recorrência**, **Unidade**, **Setor(es)** e **Status**.
- Ao salvar, a escala aparece imediatamente na listagem e uma notificação de sucesso é exibida.
- O nome é obrigatório; ao menos um setor é obrigatório.

### US-03 — Definir a recorrência da escala · `Must`
**Como** enfermeiro(a) responsável pela escala,
**quero** escolher como a escala se repete (dias ímpares, dias pares, dias da semana ou todos os dias),
**para** representar fielmente o rodízio real da equipe.

**Critérios de aceite**
- As opções de recorrência são: **Dias ímpares**, **Dias pares**, **Dias da semana** e **Todos os dias**.
- Ao escolher **Dias da semana**, é exibida uma multisseleção de Dom a Sáb.
- Ao menos um dia precisa ser selecionado quando a recorrência é "Dias da semana".

### US-04 — Definir horário que caracteriza o turno · `Should`
**Como** enfermeiro(a) responsável pela escala,
**gostaria de** informar o horário de início e fim da escala,
**para** que o sistema saiba qual turno está "ativo agora".

**Critérios de aceite**
- Há campos separados de **Horário início** e **Horário fim**.
- Um texto de apoio explica que o horário define qual turno está ativo no momento.
- Escalas noturnas podem cruzar a meia-noite (ex.: 19:00–07:00).

### US-05 — Aplicar a escala a unidade e setores · `Should`
**Como** enfermeiro(a) responsável pela escala,
**preciso** indicar a unidade e o(s) setor(es) onde a escala se aplica,
**para** filtrar e organizar a agenda por local de atuação.

**Critérios de aceite**
- **Unidade** é uma seleção única (mock).
- **Setor(es)** é uma multisseleção (mock) — uma mesma escala pode valer para mais de um setor.

### US-06 — Editar uma escala existente · `Must`
**Como** enfermeiro(a) responsável pela escala,
**quero** editar uma escala já cadastrada,
**para** corrigir horários, recorrência ou setores quando a rotina muda.

**Critérios de aceite**
- O ícone de editar na linha abre o modal pré-preenchido com os dados da escala.
- Ao salvar, a listagem e a agenda refletem as mudanças.

### US-07 — Excluir uma escala · `Must`
**Como** enfermeiro(a) responsável pela escala,
**quero** excluir uma escala que não é mais usada,
**para** manter a lista limpa.

**Critérios de aceite**
- O ícone de excluir remove a escala da listagem.
- Profissionais que estavam associados a essa escala ficam sem escala.
- Uma notificação com **Desfazer** permite reverter a exclusão (restaurando a escala e as associações).

### US-08 — Ativar/Inativar uma escala · `Should`
**Como** enfermeiro(a) responsável pela escala,
**gostaria de** marcar uma escala como Ativa ou Inativa,
**para** preservar o histórico sem usá-la na grade atual.

**Critérios de aceite**
- Apenas escalas **Ativas** ficam disponíveis para associação a profissionais.
- Apenas escalas **Ativas** populam a agenda.

---

## Épico 2 — Associação de Escala ao Enfermeiro

### US-09 — Associar uma escala a um profissional · `Must`
**Como** enfermeiro(a) responsável pela escala,
**preciso** associar uma escala ao cadastro de cada profissional,
**para** definir a escala regular daquele profissional.

**Critérios de aceite**
- O formulário de cadastro/edição de Enfermeiro possui o campo **Escala**.
- O campo lista apenas escalas com status **Ativa**.
- Por ora, **uma escala por profissional** (modelo preparado para múltiplas no futuro).

### US-10 — Turno derivado da escala · `Must`
**Como** enfermeiro(a) responsável pela escala,
**quero** que o turno do profissional venha automaticamente da escala associada,
**para** evitar digitação manual e inconsistências.

**Critérios de aceite**
- A coluna **Turno** da listagem de Enfermeiros reflete o turno da escala associada (não é digitado).
- No formulário, ao escolher a escala, o turno é exibido como campo somente leitura derivado.
- Profissional sem escala mostra "—" na coluna Turno.

### US-11 — Visualizar a escala na listagem de Enfermeiros · `Should`
**Como** enfermeiro(a) responsável pela escala,
**gostaria de** ver a escala associada na própria listagem de Enfermeiros,
**para** conferir rapidamente quem está em qual padrão.

**Critérios de aceite**
- A listagem de Enfermeiros exibe uma coluna **Escala** com o nome da escala associada.

---

## Épico 3 — Agenda de Escalas (calendário)

> A agenda é a visualização da escala no tempo: quem está escalado em cada dia, por setor, com ajustes rápidos do dia.

### US-12 — Visualizar a agenda mensal por setor · `Must`
**Como** enfermeiro(a) responsável pela escala,
**quero** ver um calendário mensal do setor selecionado,
**para** enxergar a ocupação de cada dia de relance.

**Critérios de aceite**
- Visão padrão é **mês**, em grade (Dom–Sáb, semanas em linhas).
- Um **filtro de setor** no topo controla o que o calendário mostra.
- Cada dia mostra de forma compacta a ocupação por turno (ex.: ☀ 2 · 🌙 2).
- O **dia de hoje** tem destaque visual.
- A agenda é montada a partir das **escalas recorrentes** cruzadas com os **profissionais associados**.

### US-13 — Alternar entre visão de mês e semana · `Should`
**Como** enfermeiro(a) responsável pela escala,
**gostaria de** alternar entre a visão mensal e semanal,
**para** focar no detalhe da semana quando necessário.

**Critérios de aceite**
- Há um seletor **Mês / Semana** (mês é o padrão).
- A visão semanal mostra os nomes dos profissionais escalados em cada dia.
- A navegação (anterior/próximo/hoje) respeita a visão atual.

### US-14 — Identificar dias com vaga aberta · `Must`
**Como** enfermeiro(a) responsável pela escala,
**preciso** identificar rapidamente os dias com vaga aberta (ausência/férias sem substituto),
**para** caçar e cobrir as lacunas da escala.

**Critérios de aceite**
- Dias com vaga aberta têm um indicador visual destacado (vermelho) na célula.
- A contagem de vagas do dia é visível.

### US-15 — Ver o time escalado de um dia · `Must`
**Como** enfermeiro(a) responsável pela escala,
**quero** clicar em um dia e ver os profissionais escalados naquele setor,
**para** saber quem está no plantão.

**Critérios de aceite**
- Ao clicar no dia, abre um modal com os profissionais **agrupados por turno** (Diurno/Noturno).
- Cada profissional aparece com **avatar (foto) + nome + categoria** (Enfermeira/Técnico).
- Cada profissional tem um **estado visual**: ativo, ausente, em férias ou vaga aberta.

### US-16 — Trocar um profissional no dia · `Must`
**Como** enfermeiro(a) responsável pela escala,
**preciso** trocar um profissional escalado por outro disponível,
**para** cobrir o turno quando alguém não pode trabalhar.

**Critérios de aceite**
- A ação "Trocar profissional" abre um seletor com profissionais disponíveis (não escalados naquele dia).
- Substitui o profissional na vaga.
- Permite escolher o **escopo** da alteração (ver US-20).

### US-17 — Marcar ausência e escalar substituto · `Must`
**Como** enfermeiro(a) responsável pela escala,
**quero** marcar um profissional como ausente no dia,
**para** registrar a falta — e, em seguida, escalar um substituto.

**Critérios de aceite**
- "Marcar ausente" registra a ausência do dia e gera uma **vaga aberta**.
- O fluxo oferece, na sequência, **escalar substituto** para a vaga.

### US-18 — Registrar férias com período · `Must`
**Como** enfermeiro(a) responsável pela escala,
**preciso** registrar o período de férias de um profissional (início/fim),
**para** que ele não apareça como ativo nesse período.

**Critérios de aceite**
- A ação "Férias" abre um seletor de **período (início/fim)**.
- No período, o profissional não conta como ativo e a vaga fica sinalizada.
- O fluxo permite sugerir um substituto (opcional).

### US-19 — Adicionar reforço/plantão extra · `Should`
**Como** enfermeiro(a) responsável pela escala,
**gostaria de** adicionar um profissional extra a um dia/turno,
**para** reforçar a equipe em dias de maior demanda.

**Critérios de aceite**
- A ação "Adicionar profissional" inclui um reforço naquele dia, com turno selecionável.
- O profissional adicionado aparece marcado como **Extra**.

### US-20 — Escolher o escopo da edição (este dia / seguintes / intervalo) · `Must`
**Como** enfermeiro(a) responsável pela escala,
**preciso** escolher se a alteração vale só para aquele dia, a partir dele, ou por um intervalo,
**para** controlar o impacto da mudança na escala recorrente (igual ao "este evento" vs "este e os seguintes" do Google Agenda).

**Critérios de aceite**
- Opções de escopo: **Somente neste dia** (padrão) · **Neste dia e nos seguintes** · **Por intervalo de dias** (de/até).
- "Somente neste dia" cria exceção apenas naquela data; os demais dias seguem a recorrência.
- "Neste dia e nos seguintes" altera a base recorrente a partir da data.
- "Por intervalo" aplica a alteração entre uma data inicial e final.
- Disponível para **Trocar**, **Marcar ausente** e **Adicionar profissional**.

### US-21 — Desfazer uma alteração rápida · `Should`
**Como** enfermeiro(a) responsável pela escala,
**gostaria de** desfazer a última alteração logo após fazê-la,
**para** corrigir um engano sem fricção no corre do plantão.

**Critérios de aceite**
- Após cada alteração, é exibida uma notificação (toast) com botão **Desfazer**, em vez de modal de confirmação.
- "Desfazer" reverte a alteração e atualiza o calendário e o modal do dia.

---

## Fora de escopo neste protótipo

Não implementados (intencionalmente): dimensionamento de equipe, banco de horas, interjornada, adicional noturno, carga horária, folga/férias com workflow de aprovação. A **folga** já está embutida no padrão recorrente da escala.
