# n.Call — Contexto Técnico (Escalas, Associação e Agenda)

> Documento para o desenvolvedor — pode ser colado como **contexto de projeto** em um assistente de IA.
> Descreve a arquitetura, o modelo de dados e os algoritmos das telas de **Escalas**, **associação no cadastro de Enfermeiros** e **Agenda (calendário)**.

---

## 1. Visão geral do projeto

- **Tipo:** protótipo PWA *front-end puro*. **Sem build, sem framework, sem backend/API.** Tudo em **HTML + CSS + JavaScript vanilla** (ES5/ES6, sem transpilação).
- **Idioma da UI:** Português do Brasil.
- **Dados:** 100% **mock**, mantidos em memória (arrays JS). Não há persistência — recarregar a página reseta o estado.
- **Como rodar:** abrir `index.html` no navegador (ou servir a pasta). Login: usuário `enfermeira`, senha `enfermeira@2026!!`.

### Estrutura de arquivos
```
/
├── index.html                 # Tela de login (auth via sessionStorage)
├── app.html                   # SPA principal (todas as telas + JS do módulo de escalas)
├── styles.css                 # Design system unificado (tokens + componentes)
├── sw.js                      # Service worker (shell PWA)
├── manifest.webmanifest
├── icons/
└── docs/
    ├── historias-de-usuario.md
    └── contexto-tecnico.md    # este arquivo
```

> O código das telas de Escalas/Agenda está **inline em `app.html`**, no bloco de `<script>` com o cabeçalho `// ===== Dados de referência (mock) =====`. O CSS correspondente está em `styles.css`, seções **16–18**.

---

## 2. Convenções do código (importante para gerar código compatível)

- **Funções globais** chamadas por `onclick=`/`onchange=` no HTML (não há módulos/bundler). Ao adicionar uma ação na UI, declare uma `function` global e referencie no atributo inline.
- **Sem dependências externas** além das fontes Google (Inter + Material Symbols). Não introduzir libs.
- **Escapar texto de usuário** com `escHtml(str)` antes de injetar via `innerHTML`.
- **Estilo visual:** sempre reutilizar os **tokens CSS** (variáveis `--*`) e as classes do design system. Não hardcodar cores fora dos tokens (exceto as poucas já existentes, ex.: `#B45309` para o tom "sol" do turno diurno, que tem override em dark mode).
- **Tema claro/escuro:** controlado por `document.documentElement[data-theme="dark"]`. Qualquer cor nova deve funcionar nos dois temas (use tokens).
- **Auth guard:** `app.html` redireciona para `index.html` se `sessionStorage.ncall_auth` não estiver setado.
- **Roteamento de páginas:** `showPage(id, navEl)` alterna `.page.active`. As páginas têm id `page-<nome>` (ex.: `page-escalas`).

---

## 3. Design system — tokens e componentes reutilizáveis

### Tokens (`:root` em `styles.css`)
- **Cores núcleo:** `--primary`, `--primary-light`, `--primary-dark`, `--surface`, `--background`, `--text-primary`, `--text-secondary`, `--border`.
- **Status/urgência:** `--emergency`, `--urgent`, `--moderate`, `--routine`, `--calling` (cada um com `*-bg`).
- **Tipografia:** `--font-family` (Inter).
- **Raios:** `--radius-sm|md|lg`. **Sombras:** `--shadow-sm|md|lg`.

### Componentes-chave (classes)
- **Tabela CRUD:** `.table-container` › `.table-responsive` › `table` (`th`/`td`) › `.pagination`. Coluna oculta no mobile: `.hide-mobile`.
- **Botões:** `.btn .btn-primary|.btn-ghost|.btn-secondary|.btn-danger`, `.btn-sm`; ícone-botão `.icon-btn` (com `data-tooltip`), variante `.icon-btn.danger`.
- **Badges de status:** `.status-pill .status-routine|.status-urgent|.status-moderate|.status-emergency|.status-active` (com `<span class="dot"></span>`).
- **Modal:** `.modal-backdrop` (+`.open`) › `.modal` › `.modal-header`/`.modal-body`/`.modal-footer`. Fechar com `.modal-close`.
- **Formulário:** `.form-group`, `.form-label`, `.form-input`, `.form-select`, `.form-hint`, `.form-textarea`.
- **Toolbar:** `.toolbar` › `.toolbar-group` / `.toolbar-divider`.
- **Toast:** `#toast` + `showToast(msg, undoFn?)`.

