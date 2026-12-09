# Prompt para o Claude Code — Pedidos e Ementa (Restaurante Arcadas)

Vamos construir uma app web simples para substituir o bloco de papel dos pedidos num restaurante pequeno. Lê tudo antes de começar.

## Antes de qualquer código: plano e arquitetura

**Não escrevas código, não cries o projeto e não mexas no Supabase nem na Vercel até eu aprovar um plano.** O primeiro passo é só pensar e escrever. Entrega-me um documento de arquitetura (`ARQUITETURA.md`) com:

1. **Resumo** do que entendeste da app, nas tuas palavras, e as dúvidas ou contradições que encontraste neste pedido.
2. **Estrutura do projeto**: pastas, rotas do Next.js por perfil (Sala / Cozinha), componentes principais e onde vive cada regra.
3. **Modelo de dados final**: tabelas, campos, tipos, chaves, índices, restrições e o porquê das escolhas que mudares em relação ao que está abaixo.
4. **Lógica no servidor**: as funções SQL (`criar_pedido`, `resumo_conta`, cancelamentos, estados, `fechar_mesa`), com o pseudocódigo de cada uma, e como tratas a concorrência das doses e o cálculo de incluído / extra.
5. **Segurança**: políticas RLS por papel e o que cada perfil pode ler e escrever.
6. **Tempo real**: que canais, que tabelas e como cada ecrã se atualiza.
7. **Fluxos principais** passo a passo: pedido com diária e bebida, cafés a mais, esgotar uma dose, fechar mesa, mudar um preço, imprimir.
8. **Riscos e decisões em aberto**, com a tua recomendação para cada uma.
9. **Plano de fases** com o que fica pronto e testável no fim de cada uma.

Espera pela minha aprovação explícita. Se eu pedir mudanças, atualiza o `ARQUITETURA.md` antes de avançar. Só depois começas a programar, fase a fase, com commits no fim de cada uma, e confirmas comigo antes de passar à fase seguinte.

## Contexto

- O empregado (perfil **Sala**) faz os pedidos num **iPhone**, à mesa.
- A cozinha (perfil **Cozinha**, que também é o **administrador**) usa um **iPad** na horizontal. Pode ainda abrir o mesmo perfil num PC, sobretudo para imprimir.
- A app é também a **base de dados da ementa** do restaurante: pratos, bebidas, sobremesas, descrições, formatos e preços, e o preço da diária com o que inclui. Na Gestão atualizam-se os nomes e os preços e acrescentam-se pratos novos.
- Serve ainda para **imprimir** a carta e os pratos do dia, com templates à escolha, para pôr nas capas das mesas (os clientes escolhem em papel, não num ecrã).
- Para a **cozinha só vai a comida** (pratos). Bebidas, sopas, cafés e sobremesas são da sala: ficam só registados na conta da mesa.
- Sem pagamentos nem faturação. O total da mesa é só informativo; a fatura continua a sair do programa de faturação certificado.
- Interface toda em português de Portugal.

### Pratos
- **Diárias**: pratos do dia, de segunda a sábado, mudam todos os dias. Vendem-se à **dose** (1 pessoa), ao preço único da diária.
- **Lista**: todos os dias, sempre os mesmos.
  - Só **dose** (1 pessoa): francesinha, bife à casa, costeletão.
  - **Meia dose** (1 pessoa) ou **dose** (2 pessoas): prego no prato, bacalhau à casa, bacalhau assado, bacalhau cozido, picanha, naco.
- **Domingo**: pratos fixos que só existem ao domingo, à **meia dose** (1 pessoa) ou **dose** (2 pessoas): cozido à portuguesa, vitela estufada, leitão assado no forno, carneiro à moda de Monção.
- Para 3 pessoas pede-se 3 meias, ou 1 dose + 1 meia.
- Os formatos de cada prato têm de ser configuráveis na Gestão, sem mexer no código.

### O que a diária inclui
Cada diária dá direito a **1 bebida, 1 sopa e 1 café**. A app conta os direitos por mesa e marca sozinha o que é incluído e o que é extra.
- Bebidas que podem contar como bebida da diária: vinho da casa em garrafa (verde branco, verde tinto, maduro branco, maduro tinto), Super Bock ou Sagres 0,33, minis, Cergal de litro, água 0,5 L e 1,5 L, sumos.
- Bebidas sempre extra: vinhos de rótulo, cerveja preta, Bohemia 1906 e afins.
- Cada bebida tem um campo editável "conta como bebida da diária".
- Pratos à lista e de domingo não dão direitos.

