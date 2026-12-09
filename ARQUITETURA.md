# Pedidos Arcadas — Arquitetura

> **Estado:** aprovado a 9 de dezembro de 2026 (versão 3, com as respostas às perguntas 1 a 16, registadas na secção 8).
> A fase 1 começa a 10 de dezembro, com as cartas, listas e preços reais.

---

## 1. Resumo

### O que entendi

É uma app web instalável (PWA) que substitui o bloco de papel dos pedidos do Restaurante Arcadas e que guarda também a ementa do restaurante. É **um só projeto** com **três apps**. Cada aparelho instala a sua e entra com o seu perfil. Hoje há um iPhone, um iPad e um PC; podem juntar-se mais aparelhos sem mudar nada.

- **Sala (iPhone).** Trata dos pedidos e das contas:
  - abre a mesa e junta num rascunho entradas, pratos, bebidas, sopas, cafés e sobremesas;
  - envia o rascunho;
  - acompanha o estado da cozinha;
  - vê a conta, divide-a, muda ou junta mesas, fecha e reabre mesas.

  Só a comida vai para a cozinha. O resto fica apenas registado na conta. O iPhone vê e mexe em todas as mesas.
- **Cozinha (iPad na horizontal).** Mostra os pedidos de comida como talões, por ordem de chegada, e permite avançar o estado de cada um. Permite também acertar as doses e marcar o que esgotou ("Hoje").
- **Gestão (PC, administrador).** Serve para:
  - a ementa e os preços;
  - "Hoje";
  - as definições;
  - **os relatórios do que se vende, com exportação**;
  - a impressão da carta e dos pratos do dia.

  Como administrador, pode também fazer tudo o que fazem as outras duas apps.
- **Direitos da diária.** Cada diária dá direito a 1 bebida, 1 sopa e 1 café (números configuráveis). Uma garrafa de vinho da casa, ou uma água de 0,5 L ou 1,5 L, conta como a bebida de uma diária.
  - Os direitos são **da mesa**.
  - **Quando não chegam para tudo, fica incluído o que é mais caro.**
  - O cálculo faz-se sempre que se lê a conta e nunca fica gravado. Assim, acrescentar ou cancelar uma diária refaz as contas sem mais nada.
- **Dividir a conta.** Faz-se **por pessoas** (partes iguais) ou **por itens** (quem comeu e bebeu o quê, incluindo itens partilhados). Dividir só reparte os valores que a conta já tem: o total da mesa nunca muda.
- **Doses.** Diárias e sobremesas têm porções contadas. Os pratos da lista também, quando se quiser. O servidor desconta as porções dentro de uma transação e recusa o pedido inteiro se não chegarem. O iPhone vê ao vivo as porções que restam.
- **Sem dinheiro.** Os totais são só informativos. A fatura continua a sair do programa certificado.
- Tudo em português de Portugal. Preços no formato `12,50 €`.

### Contradições e dúvidas que encontrei (pedido vs. maquete), e o que proponho

| # | Onde | O que não bate certo | O que proponho |
|---|---|---|---|
| 1 | Pedido vs. modelo | "Um envio sem linhas de cozinha não cria cartão". Mas cada linha precisa de um `pedido_id`, e todo o `pedido` teria estado e número. | Cada envio cria um `pedido`. Quando o envio não tem comida, `estado` e `numero_do_dia` ficam a `null`. Os números dos talões seguem sem buracos. |
| 2 | Maquete 3c vs. `cancelada` | No ecrã da mesa, o "−" dos cafés tira 1 café a uma linha que pode ter 5. | Usar `quantidade_cancelada` em vez de `cancelada`. |
| 3 | `porcoes_restantes` gravado | Corrigir as doses a meio do serviço obriga a refazer a conta à mão. | Gravar `porcoes_iniciais` e `porcoes_vendidas`. `porcoes_restantes` passa a ser uma coluna calculada. |
| 4 | Formatos editados a meio do dia | Cancelar devolveria o número errado de porções. | Copiar para a linha as porções por unidade, tal como o preço. |
| 5 | Conta (maquete B) | O pedido fala em duas partes. A maquete tem três. | Seguir a maquete: Pratos, Incluído nas diárias, Extra (o exemplo dá 58,30 €). |
| 6 | Ecrã da mesa no iPhone | O pedido tem 5 botões. A maquete põe cafés e sopas com − / + no ecrã. | Seguir a maquete. |
| 7 | Confirmar (maquete 5) | A maquete mostra só a comida. | Mostrar tudo o que vai ser enviado, com Incluído / Extra marcados. |
| 8 | "Pratos do dia da data escolhida" | Para imprimir a folha de amanhã, as diárias de amanhã já têm de existir. | O ecrã "Hoje" ganha um seletor de data. |
| 9 | "A Cozinha pode sempre cancelar" | Isto inclui contas fechadas? | Ninguém mexe numa conta fechada sem a reabrir primeiro. |
| 10 | Cancelar um prato já feito | Devolver as porções cria doses que não existem. | As porções voltam automaticamente se o pedido estava "Por começar". Depois disso, a Cozinha ou a Gestão decide. |
| 11 | "Editar" um pedido | Não está definido o que é editar. | Editar = cancelar a linha (ou parte dela) e pedir de novo. |
| 12 | Maquetes C e D | Em C faltam bebidas e domingo. Em D, o bloco da Diária não tem os direitos. | Acrescentar o que falta. |
| 13 | Catálogo e contas abertas | Mudar "conta como bebida da diária" refaz as contas abertas? | Sim. Só o preço e as porções são copiados para a linha. |
| 14 | Meia-noite | Um jantar depois da meia-noite mudaria de dia. | O "dia de serviço" muda às 05:00, hora de Lisboa. |
| 15 | Mudar para uma mesa ocupada | E se a mesa de destino já tem conta? | As duas contas juntam-se numa só. |

---

## 2. Estrutura do projeto

### Stack e bibliotecas

- **Next.js** (App Router, a versão estável atual), **TypeScript** em modo estrito e **Tailwind CSS**.
- **Supabase:** Postgres, onde vivem as regras; Auth; e Realtime. Clientes `@supabase/supabase-js` e `@supabase/ssr`, com a sessão em cookies.
- **TanStack Query** para os dados do servidor. Guarda-os em cache e volta a pedi-los quando chega um evento ou a ligação volta.
- **Zustand**, com persistência em `localStorage`, para o rascunho do pedido no iPhone.
- **Testes:** pgTAP (`supabase test db`) para o SQL. Vitest para as funções TypeScript e para o teste de concorrência, que usa duas ligações reais ao Postgres.
- **Sem API própria.** A "API" são as tabelas, protegidas por RLS, e as funções SQL chamadas por `rpc()`. Cada regra fica num só sítio: o Postgres.

### Três apps, um projeto

| App | Aparelho | Ícone no ecrã inicial | Começa em |
|---|---|---|---|
| Sala | iPhone | "Arcadas Sala" | `/sala` |
| Cozinha | iPad na horizontal | "Arcadas Cozinha" | `/cozinha` |
| Gestão | PC | "Arcadas Gestão" | `/gestao` |

Cada app tem o seu manifest (nome, ícone e `start_url`). O endereço é o mesmo e o deploy é um só. Qualquer aparelho com browser pode abrir qualquer app, desde que tenha a palavra-passe certa. É isto que serve de plano B se o iPhone ou o iPad falharem (risco R6).

### Pastas

