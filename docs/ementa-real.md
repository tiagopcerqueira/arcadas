# Ementa real (recebida a 10 de dezembro de 2026)

Esta é a base do seed da fase 1. As fontes originais estão em `docs/ementas/`.

| Ficheiro | O que é | O que se usa |
|---|---|---|
| `folha-semana.html` | Folha A4 dos dias de semana: prato do dia e lista | **Tudo.** Os preços certos são os das folhas |
| `folha-domingo.html` | Folha A4 de domingo: pratos de domingo e lista | **Tudo** |
| `folha-take-away-domingo.html` | Folha A4 do take-away de domingo: ½ dose e 1 dose | **Tudo** |
| `carta.pdf` | Carta antiga em Word (Entradas, Peixe, Carne, Domingo) | **Só as entradas** |

As três folhas são pequenos editores no browser. Guardam os pratos e os esgotados só nesse computador (`localStorage`). A app passa a fazer o mesmo a partir da base de dados (secção 7.8 do `ARQUITETURA.md`).

---

## Diária (dias de semana)

- **Preço:** 9,50 €.
- **Inclui:** pão · sopa · comida · bebida · café.
- **Pratos do dia que estão na folha:** Arroz de Cabidela, Costeletas à Salsicheiro, Barrigas Grelhadas, Costeletas Grelhadas, Panados e Solha Frita.

Os pratos do dia mudam todos os dias. Cada um fica no catálogo como item do tipo `diaria`, para se reaproveitar. Em "Hoje" escolhe-se quais saem e quantas doses há.

## Entradas (da carta em PDF)

| Entrada | Preço | Nota |
|---|---|---|
| Presunto Serrano | 4,00 € | |
| Queijo da Casa | 4,00 € | |
| Bolinhos de Bacalhau | 5,00 € | |
| Rissóis | 5,00 € | Dois formatos: Camarão e Carne |
| Alheira | 6,00 € | |
| Orelha com Molho Verde | 10,00 € | |
| Tábua Mista | 12,00 € | queijo da casa, presunto serrano e chouriço |

## À lista (folhas de semana e de domingo)

| Prato | Preço |
|---|---|
| Francesinha | 12,00 € |
| Prego no Prato | 13,00 € |
| Bife à Casa | 17,00 € |
| Bacalhau à Casa | 20,00 € |
| Costeletão | 20,00 € |
| Picanha | 23,00 € |
| Naco | 24,00 € |

A lista é a mesma todos os dias. Na folha, cada prato pode ser riscado quando esgota.

## Domingo ("Só aos domingos")

| Prato | Preço |
|---|---|
| Carneiro à Moda de Monção (Foda) | 17,00 € |
| Leitão no Forno | 18,00 € |
| Vitela Estufada com Batata Assada | 17,00 € |
| Cozido à Portuguesa | 15,00 € |

A folha de domingo imprime também a lista.

## Take-away de domingo

Encomendas pelo telefone (a folha ainda tem `000 000 000`), com levantamento entre as 12h00 e as 14h00.

| Prato | ½ dose | 1 dose |
|---|---|---|
| Carneiro à Moda de Monção (Foda) | 16,00 € | 22,00 € |
| Leitão no Forno | 16,00 € | 22,00 € |
| Vitela Estufada com Batata Assada | 14,00 € | 18,00 € |
| Cozido à Portuguesa | 12,00 € | 15,00 € |
| Bacalhau à Casa | 20,00 € | 40,00 € |
| Costeletão | — | 20,00 € |
| Picanha | — | 23,00 € |
| Naco | — | 24,00 € |

Os preços do take-away são outros e há ½ dose. No catálogo ficam como **formatos de take-away** dos mesmos itens. Assim, as doses vendidas para fora saem das mesmas porções do dia que as da sala.

---

## Como entra no catálogo

| Categoria | Tipo | Formatos na sala | Formatos no take-away |
|---|---|---|---|
| Entradas | `entrada` | Dose (Rissóis: Camarão, Carne) | — |
| Pratos do dia | `diaria` | Dose, sem preço próprio (usa os 9,50 € da diária) | — (a confirmar) |
| À lista | `lista` | Dose | Bacalhau à Casa: ½ e 1 dose; Costeletão, Picanha, Naco: 1 dose |
| Domingo | `domingo` | Dose | ½ dose e 1 dose |

## O que ainda falta para o seed

- **Bebidas:** a lista item a item, com o preço e com a indicação de quais contam como bebida da diária (decisão 16).
- **Sobremesas** e os seus preços.
- **Sopa e café fora da diária:** os preços. A maquete usa um café a 0,80 €.
- **Pão e couvert à lista:** cobra-se? (na diária está incluído)
- **Meias doses na sala:** há meia dose de algum prato da lista ou da diária?
- **Telefone das encomendas** para a folha de take-away.
- **Mesas:** números, lugares e zonas (sala, esplanada…). Um esboço ou uma fotografia da sala chega para o mapa.

Enquanto isto não chega, o seed usa dados de exemplo marcados como provisórios (risco R9).