### Sobremesas
- Mudam sempre (às vezes 3, às vezes 5, caseiras ou não). Funcionam como as diárias: todos os dias escolhem-se as que há e as fatias ou doses disponíveis ("só restam 2 fatias").
- São sempre extra e vão só para a conta.

## Stack

- Next.js (App Router) + TypeScript + Tailwind.
- Supabase: Postgres, Realtime e Auth.
- Alojamento na Vercel, com deploy a partir do GitHub.
- PWA: manifest, ícone e modo standalone, para abrir em ecrã inteiro a partir do ecrã inicial do iPhone e do iPad.

## Autenticação e perfis

- Duas contas no Supabase Auth: uma `sala` e uma `cozinha`. Tabela `perfis (user_id, papel)`.
- Depois do login, a sessão fica guardada no aparelho.
- A Sala só vê os ecrãs da Sala. A Cozinha vê os ecrãs da Cozinha e a Gestão.
- RLS ativo em todas as tabelas, com políticas por papel.

## Modelo de dados

- `categorias (id, nome, ordem)`: secções da carta.
- `itens (id, nome, descricao, tipo, destino, direito_diaria, categoria_id, ativo, na_carta, ordem)`: catálogo único e ementa do restaurante.
  - `tipo`: `diaria`, `lista`, `domingo`, `bebida`, `sopa`, `cafe`, `sobremesa`.
  - `destino`: `cozinha` (pratos) ou `sala` (o resto).
  - `direito_diaria`: `bebida`, `sopa`, `cafe` ou `nenhum`. Diz que direito da diária o item pode gastar. Ex.: vinho da casa = `bebida`; vinho de rótulo = `nenhum`.
- `formatos (id, item_id, nome, pessoas, porcoes, preco, ordem)`: formatos e preços de cada item. Ex.: Picanha → "Meia dose" (1 pessoa, 1 porção) e "Dose" (2 pessoas, 2 porções). Francesinha → só "Dose". Diárias, bebidas, sopa, café e sobremesas têm um só formato. Nas diárias, `preco` a null quer dizer que usa o preço da diária.
- `config_diaria (preco, inclui, bebidas, sopas, cafes)`: linha única. Preço da diária, texto do que inclui e direitos por diária (1, 1, 1).
- `disponibilidade (id, data, item_id, porcoes_iniciais, porcoes_restantes, esgotado)`: única por (data, item_id). `porcoes_restantes` a null quer dizer sem limite.
  - Diárias e sobremesas: só aparecem no dia se tiverem linha nesta tabela para essa data.
  - Lista: aparece todos os dias. Domingo: só ao domingo. Bebidas, sopa e café: sempre. Nestes casos, a linha só existe se a cozinha quiser pôr limite ou marcar como esgotado.
- `templates (id, nome, para, componente, predefinido, ativo)`: `para` é `carta` ou `pratos_do_dia`. `componente` é a chave do componente React do template.
- `notas_rapidas (id, texto, ordem)`: seed com "sem arroz", "com salada", "sem batata", "bem passado".
- `mesas (numero, ativa)`.
- `contas_mesa (id, mesa_numero, aberta_em, fechada_em)`: só pode haver uma conta aberta por mesa.
- `pedidos (id, conta_id, numero_do_dia, estado, criado_em, atualizado_em)`: estados `por_comecar`, `em_preparacao`, `pronto`, `entregue`, `cancelado`. Só se aplicam às linhas de cozinha.
- `pedido_linhas (id, pedido_id, item_id, formato_id, quantidade, preco_unitario, nota, cancelada, criado_em)`: `preco_unitario` é copiado no momento do pedido, para que uma mudança de preço não altere contas antigas.

Usa migrações SQL versionadas e gera os tipos TypeScript a partir do Supabase.

## Regras de negócio (no servidor, não só na interface)

1. Função Postgres `criar_pedido(mesa_numero, linhas jsonb)`, numa só transação:
   - abre uma conta para a mesa se não houver nenhuma aberta;
   - calcula as porções de cada linha (`quantidade × formatos.porcoes`);
   - para os itens com linha em `disponibilidade` nesse dia, bloqueia-a com `FOR UPDATE`, recusa se estiver `esgotado` e, se houver limite, confirma que há porções suficientes e desconta-as;
   - recusa diárias e sobremesas que não estejam no dia, e pratos de domingo fora do domingo (hora de Europe/Lisbon);
   - se faltar alguma porção, falha com um erro claro (qual item e quantas restam), e nada é gravado;
   - grava o `preco_unitario` de cada linha (o preço do formato ou, nas diárias sem preço próprio, o preço da diária);
   - atribui `numero_do_dia` sequencial.