```
arcadas/
├─ ARQUITETURA.md · README.md
├─ supabase/
│  ├─ config.toml
│  ├─ migrations/                  (com prefixo de data, como o Supabase CLI cria)
│  │  ├─ …_tipos_e_tabelas.sql
│  │  ├─ …_funcoes_auxiliares.sql   papel_atual, dia_servico, regime_do_dia, proximo_numero
│  │  ├─ …_funcoes_dia.sql          ementa_do_dia, definir_disponibilidade, remover_do_dia
│  │  ├─ …_funcoes_pedidos.sql      criar_pedido, cancelar_linha, cancelar_pedido, mudar_estado
│  │  ├─ …_funcoes_conta.sql        classificar_linhas, resumo_conta, fechar/reabrir/mudar mesa
│  │  ├─ …_funcoes_divisao.sql      definir_pessoas, atribuir, dividir_resto, …
│  │  ├─ …_funcoes_relatorios.sql   relatorio_vendas, relatorio_diarias, relatorio_dias
│  │  ├─ …_views.sql                v_mesas, v_fila_cozinha
│  │  ├─ …_rls.sql
│  │  └─ …_realtime.sql
│  ├─ seed.sql                     as tuas cartas reais (a receber); dados de exemplo só onde faltar
│  └─ tests/                       pgTAP
│     ├─ criar_pedido.test.sql
│     ├─ resumo_conta.test.sql      direitos, mais caro incluído, divisão
│     ├─ mesas.test.sql             mudar, juntar, fechar, reabrir
│     ├─ cancelamentos_e_estados.test.sql
│     ├─ relatorios.test.sql
│     └─ rls.test.sql               o que cada papel pode e não pode
├─ tests/
│  ├─ concorrencia.test.ts         duas ligações a pedir a última dose ao mesmo tempo
│  └─ direitos.test.ts             a previsão do iPhone dá o mesmo que o SQL
├─ public/                         ícones das três apps
└─ src/
   ├─ proxy.ts                     (middleware do Next) renova a sessão; sem sessão → /login
   ├─ app/
   │  ├─ layout.tsx · globals.css
   │  ├─ page.tsx                  reencaminha pelo papel
   │  ├─ login/page.tsx            Sala | Cozinha | Gestão + palavra-passe
   │  ├─ sala/                     layout: papel sala; manifest "Arcadas Sala"
   │  │  ├─ page.tsx               Mesas (+ "Fechadas hoje", para reabrir)
   │  │  └─ mesa/[numero]/
   │  │     ├─ page.tsx            Mesa: contador, cafés, sopas, botões
   │  │     ├─ pratos/page.tsx     Entradas · Diárias|Domingo · Lista
   │  │     ├─ bebidas/page.tsx · sobremesas/page.tsx
   │  │     ├─ confirmar/page.tsx
   │  │     ├─ pedidos/page.tsx    pedidos enviados, estado da cozinha, cancelar
   │  │     ├─ conta/page.tsx      Pratos · Incluído · Extra · total · Fechar mesa
   │  │     ├─ dividir/page.tsx    partes iguais ou por itens
   │  │     └─ mudar/page.tsx      mudar ou juntar a outra mesa
   │  ├─ cozinha/                  layout: papel cozinha; manifest "Arcadas Cozinha"
   │  │  ├─ pedidos/page.tsx
   │  │  └─ hoje/page.tsx
   │  └─ gestao/                   layout: papel admin; barra lateral; manifest "Arcadas Gestão"
   │     ├─ ementa/page.tsx
   │     ├─ hoje/page.tsx          ?data=2026-12-10
   │     ├─ relatorios/page.tsx    mais vendidos, diárias, por dia, direitos; exportar
   │     ├─ definicoes/page.tsx    categorias, notas rápidas, mesas, dias especiais, templates
   │     ├─ imprimir/page.tsx
   │     ├─ mesas/page.tsx         consulta e ações (os mesmos componentes do iPhone)
   │     └─ pedidos/page.tsx       a mesma fila da cozinha
   ├─ components/
   │  ├─ ui/                       Botao, Passo (− n +), Folha (bottom sheet), Dialogo, Toast, Preco
   │  ├─ sala/                     GrelhaMesas, ContadorDireitos, LinhaPrato, BotoesFormato,
   │  │                            FolhaBebida, FolhaNota, ResumoRascunho
   │  ├─ conta/                    ResumoConta, PartesIguais, AtribuirItens
   │  ├─ cozinha/                  Talao, FilaTaloes, TabelaHoje
   │  ├─ gestao/                   TabelaEmenta, CampoPreco, Definicoes, TabelaRelatorio
   │  └─ AvisoLigacao.tsx
   ├─ lib/
   │  ├─ supabase/                 cliente do browser, cliente do servidor, sessão
   │  ├─ database.types.ts         gerado por `supabase gen types`
   │  ├─ consultas/                hooks TanStack Query por recurso e chamadas rpc
   │  ├─ tempo-real.ts             canal, estado da ligação, invalidações
   │  ├─ rascunho.ts               rascunho por mesa, guardado no aparelho
   │  ├─ direitos.ts               previsão de incluído/extra para o rascunho
   │  ├─ exportar.ts               tabelas → CSV (Excel) e PDF (A4)
   │  ├─ erros.ts                  códigos do servidor → frases em português
   │  └─ formatar.ts               cêntimos ↔ "12,50 €", datas pt-PT (único sítio)
   └─ templates/
      ├─ registo.ts · tipos.ts · dados.ts
      ├─ carta/CartaSimples.tsx
      └─ pratos-do-dia/PratosDoDiaSimples.tsx
```

### Ecrãs por app

| App | Ecrã | O que faz |
|---|---|---|
| Sala | Mesas | Grelha com as mesas abertas destacadas e o aviso "aberta desde ontem"; lista "Fechadas hoje", para reabrir |
| Sala | Mesa | Contador de direitos; cafés e sopas com − / +; botões Pratos, Bebidas, Sobremesas, Pedidos, Conta, Dividir, Mudar mesa |
| Sala | Pratos | Separadores Entradas · Diárias (ou Domingo) · Lista; formatos; notas |
| Sala | Bebidas | A lista de bebidas por categoria (Águas, Refrigerantes, Cervejas, Vinhos da casa, Vinhos de rótulo…), com pesquisa; na folha "Bebida da diária", as incluídas aparecem primeiro |
| Sala | Confirmar | Tudo o que vai ser enviado, com Incluído / Extra marcados |
| Sala | Pedidos | Pedidos enviados, estado da cozinha, cancelar conforme as regras |
| Sala | Conta | Pratos, Incluído nas diárias, Extra, total informativo; Fechar mesa |
| Sala | Dividir | Partes iguais ou por itens (secção 4) |
| Sala | Mudar mesa | Mudar para uma mesa livre, ou juntar a uma ocupada |
| Cozinha | Pedidos | Talões (5 + "+N"), entradas primeiro, estados, desfazer, som |
| Cozinha | Hoje | Doses, fatias, esgotados, limites |
| Gestão | Ementa | Itens, formatos, preços (edição na linha), bloco da Diária |
| Gestão | Hoje | O mesmo da Cozinha, com seletor de data |
| Gestão | Relatórios | Mais vendidos, diárias, por dia, direitos; exportar CSV e PDF (secção 4) |
| Gestão | Definições | Categorias, notas rápidas, mesas, dias especiais, template predefinido |
| Gestão | Impressão | Carta ou Pratos do dia, template, pré-visualização A4, imprimir ou PDF |
| Gestão | Mesas · Pedidos | Os mesmos ecrãs do iPhone e da Cozinha, para consulta ou emergência |

### Onde vive cada regra