### Componentes adicionados por este módulo (seções 16–18 do `styles.css`)
- `.segmented` — controle segmentado (Lista/Agenda, Mês/Semana).
- `.chip-check-group` / `.chip-check` — multisseleção em chips (setores, dias da semana).
- `.form-row` — duas colunas (ex.: horário início/fim).
- `.form-derived` — campo somente-leitura derivado (turno).
- `.form-conditional` (+`.show`) — bloco que aparece condicionalmente.
- `.scope-choice` / `.scope-opt` — seletor de escopo da edição.
- `.calendar`, `.cal-weekdays`, `.cal-grid` (+`.cal-week`), `.cal-cell` (+`.cal-today`/`.cal-out`), `.cal-shift` (`-dia`/`-noite`), `.cal-vaga`, `.cal-names` — calendário.
- `.day-person`, `.row-menu` — linhas do modal do dia e menu de ações.
- `#toast .toast-undo` — botão Desfazer no toast.

---

## 4. Modelo de dados (mock, em memória)

Definido no `<script>` de `app.html`. Três coleções mutáveis + tabelas de referência.

### 4.1 Referências
```js
var UNIDADES = ['ALA A', 'ALA B'];
var SETORES  = ['Clínica Médica', 'UTI', 'Pronto-Socorro'];
var DIAS_SEMANA = ['Dom','Seg','Ter','Qua','Qui','Sex','Sáb']; // índice 0..6 = getDay()
```

### 4.2 Escalas — `escalasData[]`
```js
{
  id: Number,
  nome: String,              // ex.: 'Dia 1', 'Noite 2'
  turno: 'Diurno' | 'Noturno',
  inicio: 'HH:MM',           // ex.: '07:00'
  fim: 'HH:MM',              // ex.: '19:00' (pode cruzar a meia-noite: 19:00–07:00)
  recorrencia: 'impares' | 'pares' | 'semana' | 'todos',
  dias: Number[],            // usado só quando recorrencia==='semana' (índices 0..6)
  unidade: String,           // um de UNIDADES
  setores: String[],         // subconjunto de SETORES (multisseleção)
  status: 'Ativa' | 'Inativa'
}
```
Seed: `Dia 1` (Diurno, ímpares), `Dia 2` (Diurno, pares), `Noite 1` (Noturno, ímpares), `Noite 2` (Noturno, pares).

### 4.3 Enfermeiros — `enfermeirosData[]`
```js
{
  id: Number,
  nome: String,
  coren: String,
  cargo: String,             // 'Enfermeira' | 'Enfermeiro' | 'Técnica de Enfermagem' | 'Técnico de Enfermagem'
  escalaId: Number | null,   // associação 1:1 com escalasData (preparado p/ evoluir a N)
  status: 'Ativo' | 'Inativo'
}
```
- **Turno do profissional é derivado**: `escalaById(n.escalaId).turno`. Nunca armazenado no enfermeiro.
- **Categoria** (Enfermeira/Técnico) é derivada do `cargo` via `isTec(n)` (regex `/T[ée]cn/i`).

### 4.4 Exceções da agenda — `excecoes[]`
Sobrescrevem a recorrência em datas específicas. É o coração da Agenda.
```js
{
  data: 'YYYY-MM-DD',        // data (início, quando há intervalo)
  fim: 'YYYY-MM-DD',         // opcional: fim do intervalo/férias
  escopo: 'dia' | 'desde' | 'intervalo',   // (férias não usa escopo; usa data..fim)
  setor: String | null,      // null = aplica a todos os setores (ex.: ausência/férias)
  turno: 'Diurno' | 'Noturno',
  acao: 'trocar' | 'ausente' | 'ferias' | 'adicionar' | 'preencher',
  enfId: Number,             // alvo (quem foi trocado/ausente/férias) — conforme a ação
  substitutoId: Number,      // p/ trocar/ausente-com-substituto/ferias/preencher
  addId: Number              // p/ adicionar (reforço)
}
```

**Sequências de id:** `escalaSeq`, `enfSeq` (auto-incremento simples).