2. **Incluído ou extra** calcula-se na conta, não se grava na linha (por ex. numa view ou função `resumo_conta(conta_id)`):
   - direitos da conta = soma das diárias não canceladas × `config_diaria.bebidas / sopas / cafes`;
   - para cada tipo de direito, as linhas com esse `direito_diaria` ordenadas por `criado_em` gastam os direitos unidade a unidade; as unidades até esgotar os direitos ficam **incluídas** (preço 0), as restantes ficam **extra** (`preco_unitario`);
   - itens com `direito_diaria = nenhum` são sempre extra;
   - uma linha com quantidade 4 pode ficar dividida (ex. 3 incluídos + 1 extra);
   - acrescentar ou cancelar uma diária volta a fazer as contas.
3. Funções `cancelar_linha` e `cancelar_pedido`: devolvem as porções. A Sala só pode cancelar linhas de cozinha enquanto o pedido está em `por_comecar`. Linhas de sala podem ser canceladas enquanto a conta estiver aberta. A Cozinha pode sempre.
4. Mudança de estado só para a frente (por_comecar → em_preparacao → pronto → entregue), feita pela Cozinha. Prevê também um "desfazer" para o estado anterior, para toques por engano.
5. `fechar_mesa(mesa_numero)`: fecha a conta aberta.
6. O mesmo item com notas ou formatos diferentes fica em linhas separadas.
7. De segunda a sábado há Diárias + Lista. Ao domingo há Domingo + Lista.
8. Só as linhas com `destino = cozinha` aparecem no iPad. Um envio sem nenhuma linha de cozinha não cria cartão.

## Tempo real

- Subscrições Supabase Realtime para `pedidos`, `pedido_linhas`, `disponibilidade` e `contas_mesa`.
- O iPhone atualiza as porções restantes ao vivo e marca um item como "Esgotado" quando chega a 0 ou quando a cozinha o marca. Um formato que gaste mais porções do que as que restam fica bloqueado (ex.: resta 1 porção de picanha → "Meia" ativo, "Dose" bloqueado).
- O iPad recebe os pedidos novos sem fazer refresh, com um aviso sonoro opcional.
- Mostra um aviso no topo quando a ligação cai e bloqueia o envio até a ligação voltar.

## Ecrãs

### iPhone — Sala (mobile-first, botões grandes, uso com uma mão)
1. **Mesas**: grelha de números, com as mesas de conta aberta destacadas.
2. **Mesa (conta)**: o que a mesa já tem, um contador de direitos ("3 diárias · bebidas 2/3 · sopas 3/3 · cafés 0/3") e botões para acrescentar: Pratos, Bebidas, Sopas, Cafés, Sobremesas.
3. **Pratos**: dois separadores, **Diárias** e **Lista** (ao domingo, **Domingo** e **Lista**). Em Diárias, os pratos do dia com as doses restantes e botões − / +. Em Lista e Domingo, cada prato com um botão por formato (ex. "Meia" / "Dose", com quantas pessoas serve) e − / +. O + fica bloqueado quando não há porções suficientes. "Adicionar nota" abre os botões rápidos (seleção múltipla) e um campo de texto livre, e cria uma linha separada.
4. **Bebida da diária**: ao adicionar uma diária, abre logo "Bebida?" com as bebidas que contam como da diária em primeiro lugar, e as outras por baixo, marcadas "extra". Pode saltar-se.
5. **Sopas**: ao enviar diárias, sugere uma sopa por diária, ajustável com − / +.
6. **Cafés**: − / + rápido, mostrando quantos ficam incluídos e quantos extra (ex. 4 cafés com 3 diárias → "3 incluídos · 1 extra").
7. **Sobremesas**: as do dia, com as fatias que restam.
8. **Confirmar e enviar**: resumo com incluídos e extras marcados. O botão diz "Enviar" (e "Enviar para a cozinha" quando há pratos).
9. **Pedidos da mesa**: pedidos enviados com o estado da cozinha. Permite editar ou cancelar conforme as regras.