| Regra | Onde é garantida (servidor) | Como a interface a mostra |
|---|---|---|
| Há porções suficientes / não está esgotado | `criar_pedido` (bloqueio `FOR UPDATE`) | − / + e formatos bloqueados; aviso no rascunho |
| O que se pode pedir hoje | `ementa_do_dia` e `criar_pedido`, ambos com `regime_do_dia` | separador Diárias ou Domingo |
| Uma só conta aberta por mesa | índice único parcial e bloqueio da mesa | — |
| Preço fixado no momento do pedido | `criar_pedido` | — |
| Incluído ou extra (o mais caro fica incluído) | `classificar_linhas`, usada pela conta e pelos relatórios | previsão em `lib/direitos.ts` |
| Divisão (o total nunca muda) | `resumo_conta` | — |
| Quem pode fazer o quê | RLS e verificação do papel em cada função | cada app só mostra o que é seu |
| Estados avançam um passo de cada vez | `mudar_estado` | botão do talão e Desfazer |
| Só a comida chega à cozinha | `v_fila_cozinha` (filtra por `destino`) | — |
| Numeração dos talões do dia | `proximo_numero` | — |
| Formato `12,50 €` e CSV | — | `lib/formatar.ts`, `lib/exportar.ts` |

---

## 3. Modelo de dados

### Convenções

- Os ids são `bigint generated always as identity`. São ordenáveis e servem de desempate.
- **Preços em cêntimos** (`integer`, ex. `950` = 9,50 €). São exatos em SQL e em JavaScript.
- Horas em `timestamptz`. O dia de serviço é uma `date` calculada em Europe/Lisbon.
- Valores fixos em enums do Postgres, para que os tipos TypeScript gerados sejam exatos.
- `criado_em` e `atualizado_em` mantidos por trigger.
- No catálogo, o que já foi usado não se apaga: desativa-se. Isto também mantém os relatórios certos. As chaves estrangeiras usam `on delete restrict`.

### Diagrama

```mermaid
erDiagram
  categorias ||--o{ itens : agrupa
  itens ||--|{ formatos : tem
  itens ||--o{ disponibilidade : "por dia"
  mesas ||--o{ contas_mesa : tem
  contas_mesa ||--|{ pedidos : tem
  pedidos ||--|{ pedido_linhas : tem
  formatos ||--o{ pedido_linhas : "pedido como"
  contas_mesa ||--o{ pessoas_conta : "dividida por"
  pedido_linhas ||--o{ atribuicoes : "atribuída em"
  atribuicoes ||--|{ atribuicao_pessoas : "a quem"
  pessoas_conta ||--o{ atribuicao_pessoas : ""
```

Tabelas sem relações: `perfis` (ligada a `auth.users`), `config_diaria`, `dias_regime`, `templates`, `notas_rapidas`, `contadores_dia`.

### Tipos enumerados

```
papel          = sala | cozinha | admin
tipo_item      = entrada | diaria | lista | domingo | bebida | sopa | cafe | sobremesa | outro
destino        = cozinha | sala
direito        = bebida | sopa | cafe | nenhum
estado_pedido  = por_comecar | em_preparacao | pronto | entregue | cancelado
regime         = semana | domingo
para_template  = carta | pratos_do_dia
```

- **`entrada`**: sempre disponível. Vai para a cozinha por predefinição. Nunca dá nem gasta direitos.
- **`outro`**: couvert, acompanhamentos extra e afins. O destino escolhe-se.

Vou afinar os dois quando tiver as tuas cartas.

### Tabelas

Isto é um esboço da estrutura, não a migração final.

```sql
-- ── Perfis e configuração ──────────────────────────────────────────────
perfis (
  user_id  uuid primary key references auth.users on delete cascade,
  papel    papel not null
)

config_diaria (                                   -- uma só linha
  id            boolean primary key default true check (id),
  preco_cent    integer  not null check (preco_cent >= 0),
  inclui        text     not null,                -- "sopa, prato, bebida e café"
  bebidas       smallint not null default 1 check (bebidas >= 0),
  sopas         smallint not null default 1 check (sopas   >= 0),
  cafes         smallint not null default 1 check (cafes   >= 0),
  atualizado_em timestamptz not null default now()
)

dias_regime (                                     -- exceções: feriados com pratos de domingo
  data    date primary key,
  regime  regime not null,
  nota    text                                    -- "Feriado"
)

-- ── Ementa ─────────────────────────────────────────────────────────────
categorias (
  id     bigint identity primary key,
  nome   text not null unique,
  ordem  integer not null default 0
)

itens (
  id              bigint identity primary key,
  codigo          text unique,                    -- opcional: código interno ou EAN (armazém, mais tarde)
  nome            text not null,
  nome_curto      text,                           -- nos talões ("Bac. à casa"); null = nome
  descricao       text,
  tipo            tipo_item not null,
  destino         destino not null,               -- predefinido pelo tipo, editável
  direito_diaria  direito not null default 'nenhum',
  categoria_id    bigint references categorias,
  ativo           boolean not null default true,
  na_carta        boolean not null default false,
  ordem           integer not null default 0,
  criado_em, atualizado_em,
  check (direito_diaria = 'nenhum'
         or (tipo, direito_diaria) in (('bebida','bebida'), ('sopa','sopa'), ('cafe','cafe')))
)

formatos (
  id          bigint identity primary key,
  item_id     bigint not null references itens,
  nome        text not null,                      -- "Meia dose"
  nome_curto  text not null,                      -- "Meia"
  pessoas     smallint not null default 1 check (pessoas > 0),
  porcoes     smallint not null default 1 check (porcoes > 0),
  preco_cent  integer check (preco_cent >= 0),    -- null só em diárias = preço da diária
  ativo       boolean not null default true,
  ordem       integer not null default 0,
  unique (item_id, nome),
  unique (id, item_id)
)

-- ── Dia ────────────────────────────────────────────────────────────────
disponibilidade (
  id                 bigint identity primary key,
  data               date not null,               -- dia de serviço
  item_id            bigint not null references itens,
  porcoes_iniciais   integer check (porcoes_iniciais >= 0),        -- null = sem limite
  porcoes_vendidas   integer not null default 0 check (porcoes_vendidas >= 0),
  porcoes_restantes  integer generated always as (porcoes_iniciais - porcoes_vendidas) stored,
  esgotado           boolean not null default false,
  esgotou_em         timestamptz,                 -- quando chegou a 0 ou foi marcado (relatórios)
  atualizado_em      timestamptz not null default now(),
  unique (data, item_id)
)

-- ── Mesas e pedidos ────────────────────────────────────────────────────
mesas (
  numero  smallint primary key check (numero > 0),
  ativa   boolean not null default true
)

contas_mesa (
  id           bigint identity primary key,
  mesa_numero  smallint not null references mesas,
  aberta_em    timestamptz not null default now(),
  fechada_em   timestamptz,
  juntada_a    bigint references contas_mesa      -- preenchido quando foi junta a outra
)
-- índice único parcial: (mesa_numero) where fechada_em is null   → uma conta aberta por mesa

contadores_dia (data date primary key, ultimo integer not null)   -- interno

pedidos (                                         -- um envio
  id             bigint identity primary key,
  conta_id       bigint not null references contas_mesa,
  id_envio       uuid not null unique,            -- gerado no aparelho; repetir não duplica
  data_servico   date not null,
  numero_do_dia  integer,                         -- só quando há comida
  estado         estado_pedido,                   -- só quando há comida
  criado_em, atualizado_em,
  check ((numero_do_dia is null) = (estado is null)),
  unique (data_servico, numero_do_dia)
)
-- índices: (conta_id), (data_servico), parcial (criado_em) where estado em curso

pedido_linhas (
  id                    bigint identity primary key,
  pedido_id             bigint not null references pedidos,
  item_id               bigint not null,
  formato_id            bigint not null,
  quantidade            smallint not null check (quantidade > 0),
  quantidade_cancelada  smallint not null default 0
                          check (quantidade_cancelada between 0 and quantidade),
  porcoes_por_unidade   smallint not null,        -- cópia de formatos.porcoes
  preco_unitario_cent   integer  not null,        -- cópia do preço
  nota                  text check (char_length(nota) <= 200),
  criado_em             timestamptz not null default now(),
  foreign key (formato_id, item_id) references formatos (id, item_id)
)
-- índices: (pedido_id), (item_id)

-- ── Divisão da conta ───────────────────────────────────────────────────
pessoas_conta (
  id        bigint identity primary key,
  conta_id  bigint not null references contas_mesa,
  rotulo    text not null,                        -- "Pessoa 1"; pode mudar-se ("Sr. de azul")
  ordem     smallint not null,
  pago_em   timestamptz,                          -- "já pagou" (informativo)
  unique (conta_id, rotulo)
)

atribuicoes (                                     -- "estas N unidades desta linha são de…"
  id        bigint identity primary key,
  linha_id  bigint not null references pedido_linhas,
  unidades  smallint not null check (unidades > 0)
)

atribuicao_pessoas (                              -- 1 pessoa, ou várias se for partilhado
  atribuicao_id  bigint references atribuicoes on delete cascade,
  pessoa_id      bigint references pessoas_conta on delete cascade,
  primary key (atribuicao_id, pessoa_id)
)
-- regra (nas funções): Σ unidades atribuídas de uma linha ≤ quantidade ativa

-- ── Outros ─────────────────────────────────────────────────────────────
notas_rapidas (id bigint identity pk, texto text not null unique, ordem integer not null default 0)

templates (
  id           bigint identity primary key,
  nome         text not null,
  para         para_template not null,
  componente   text not null,                     -- chave em src/templates/registo.ts
  predefinido  boolean not null default false,
  ativo        boolean not null default true,
  unique (para, componente)
)
-- índice único parcial: (para) where predefinido
```