---

## 5. Algoritmo da agenda (como o calendário é montado)

Função central: **`scheduleFor(date, setor)`** → retorna `{ Diurno: Slot[], Noturno: Slot[] }`.

Onde `Slot = { enfId, escalaId?, estado: 'ativo'|'ausente'|'ferias', origem, vaga?: true }`.

Passos:
1. **Base recorrente:** para cada escala **Ativa** que (a) inclui `setor`, (b) aplica no dia (`escalaAplicaNoDia`), adiciona cada enfermeiro **Ativo** com `escalaId` correspondente ao turno da escala, como `{estado:'ativo', origem:'recorrente'}`.
2. **Exceções aplicáveis:** filtra `excecoes` por setor (ou `setor:null`) e por data conforme o escopo, e ordena por `data` e depois por **prioridade da ação** (`acaoPrio`: ausente/ferias `0` < trocar `1` < adicionar `2` < preencher `3`).
3. **Aplica cada exceção** (`applyExcecao`) mutando o resultado.

### `escalaAplicaNoDia(esc, date)`
- `impares`: `date.getDate() % 2 === 1`
- `pares`: `date.getDate() % 2 === 0`
- `todos`: sempre
- `semana`: `esc.dias.includes(date.getDay())`

### Janela de datas por escopo (no filtro de `scheduleFor`)
- `acao === 'ferias'`: aplica em `data <= key <= (fim||data)`
- `escopo === 'intervalo'`: aplica em `data <= key <= (fim||data)`
- `escopo === 'desde'`: aplica em `data <= key`
- caso contrário (`escopo === 'dia'`): aplica só em `data === key`

(`key = dateKey(date)` no formato `YYYY-MM-DD`.)

### `applyExcecao(x, result)` — efeito por ação
- **ausente / ferias:** remove `enfId` do turno; se `substitutoId` → adiciona substituto ativo; senão adiciona o próprio `enfId` como `{estado:'ausente'|'ferias', vaga:true}` (vaga aberta).
- **trocar:** remove `enfId`; adiciona `substitutoId` ativo (origem `troca`). Sem substituto → vira vaga.
- **adicionar:** inclui `addId` como `{estado:'ativo', origem:'extra'}` (se ainda não estiver).
- **preencher:** localiza o slot **vaga** com `enfId` e o substitui pelo `substitutoId` ativo (usado por "Escalar substituto").

### Contagens (para os badges das células)
- `countAtivos(arr)` = slots com `estado === 'ativo'` → número exibido em ☀/🌙.
- `countVagas(arr)` = slots com `vaga === true` → badge de vaga aberta.

---

## 6. Funções por responsabilidade (mapa rápido)

| Área | Funções |
|---|---|
| **Render tabelas** | `renderEscalas()`, `renderEnfermeiros()` |
| **Helpers** | `escHtml`, `pad`, `ymd`, `dateKey`, `parseKey`, `escalaById`, `enfById`, `isTec`, `iniciais`, `firstName`, `turnoText`, `turnoIcon`, `recorrenciaLabel`, `capitalize`, `categoriaLabel` |
| **Modal Escala (CRUD)** | `openEscalaModal`, `editEscala`, `closeEscalaModal`, `onRecorrenciaChange`, `saveEscala`, `deleteEscala`, `buildSetorChips`, `buildDiaChips`, `readCheckedValues`, `fillSelectOptions` |
| **Modal Enfermeiro** | `openEnfermeiroModal`, `editEnfermeiro`, `closeEnfermeiroModal`, `onEnfEscalaChange`, `saveEnfermeiro`, `deleteEnfermeiro`, `fillEnfEscalaSelect` |
| **Toggle de visão** | `switchEscalaView('lista'|'agenda', btn)` |
| **Calendário** | `renderCalendar`, `renderMonth`, `renderWeek`, `renderDayCell`, `updateCalLabel`, `setCalMode`, `calStep`, `calToday`, `weekStart`, `fillAgendaSetor`, `shiftChips`, `namesBlock`, `scheduleFor`, `escalaAplicaNoDia`, `applyExcecao`, `acaoPrio`, `countAtivos`, `countVagas` |
| **Modal do dia** | `openDiaModal`, `closeDiaModal`, `renderDiaModal`, `diaModalSection`, `renderDiaPerson`, `toggleRowMenu` |
| **Ações rápidas** | `openDayAction`, `closeDayAction`, `confirmDayAction`, `refreshActNurses`, `availableNurses`, `nurseOptions`, `getScope`, `getScopeData`, `scopeMsg`, `updateScopeUI` |
| **Toast/undo** | `showToast(msg, undoFn?)`, `undoLastAction` |
| **Init/seed** | `seedExcecoes`, listener `DOMContentLoaded` |