### iPad — Cozinha (horizontal)
1. **Pedidos**: só comida. Cartões com aspeto de talão de papel, lado a lado, por ordem de chegada. Mostra os 5 primeiros não entregues e um botão "+N pedidos" para ver os seguintes. Cada cartão tem: número da mesa em grande, hora, nº do pedido, linhas como "2× Frango" ou "1× Bacalhau à casa · meia dose", e notas destacadas noutra cor. A cor do cartão segue o estado. Um botão grande avança o estado. Os pedidos entregues saem da fila.
2. **Mesas**: grelha de mesas. Tocar numa mostra o resumo da conta aberta em duas partes, **Incluído na diária** e **Extra**, com linhas agrupadas por item e formato, quantidades, preços, notas, hora de abertura e **total** (diárias + pratos + extras). Botão "Fechar mesa", com confirmação. Indica que o total é informativo.
3. **Hoje**: diárias e sobremesas do dia com doses e fatias (definir e corrigir a qualquer hora), e para lista, domingo e bebidas marcar esgotado ou pôr limite.
4. **Ementa** (Gestão): criar, editar e desativar itens de todos os tipos (nome, descrição, tipo, categoria, se aparece na carta, se conta como direito da diária, ordem) e gerir os formatos de cada um (nome, pessoas, porções, preço). Nome e preço editáveis diretamente na linha, para atualizar depressa. Bloco da Diária: preço, texto do que inclui e direitos por diária.
5. **Outras definições**: categorias, notas rápidas, mesas.
6. **Impressão** (abaixo).

### Impressão
- Rota `/imprimir` com duas opções: **Carta** (itens com `na_carta`, agrupados por categoria, com formatos e preços) e **Pratos do dia** (diárias e sobremesas da data escolhida, com o preço da diária e o que inclui).
- Escolha do template (lista vinda de `templates`, filtrada por `para`), pré-visualização, impressão em A4 com CSS `@media print` e opção de guardar em PDF.
- Cada template é um componente React isolado numa pasta `templates/`, que recebe os dados já preparados. Um registo mapeia a chave `componente` ao componente. Acrescentar um template = criar o componente + inserir uma linha em `templates`. Na Gestão marca-se o predefinido de cada tipo.
- Por agora, cria um template simples e limpo para cada tipo. Vou enviar os templates atuais do restaurante para os recriar depois.
- Formatação de preços em euros, estilo português (ex. 12,50 €).

## Qualidade

- Testa as funções SQL, sobretudo:
  - a concorrência das doses: dois pedidos simultâneos para a última dose;
  - a mistura de formatos: 6 porções de picanha → 2 doses + 2 meias passam, e uma meia a mais falha;
  - os direitos: 3 diárias + 4 cafés → 3 incluídos, 1 extra; 3 diárias + 1 vinho de rótulo + 3 águas → vinho extra, 3 águas incluídas; cancelar uma diária volta a fazer as contas.
- Seed de desenvolvimento:
  - diárias: Frango, Panados, Filetes, Peru;
  - lista com Dose (1 pessoa): Francesinha, Bife à casa, Costeletão;
  - lista com Meia dose (1 pessoa) + Dose (2 pessoas): Prego no prato, Bacalhau à casa, Bacalhau assado, Bacalhau cozido, Picanha, Naco;
  - domingo com Meia dose (1 pessoa) + Dose (2 pessoas): Cozido à portuguesa, Vitela estufada, Leitão assado no forno, Carneiro à moda de Monção;
  - bebidas que contam na diária: Vinho da casa verde branco, verde tinto, maduro branco, maduro tinto (garrafa), Super Bock 0,33, Sagres 0,33, Mini, Cergal 1 L, Água 0,5 L, Água 1,5 L, Sumo; bebidas extra: um vinho de rótulo de exemplo, Cerveja preta, Bohemia 1906;
  - Sopa do dia e Café;
  - duas sobremesas de exemplo;
  - preços de exemplo, claramente marcados como provisórios (vou pôr os reais na Gestão), e uma `config_diaria` de exemplo;
  - 12 mesas e as notas rápidas.
- README com: como correr localmente, variáveis de ambiente, como criar as duas contas e como instalar a app no ecrã inicial do iPhone e do iPad.

## Fases de trabalho

1. Projeto Next.js, Supabase, migrações, RLS, seed e funções SQL com testes (incluindo `resumo_conta`).
2. Login e perfis, com o routing por papel.
3. iPad: Ementa, Hoje e outras definições.
4. iPhone: mesas, conta da mesa e pedido de pratos, com as doses em tempo real.
5. iPhone: bebidas da diária, sopas, cafés e sobremesas, com o contador de direitos.
6. iPad: ecrã de pedidos com cartões, estados e "+N".
7. Mesas: resumo com incluído / extra / total e fechar mesa (iPad), e pedidos da mesa (iPhone).
8. Impressão: carta e pratos do dia, com templates.
9. PWA e deploy na Vercel.

Fora de âmbito nesta fase: pagamentos, faturação, impressora de cozinha, ecrã de bar e pedidos de bebidas fora das refeições (já se podem registar na conta, mas sem ecrã próprio).