### Views (com `security_invoker = true`)

- **`v_mesas`**: cada mesa ativa, com:
  - a conta aberta (id, hora de abertura);
  - o número de pedidos;
  - se tem comida por entregar;
  - se a conta vem de um dia de serviço anterior;
  - se está dividida.

  Inclui também as contas fechadas no dia de serviço atual, para reabrir.
- **`v_fila_cozinha`**: os pedidos em `por_comecar`, `em_preparacao` ou `pronto`, por ordem de chegada. Cada um traz:
  - mesa (a atual), número, hora e estado;
  - as linhas de cozinha, **com as entradas primeiro e separadas dos pratos**;
  - em cada linha: quantidade ativa e cancelada (aparece riscada), nota, e o formato só quando o item tem mais de um.

### O que mudei em relação ao teu modelo, e porquê

| Mudança | Porquê |
|---|---|
| `cancelada` → `quantidade_cancelada` | Cancelar parte de uma linha sem perder o histórico. |
| `porcoes_vendidas`, `porcoes_restantes` calculada, `esgotou_em` | Corrigir doses a meio do serviço nunca desacerta; os relatórios sabem quando esgotou. |
| `pedido_linhas.porcoes_por_unidade` | Um cancelamento devolve exatamente o que foi tirado. |
| Preços em cêntimos | Contas exatas em SQL e em JavaScript. |
| `pedidos.id_envio`, `data_servico` | Envio repetido não duplica; numeração, devoluções e relatórios por dia. |
| `estado` e `numero_do_dia` podem ficar vazios | Envios sem comida não criam talão. |
| `nome_curto` em itens e formatos, `formatos.ativo` | Talões curtos; formatos usados não se apagam. |
| Papel `admin` | Três apps. |
| `itens.codigo` (opcional) | Ligação futura ao software de armazém (código interno ou EAN). |
| Tipos `entrada` e `outro` | As entradas, o couvert e os acompanhamentos extra. |
| `dias_regime` | Feriados com os pratos de domingo. |
| `contas_mesa.juntada_a` | Juntar mesas sem perder o rasto. |
| `pessoas_conta`, `atribuicoes`, `atribuicao_pessoas` | Dividir a conta por itens, incluindo itens partilhados. |
| `contadores_dia`, `config_diaria.id` booleano, chave estrangeira composta formato/item | Numeração sem números repetidos; linha única; integridade. |

### Preparado para um futuro software de armazém

O armazém fica para depois, mas o que se faz agora já lhe serve de base:

- **O catálogo de itens é a fonte única.** Cada bebida, prato, entrada e sobremesa é um item com um id que nunca muda. Os itens usados desativam-se e nunca se apagam. O campo `codigo` (opcional) pode guardar o código interno ou o EAN da garrafa.
- **Cada venda fica registada linha a linha:** item, formato, quantidade, cancelamentos e dia. É exatamente o que um armazém precisa para dar saída de stock.
- **A ligação ao stock faz-se por formato.** Uma Água 0,5 L e uma Água 1,5 L são produtos de armazém diferentes. Uma Coca-Cola vendida tira 1 lata. Um prato tira os ingredientes da sua ficha técnica.
- **O que fica para esse software, e não se faz agora:** produtos de armazém (o que se compra: garrafas, grades, quilos), a ligação formato → produtos, entradas de stock e inventários.
- **Recomendação:** o armazém usa a mesma base de dados, num esquema próprio (`armazem`). Lê os `itens` e as vendas desta app. Nada do que se constrói agora tem de mudar para isso.

---

## 4. Lógica no servidor

### Princípios

- Todas as escritas em contas, pedidos, linhas, disponibilidade e divisão passam por funções `security definer` com `set search_path = ''`. Ninguém escreve diretamente nessas tabelas.
- Cada função começa por `papel_atual()` e recusa o que esse papel não pode fazer (tabela na secção 5).
- Cada função é uma transação: ou grava tudo, ou não grava nada.
- Os erros têm um código e um detalhe em JSON, que `lib/erros.ts` traduz para uma frase. Exemplo: `porcoes_insuficientes` dá "Só resta 1 porção de Picanha".
  Códigos: `sem_permissao`, `item_indisponivel`, `fora_do_dia`, `porcoes_insuficientes`, `sem_preco`, `conta_fechada`, `cozinha_ja_comecou`, `estado_mudou`, `divisao_invalida`.

### Funções auxiliares

```
papel_atual() → papel                       perfil de auth.uid(); null se não houver
dia_servico(ts = now()) → date             (ts em Europe/Lisbon − 5 horas)::date
regime_do_dia(d) → regime                  dias_regime de d, senão domingo/semana pelo calendário
proximo_numero(d) → integer                insert … on conflict do update set ultimo = ultimo + 1
ementa_do_dia(d = dia_servico()) → jsonb
    entrada, lista, bebida, sopa, cafe, outro  → sempre
    domingo     → se regime = domingo
    diaria      → se regime = semana e houver linha em disponibilidade(d)
    sobremesa   → se houver linha em disponibilidade(d)
    (com formatos ativos, disponibilidade, preço e texto da diária, regime)
```

### `criar_pedido(p_mesa, p_linhas, p_id_envio) → jsonb`