### Estado global do módulo
`escalasData`, `enfermeirosData`, `excecoes`, `escalaSeq`, `enfSeq`, `calRef` (Date âncora), `calMode` (`'mes'|'semana'`), `diaModalKey`, `diaModalSetor`, `pendingAction`.

### Mecânica do Desfazer
Antes de mutar `excecoes`, `confirmDayAction` faz `snapshot = JSON.stringify(excecoes)` e passa um callback de undo para `showToast(msg, fn)`. O undo restaura `excecoes = JSON.parse(snapshot)` e re-renderiza. CRUD (excluir escala/enfermeiro) usa a mesma estratégia reinserindo o item removido.

---

## 7. Elementos/ids relevantes no `app.html`

- Páginas: `#page-escalas`, `#page-enfermeiros`.
- Views da Escala: `#escalas-view-lista`, `#escalas-view-agenda`, toggle `#escalas-views`.
- Tabelas: `#escalas-tbody`, `#enfermeiros-tbody` (+ contadores `#escalas-count`, `#enfermeiros-count`).
- Agenda: `#agenda-setor`, `#agenda-modes`, `#cal-label`, `#calendar-host`.
- Modais: `#escala-modal`, `#enfermeiro-modal`, `#dia-modal`, `#dia-action-modal`.
- Escopo: `#dia-action-scope-wrap`, radios `name="dia-action-scope"` (`dia|desde|intervalo`), `#scope-intervalo-wrap` (+ `#scope-intervalo-inicio`/`#scope-intervalo-fim`).

---

## 8. Como estender (receitas)

**Adicionar um campo à escala** → incluir no objeto de `escalasData`, no modal `#escala-modal`, ler em `saveEscala`, preencher em `editEscala`, exibir em `renderEscalas`.

**Novo tipo de recorrência** → adicionar `<option>` em `#escala-recorrencia`, tratar em `escalaAplicaNoDia` e em `recorrenciaLabel`.

**Múltiplas escalas por profissional** → trocar `escalaId: Number|null` por `escalaIds: Number[]`; ajustar `fillEnfEscalaSelect` (multisseleção), `renderEnfermeiros` (turno pode ter mais de um) e o passo 1 de `scheduleFor` (iterar por escala associada). O modelo já foi pensado para isso.

**Persistência** → serializar `escalasData`/`enfermeirosData`/`excecoes` em `localStorage` (carregar no `DOMContentLoaded`, salvar após cada mutação). Hoje é só memória.

**Backend real** → substituir os arrays por chamadas a uma API. Pontos de integração: funções de render (GET) e os `save*`/`delete*`/`confirmDayAction` (POST/PUT/DELETE). Manter `scheduleFor` no cliente ou movê-lo para o servidor.

---

## 9. Glossário de domínio

- **Escala:** padrão recorrente de plantão (turno + horário + recorrência) aplicado a setor(es).
- **Turno:** Diurno ou Noturno; derivado do horário/escala.
- **Recorrência:** regra de repetição (dias ímpares/pares/dias da semana/todos).
- **Associação:** vínculo entre um profissional e sua escala regular.
- **Exceção:** ajuste pontual ou por período que sobrescreve a recorrência (troca, ausência, férias, reforço, preenchimento de vaga).
- **Vaga aberta:** turno que ficou sem profissional ativo (ausência/férias sem substituto).
- **Escopo da edição:** abrangência de uma alteração — *somente neste dia*, *neste dia e nos seguintes* ou *por intervalo*.

---

## 10. Limites do protótipo

Não implementar nestas telas: dimensionamento, banco de horas, interjornada, adicional noturno, carga horária, workflow de aprovação. **Folga** já está embutida no padrão recorrente.