```
p_linhas = [ { "formato_id": 12, "quantidade": 2, "nota": "sem arroz, com salada" }, … ]

 1. exigir papel ∈ {sala, admin}
 2. se já existe um pedido com este id_envio → devolver esse pedido; não muda nada
 3. validar: 1 a 50 linhas; quantidade inteira de 1 a 99; nota sem espaços nas pontas,
    vazia → null, no máximo 200 caracteres
 4. d := dia_servico();  r := regime_do_dia(d)
 5. ligar cada linha ao formato e ao item (ativos); se faltar algum → item_indisponivel
 6. regras do dia: domingo fora do regime domingo, diária no regime domingo,
    diária ou sobremesa sem linha em disponibilidade(d) → fora_do_dia
 7. bloquear a mesa (for update); conta := a conta aberta, ou uma nova
 8. porções: somar por item quantidade × porcoes; bloquear disponibilidade por ordem de item_id;
    se estiver esgotado ou não chegar → porcoes_insuficientes com a lista toda; nada fica gravado
    senão → porcoes_vendidas += pedidas (se chegar a 0 → esgotou_em = now())
 9. preço: formato.preco_cent; numa diária sem preço próprio, config_diaria.preco_cent
      (se mesmo assim não houver preço → sem_preco)
10. com comida: numero_do_dia = proximo_numero(d), estado = por_comecar; sem comida: ambos null
11. inserir o pedido e as linhas pela ordem do array (com porcoes_por_unidade e preço)
12. devolver { pedido_id, conta_id, numero_do_dia }
```

**Concorrência das doses.** Imagina dois aparelhos a pedir a última dose ao mesmo tempo. A primeira transação bloqueia a linha de `disponibilidade`, desconta e confirma. A segunda espera pelo bloqueio, relê a linha já atualizada, vê 0 e recusa. Entre ler e descontar não há nenhum intervalo em que a outra possa entrar. Todas as funções bloqueiam pela mesma ordem (mesa ou pedido primeiro, depois `disponibilidade` por `item_id`). Se mesmo assim houver um deadlock, o Postgres cancela uma das transações e o ecrã mostra "Tenta outra vez".

### Incluído ou extra: `classificar_linhas`

Esta é a única implementação do cálculo. A conta e os relatórios usam ambos esta função.

```
classificar_linhas(contas[]) → por linha: qtd, incl, extra, valor_cent

para cada conta, separadamente:
   linhas ativas: qtd = quantidade − quantidade_cancelada > 0
   n_diarias   = Σ qtd das diárias
   direitos[d] = n_diarias × config_diaria[d]           d ∈ {bebida, sopa, cafe}
   unidades com direito d, por preço desc, depois criado_em, id:
       as primeiras direitos[d] → incluídas (0 €); as restantes → extra
   valor da linha:
       com direito                                         → extra × preço
       pratos, entradas, sobremesas, vinho de rótulo, outro → qtd × preço
```

As unidades expandem-se com `generate_series`, e "as primeiras N" calculam-se com `row_number() over (partition by conta, direito order by preco desc, criado_em, id)`. Não há ciclos.

### `resumo_conta(p_conta_id) → jsonb`

```
linhas := classificar_linhas([p_conta_id])

devolve:
  conta, direitos { diarias, bebida {usados, total}, sopa {…}, cafe {…} }
  pratos [ … ], incluido [ … ], extra [ … ]        agrupados por item + formato + preço
  linhas [ { linha_id, pedido_id, estado, item, formato, nota, qtd, incl, extra, valor } ]
  total_cent = Σ valor das linhas

  se a conta tiver pessoas (divisão por itens):
     cada atribuição vale (valor da linha ÷ qtd) × unidades
     partilhada por várias pessoas → partes iguais
     (os cêntimos que sobram vão para a primeira pessoa)
     pessoas [ { id, rotulo, pago_em, linhas, total_cent } ]
     por_atribuir { linhas, total_cent }
     Σ pessoas + por_atribuir = total_cent        ← dividir nunca muda o total
```

**Dividir, da forma mais simples.** Os direitos são sempre calculados na mesa. A divisão só reparte o valor que cada linha já tem. Uma bebida incluída vale 0 € para quem a recebe. Uma linha que tenha unidades incluídas e extra ao mesmo tempo (por exemplo, 5 cafés com 4 direitos) reparte o extra pelas suas unidades.

**Partes iguais** não grava nada: o ecrã mostra o total ÷ N, com os cêntimos que sobram distribuídos.

**Exemplos, que são também os testes:**

| Conta | Resultado |
|---|---|
| 3 diárias + 4 cafés | 3 incluídos, 1 extra |
| 1 diária; água 1,5 L (2,00 €) às 12:40, vinho da casa (6,00 €) às 13:00 | vinho incluído; água extra 2,00 € |
| 3 diárias + 1 vinho de rótulo + 3 águas | 3 águas incluídas; vinho de rótulo extra (nunca conta) |
| A mesma, depois de cancelar 1 diária | 2 águas incluídas, 1 extra |
| Mesa 7 da maquete B | Pratos 49,00 € + Extra 9,30 € = **58,30 €** |
| Partes iguais: 58,30 € por 4 | 14,58 € × 2 e 14,57 € × 2 |
| Por itens: dose de bacalhau (20,00 €) partilhada por A e B | 10,00 € a cada um |
| Por itens: 4 diárias e 2 garrafas de vinho da casa partilhadas por todos | o vinho está incluído: 0 € para todos |
| Por itens: 1 linha de 5 cafés (4 incluídos + 1 extra a 0,80 €), 1 café para cada uma de 5 pessoas | 0,16 € a cada |

**Previsão no iPhone.** Quantas unidades ficam incluídas não depende da ordem: é sempre `min(total, direitos)`. Por isso o contador "4 incluídos · 1 extra" calcula-se no aparelho a cada toque. Para saber *qual* unidade fica extra, `lib/direitos.ts` aplica a mesma ordenação às linhas da conta mais as do rascunho. É testado com os mesmos exemplos. Quem decide é sempre o servidor.

### Funções da divisão

```
definir_pessoas(p_conta, n)              cria "Pessoa 1…n" (ou acrescenta até n)
renomear_pessoa(p_pessoa, rotulo) · remover_pessoa(p_pessoa)   (as suas unidades voltam a "por atribuir")
atribuir(p_linha, unidades, pessoas[])   valida que há unidades por atribuir nessa linha
desatribuir(p_atribuicao)
dividir_resto(p_conta)                   tudo o que está por atribuir fica partilhado por todos
limpar_divisao(p_conta)                  apaga pessoas e atribuições
marcar_pago(p_pessoa, pago boolean)      informativo
```

Todas exigem a conta aberta. Cancelar uma linha retira primeiro as unidades por atribuir e só depois as atribuições mais recentes.

### Cancelamentos e estados

```
cancelar_linha(p_linha_id, p_quantidade = todas, p_devolver = null)
  1. bloquear o pedido; a conta tem de estar aberta
  2. Sala: linha de cozinha só com o pedido em por_comecar (senão cozinha_ja_comecou)
  3. devolver := p_devolver (só a Cozinha e a Gestão escolhem), senão:
                 linha de sala, ou pedido ainda por_comecar
  4. quantidade_cancelada += n; ajustar atribuições; devolver as porções ao dia do pedido
  5. pedido sem linhas de cozinha ativas → estado = cancelado
cancelar_pedido(p_pedido_id, p_devolver = null)    o mesmo para todas as linhas

mudar_estado(p_pedido_id, p_de, p_para)            Cozinha e Gestão
  estado atual ≠ p_de → estado_mudou   (impede que um toque duplo avance dois passos)
  permitido: um passo para a frente, ou um passo para trás (desfazer)
```

### Mesas

```
mudar_mesa(p_de, p_para)                           Sala e Gestão
  bloquear as duas mesas por ordem de número
  p_para livre   → a conta passa para p_para
  p_para aberta  → juntar: pedidos e pessoas de p_de passam para a conta de p_para
                   (rótulos repetidos ganham "· mesa 3"); a conta de p_de fecha com juntada_a
  os direitos refazem-se sozinhos; os talões passam a mostrar a nova mesa;
  a cozinha recebe um aviso "Mesa 3 → Mesa 7"

fechar_mesa(p_mesa)        Sala e Gestão; avisa antes se há comida por entregar
reabrir_conta(p_conta_id)  Sala: contas fechadas no dia de serviço atual; Gestão: qualquer uma
                           só se a mesa não tiver outra conta aberta
```

### Doses do dia

```
definir_disponibilidade(p_data, p_item, iniciais?, restantes?, sem_limite?, esgotado?)
    Cozinha e Gestão; cria a linha se não existir, com vendidas = porções já vendidas nesse dia
    restantes dado → iniciais := vendidas + restantes   (corrigir pelo que se vê no frigorífico)
    marcar esgotado ou chegar a 0 → esgotou_em = now(); repor → esgotou_em = null
remover_do_dia(p_data, p_item)   só se ainda não vendeu nada (senão, marca-se esgotado)
```

### Relatórios (Gestão)

Todos recebem um intervalo de datas de serviço e usam `classificar_linhas`. Só o papel `admin` os pode chamar.

```
relatorio_vendas(de, ate, agrupar = item|formato|tipo|categoria)
    quantidade vendida (sem cancelados), valor informativo, % do total; ordenado do mais vendido

relatorio_diarias(de, ate)
    por dia e por diária: doses preparadas, vendidas, sobras, hora a que esgotou

relatorio_dias(de, ate)
    por dia: mesas servidas, diárias, pratos, total informativo, média por mesa

relatorio_direitos(de, ate)
    bebidas, sopas e cafés incluídos vs. extra, e quanto valem os incluídos a preço de carta
```

No ecrã há uma tabela por relatório, com períodos rápidos (hoje, ontem, esta semana, este mês, intervalo). Cada relatório exporta em dois formatos:

- **CSV:** abre diretamente no Excel em português (separador `;`, vírgula decimal, UTF-8 com BOM).
- **PDF:** descarrega-se logo, em A4, com o título, o período e a tabela. É gerado no browser e não precisa de servidor.

Os valores são informativos: a faturação oficial continua no programa certificado.

As tabelas de catálogo (itens, formatos, categorias, `config_diaria`, mesas, notas, templates, `dias_regime`) editam-se diretamente na Gestão, com o RLS a deixar só o papel `admin`.

---

## 5. Segurança

### Autenticação

- Três contas no Supabase Auth: `sala`, `cozinha` e `admin`. Os emails são internos e criados já confirmados. A tabela `perfis` liga cada conta ao seu papel. Não há separação por serventes: todos os iPhones usam a conta `sala`.
- **O registo público fica desligado** no Supabase.
- No login há três botões, "Sala", "Cozinha" e "Gestão", e a palavra-passe.
- A sessão fica em cookies e renova-se sozinha. Inicia-se sessão uma vez em cada aparelho, **dentro da app já instalada no ecrã inicial**. No iOS, a app instalada não partilha a sessão com o Safari.
- Se perderem um aparelho: muda-se a palavra-passe dessa conta e terminam-se todas as sessões. O README explica como.
- A app só usa a chave pública ("publishable"). A chave secreta não é precisa.
- O proxy (middleware) do Next só renova a sessão. Cada layout (`/sala`, `/cozinha`, `/gestao`) verifica o papel no servidor. Quem protege de facto os dados é o RLS.

### RLS (ativo em todas as tabelas)

"Lê" quer dizer: tem perfil. Uma conta sem perfil não vê nada. O papel `anon` não tem acesso a nada.

| Tabela | Sala | Cozinha | Gestão (admin) |
|---|---|---|---|
| `perfis` | lê a sua | lê a sua | lê a sua |
| Catálogo: `categorias`, `itens`, `formatos`, `config_diaria`, `notas_rapidas`, `mesas`, `templates`, `dias_regime` | lê | lê | lê e escreve |
| `disponibilidade` | lê | lê; escreve só pelas funções | lê; escreve só pelas funções |
| `contas_mesa`, `pedidos`, `pedido_linhas`, `pessoas_conta`, `atribuicoes`, `atribuicao_pessoas` | lê; escreve só pelas funções | lê | lê; escreve só pelas funções |
| `contadores_dia` | — | — | — |

### Funções por papel

| Função | Sala | Cozinha | Gestão |
|---|---|---|---|
| `ementa_do_dia`, `resumo_conta` | ✓ | ✓ | ✓ |
| `criar_pedido` | ✓ | — | ✓ |
| `cancelar_linha`, `cancelar_pedido` | ✓ com limites (comida só "Por começar"; não escolhe se devolve as porções) | ✓ | ✓ |
| `mudar_estado` | — | ✓ | ✓ |
| `mudar_mesa`, `fechar_mesa` | ✓ | — | ✓ |
| `reabrir_conta` | ✓ (só as de hoje) | — | ✓ |
| Funções da divisão | ✓ | — | ✓ |
| `definir_disponibilidade`, `remover_do_dia` | — | ✓ | ✓ |
| Relatórios | — | — | ✓ |

### Pormenores técnicos

- `security definer` com `set search_path = ''` e nomes sempre qualificados.
- `revoke execute … from public, anon` e `grant execute … to authenticated` em cada função. `classificar_linhas` é interna e não fica exposta à API. `resumo_conta` e os relatórios, que a usam, são também `security definer` e verificam o papel.
- Views com `security_invoker = true`. Nas políticas, `(select papel_atual())`, para ser avaliada uma vez por consulta.
- No fim de cada fase com migrações, correr os avisos de segurança do Supabase (advisors).

---

## 6. Tempo real

### Como funciona

Os eventos do Realtime (`postgres_changes`) servem só como **sinal**. Quando chega um evento, a app volta a pedir os dados desse ecrã, que é uma consulta pequena. Não remenda o estado com o conteúdo do evento. É simples, aguenta eventos perdidos e não depende das colunas calculadas virem no evento.

- Tabelas publicadas: `pedidos`, `pedido_linhas`, `disponibilidade`, `contas_mesa`, `pessoas_conta`, `atribuicoes`, `atribuicao_pessoas`, `itens`, `formatos`, `config_diaria` e `dias_regime`.
- Há um canal por aparelho. Os eventos juntam-se durante cerca de 150 ms antes de se refazerem as consultas afetadas.

| Ecrã | Ouve | Quando chega um evento |
|---|---|---|
| Sala, Mesas | `contas_mesa`, `pedidos` | refaz `v_mesas` |
| Sala, Pratos e Sobremesas | `disponibilidade`, catálogo, `dias_regime` | refaz `ementa_do_dia`; avisa no rascunho se já não chega |
| Sala, Mesa / Pedidos / Conta / Dividir | `pedidos`, `pedido_linhas`, `contas_mesa`, tabelas da divisão | refaz `resumo_conta` (estado da cozinha, incluído/extra) |
| Cozinha / Gestão, Pedidos | `pedidos`, `pedido_linhas`, `contas_mesa` | refaz `v_fila_cozinha`; pedido novo → som; cancelado ou mesa mudada → aviso |
| Cozinha / Gestão, Hoje | `disponibilidade` | refaz a tabela |
| Gestão, Mesas | `contas_mesa`, `pedidos`, `pedido_linhas`, tabelas da divisão | refaz `v_mesas` e a conta aberta no ecrã |
| Gestão, Relatórios | — | atualiza ao abrir ou ao carregar em "Atualizar" |

### Quando a ligação cai

- A ligação conta como boa se o canal estiver `SUBSCRIBED` e `navigator.onLine` for verdadeiro. Se não estiver, aparece uma faixa vermelha, "Sem ligação — não é possível enviar", e o Enviar fica bloqueado. O rascunho continua guardado no aparelho.
- Quando a ligação volta, ou quando a app volta ao primeiro plano, refazem-se todas as consultas do ecrã. Os eventos perdidos não são reenviados.
- Se o envio chegar ao servidor mas a resposta se perder, o `id_envio` faz com que tentar outra vez devolva o mesmo pedido.

### iPad da cozinha

- **Som:** o Safari só toca som depois de um toque, por isso o ecrã tem um botão "Ativar som".
- **Ecrã ligado:** a app pede para não apagar o ecrã (Wake Lock), quando o browser o permite. Convém pôr o bloqueio automático do iPad em "Nunca". Fica no README.

---

## 7. Fluxos principais

### 7.1 Pedido com diária e bebida (mesa 7 livre)

1. Sala › Mesas › toca no 7. A mesa está livre, por isso abre logo os Pratos.
2. **+ Panados** abre "Bebida para 1× Panados?", com as bebidas da diária primeiro. Escolhe **Água 1,5 L**. A bebida não fica ligada ao prato: os direitos são da mesa.
3. O rascunho sugere 1 sopa por cada diária nova.
4. **Confirmar:** Panados 9,50 € · Água 1,5 L *incluída* · Sopa *incluída*. O botão diz "Enviar para a cozinha".
5. `criar_pedido`: bloqueia a mesa, abre a conta, desconta a dose de Panados, grava o preço, atribui o número #16 e grava tudo.
6. Em tempo real:
   - na Cozinha aparece o talão "Mesa 7 · #16 · 1× Panados", com som;
   - os ecrãs veem "restam 8";
   - a grelha marca a mesa 7 aberta.

### 7.2 Cafés a mais

A mesa 7 tem 4 diárias e já 4 cafés. No iPhone, Cafés **+** mostra "4 incluídos · 1 extra". Envia; não há comida, por isso não há talão. Na Conta aparece "1× Café · 0,80 €" no Extra.

### 7.3 Esgotar uma dose

- **Sozinha:** quando acaba a última dose, o iPhone mostra "Esgotado" e fica registada a hora.
- **Pela cozinha:** Hoje › Esgotado.
- **Um rascunho que deixou de caber:** fica avisado. Se for enviado na mesma, o servidor recusa tudo com uma frase clara e o rascunho fica intacto.
- **Repor:** em Hoje, muda-se o número de doses ou o "Restam".

### 7.4 Mudar ou juntar mesas

1. Sala › Mesa 3 › Mudar mesa › 7.
2. Se a 7 está livre, a conta passa para a 7. Se a 7 tem conta aberta, o ecrã pergunta "Juntar a conta da mesa 3 à mesa 7?" e as contas juntam-se.
3. Os talões na cozinha passam a dizer "Mesa 7", com o aviso "Mesa 3 → Mesa 7". Os direitos refazem-se com as diárias das duas mesas.

### 7.5 Dividir a conta e fechar (no iPhone)

1. Sala › Mesa 7 › Conta: Pratos, Incluído nas diárias, Extra, total 58,30 €.
2. **Dividir:**
   - **Partes iguais, 4 pessoas:** "14,58 € × 2 · 14,57 € × 2".
   - **Por itens, 3 pessoas:** toca-se num item e depois na pessoa (ou em várias, se for partilhado). "Dividir o resto por todos" reparte o que falta. Cada pessoa vê o seu total.
3. Cada pessoa vai pagar ao balcão com o seu total. Pode marcar-se "já pagou" à medida que as pessoas saem.
4. **Fechar mesa** pede confirmação, avisando se há comida por entregar. A mesa fica livre. Se foi engano, está em "Fechadas hoje" › Reabrir.

### 7.6 Mudar um preço

Gestão › Ementa: o preço muda-se na própria linha e grava ao sair do campo. O iPhone e a impressão passam a mostrar o novo preço. As linhas já pedidas mantêm o preço antigo.

### 7.7 Ver o que mais se vende e exportar

1. Gestão › Relatórios › "Este mês" › Mais vendidos, agrupado por item.
2. Mostra uma tabela com quantidades e valores informativos, do mais vendido para o menos vendido.
3. **CSV** descarrega `vendas_2026-12.csv`, que abre no Excel; **PDF** descarrega a mesma tabela em A4.
4. Em "Diárias" vês, por dia, as doses preparadas, as vendidas, as sobras e a hora a que esgotaram. Ajuda a acertar as doses do dia seguinte.

### 7.8 Imprimir

1. Gestão › Impressão.
2. Escolher "Pratos do dia" (com data) ou "Carta".
3. Escolher o template (o predefinido já vem escolhido).
4. Ver a pré-visualização em A4 e depois imprimir (`window.print()`, CSS `@media print`, `@page A4`) ou guardar em PDF pelo mesmo diálogo.

Os templates são componentes React em `src/templates/`, ligados à tabela `templates` por `registo.ts`.

---

## 8. Riscos e decisões

### Registo de decisões (respostas de 9 dez)

| # | Pergunta | Decisão |
|---|---|---|
| 1 | O que fica incluído quando os direitos não chegam | **O mais caro fica incluído**; em caso de empate, a ordem de chegada |
| 2, 9 | Garrafas | Cada diária tem direito a uma garrafa de vinho **ou** a uma água (0,5 L ou 1,5 L) |
| 3 | Tocar numa mesa livre | Abre logo os Pratos; uma mesa aberta abre a conta |
| 4 | Feriados | Há feriados com os pratos de domingo → `dias_regime`, editável na Gestão |
| 5 | Couvert, entradas, acompanhamentos | Sim. As entradas são sempre as mesmas → tipo `entrada`; couvert e extras → `outro`. Cartas, listas e preços reais chegam amanhã |
| 6 | Mudar de mesa | Sim, enviando tudo para a outra mesa (e juntando, se estiver ocupada). Dividir a conta por pessoas e por itens |
| 7 | Perfis | Três apps: Cozinha (iPad), Sala (iPhone) e Gestão (PC, admin) |
| 8 | Planos | Começar nos gratuitos (Supabase Free e Vercel Hobby) |
| 10 | Direitos ao dividir | A forma mais simples: os direitos são da mesa e a divisão só reparte os valores |
| 11 | Quem faz o quê | iPhone: pedidos e contas (dividir, fechar). PC: configuração, preços, **relatórios do que mais se vende e exportação**. Há um iPad, um iPhone e um PC |
| 12 | Serventes | Uma conta Sala partilhada; não há separação por serventes |
| 13 | Mesas | O iPhone vê, abre e fecha todas as mesas |
| 14 | "Hoje" | No iPad da cozinha e no PC |
| 15 | Relatórios | Os quatro propostos (mais vendidos, diárias, por dia, direitos), exportáveis em **CSV e PDF** |
| 16 | Bebidas da diária | Há uma **lista de bebidas item a item** (Coca-Cola, Sumol, águas, cervejas, vinhos…). Cada uma tem o seu interruptor "conta como bebida da diária": umas estão incluídas e outras não. Ponto de partida: contam os refrigerantes e sumos, as águas, as cervejas e os vinhos da casa; os vinhos de rótulo, a cerveja preta, a Bohemia 1906 e afins são sempre extra |
| 17 | Armazém | Mais tarde, a mesma forma de trabalhar por itens vai servir para um software de gestão de armazém. Agora faz-se primeiro a gestão da operação, deixando o catálogo e as vendas preparados para isso (secção 3) |

### Riscos

| # | Risco | O que proponho |
|---|---|---|
| R1 | **iOS.** O Safari corta as ligações com o ecrã apagado ou com a app em segundo plano. O som só toca depois de um toque. A app instalada tem armazenamento separado do Safari. | Refazer tudo quando a app volta ao primeiro plano; botão "Ativar som"; bloqueio automático do iPad em "Nunca"; testar nos aparelhos reais desde a fase 2. |
| R2 | **Wi-Fi fraco** em parte da sala ou na esplanada. | Envio bloqueado sem ligação, rascunho guardado no aparelho, `id_envio` contra duplicados. Convém confirmar a cobertura nas mesas mais afastadas. |
| R3 | **Planos gratuitos.** O Supabase Free pausa o projeto ao fim de uma semana sem uso (por exemplo, nas férias) e não faz backups. O Vercel Hobby é, pelos termos, para uso não comercial. | Backup semanal automático da base de dados (GitHub Action com `pg_dump` para um sítio privado), na fase 10. Se o projeto pausar nas férias, reativa-se no painel em minutos. Passar a planos pagos fica contigo, quando a app estiver em uso real. O plano gratuito tem lugar para os dois projetos desta app (desenvolvimento e produção), porque os teus outros projetos Supabase estão em pausa. |
| R4 | **Ambiente de testes.** Neste ambiente o Docker está instalado mas não está a correr. | Na fase 1, tento pôr o Docker a correr e uso o Supabase local. Se não der, uso o projeto Supabase de desenvolvimento, nunca o de produção. |
| R5 | **Contas esquecidas abertas** de um dia para o outro. | Sem fecho automático. A grelha marca "aberta desde ontem". |
| R6 | **Um só iPhone e um só iPad.** Se um ficar sem bateria ou avariar, o serviço para. | Qualquer telemóvel, tablet ou o PC abre a app em causa com a palavra-passe certa. Fica explicado no README. Convém ter carregadores (ou uma bateria externa) à mão. |
| R7 | **Divisão por itens com uma linha mista** (por exemplo, 5 cafés com 4 incluídos): o extra fica repartido pelas unidades dessa linha. | É a regra mais simples, e o total da mesa nunca muda. Quem estiver a dividir pode sempre partilhar ou mudar a atribuição. |
| R8 | **Impressão.** Margens, fundos e fontes variam entre browsers. | O PC (Chrome) é o caminho principal. O PDF sai do diálogo de impressão. Testar os teus templates reais cedo. |
| R9 | **Os dados reais chegam amanhã.** | O seed da fase 1 usa as tuas cartas. Onde faltar algo, ficam dados de exemplo marcados como provisórios. |
| R10 | **Os relatórios dependem de dados limpos** (itens desativados em vez de apagados, cancelamentos registados). | Já está garantido pelo modelo. Os relatórios constroem-se depois de a app estar em uso real, para serem validados com dados verdadeiros. |

---

## 9. Plano de fases

Em relação ao teu plano original:

- o deploy e a PWA passam para a fase 2, para testares cedo nos aparelhos reais;
- o ecrã de pedidos da cozinha vem antes das bebidas, sopas e cafés;
- a divisão da conta e os relatórios têm fases próprias;
- os relatórios vêm depois da produção, para serem construídos e validados com dados reais.

| Fase | O que se faz | Pronto e testável no fim |
|---|---|---|
| **1. Base de dados** | Projeto Next.js vazio; Supabase de desenvolvimento; migrações (esquema, funções, views, RLS, Realtime); seed com as tuas cartas; tipos TS; testes pgTAP e de concorrência | `supabase test db` e `npm test` passam todos: a última dose com dois pedidos ao mesmo tempo; 6 porções de picanha (2 doses + 2 meias passam, mais uma meia falha); direitos com o mais caro incluído; cancelar uma diária; mudar e juntar mesas; divisão; RLS dos três papéis |
| **2. Login e as três apps** | Login, encaminhamento por papel, três manifests e ícones, faixa de ligação, deploy de pré-visualização na Vercel | Instalas as três apps no iPhone, no iPad e no PC, e cada uma abre na sua parte e só vê o que é seu |
| **3. Gestão (PC)** | Ementa (edição na linha, formatos, bloco da Diária), Hoje (com data), Definições (categorias, notas, mesas, feriados) | Corriges a carta real e pões as diárias de amanhã |
| **4. Sala: pedidos de comida** | Mesas, Mesa, Pratos (Entradas · Diárias/Domingo · Lista, formatos, notas), rascunho, Confirmar, Enviar, doses ao vivo | Pedes no iPhone e vês as doses descer no PC; esgotar bloqueia logo |
| **5. Cozinha (iPad)** | Talões (entradas primeiro), 5 + "+N", estados com desfazer, cancelados riscados, som, Hoje | A comida de ponta a ponta: pede-se no iPhone e avança-se no iPad até "Entregue" |
| **6. Sala: o resto da conta** | Bebida da diária, sopas sugeridas, cafés, sobremesas, contador de direitos, incluído/extra no Confirmar | 5 cafés com 4 diárias dão 4 incluídos + 1 extra; o vinho fica incluído antes da água |
| **7. Contas e mesas** | Sala: Conta (três partes, total), Pedidos (cancelar e editar), mudar e juntar mesas, fechar, reabrir; Gestão: consulta de mesas | A conta da maquete dá 58,30 €; juntar a mesa 3 à 7 refaz os direitos |
| **8. Dividir a conta** | Partes iguais; por itens com partilhados, "dividir o resto", "já pagou" | Os exemplos de divisão dão certo no ecrã e nos testes |
| **9. Impressão** | Impressão, registo de templates, um template simples para cada tipo, predefinido, A4 e PDF | Imprimes a carta e os pratos de amanhã. A seguir, recriamos os teus templates |
| **10. Produção** | Projeto Supabase de produção (plano gratuito), backup semanal automático, domínio, README final, um serviço de ensaio | A app em uso real, com os dados reais |
| **11. Relatórios** | Os quatro relatórios, períodos, exportação CSV e PDF | Vês o que mais se vendeu nas primeiras semanas, abres o CSV no Excel e descarregas o PDF |

**Infraestrutura (9 dez):**

- **Supabase de desenvolvimento:** criado. Projeto `arcadas-dev` (ref `abcmlnvsugmzuxipzejp`), organização NOVA Group, plano gratuito, região eu-west-3 (Paris).
- **GitHub:** repositório privado `arcadas` por criar. Este documento, o pedido original e a maquete já estão num primeiro commit, pronto a enviar.
- **Vercel:** o projeto cria-se na fase 2, ligado ao repositório, quando houver código para publicar (região de funções `cdg1`, Paris, junto à base de dados).

Commit no fim de cada fase, e paro para confirmares antes de passar à seguinte. O README cobre:

- como correr localmente;
- as variáveis de ambiente;
- como criar as três contas e os perfis;
- como instalar cada app no ecrã inicial;
- o que fazer se um aparelho falhar.
