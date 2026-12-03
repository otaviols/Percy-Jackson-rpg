# Livro do Mestre — RPG Mitos v1.0.0

> Ferramentas para o mestre rodar uma campanha: monstros, suvenires, tabelas, NPCs, recuperação.

---

*Então você quer mestrar o mundo que está tentando matar todo mundo. Respeito.*

*Você não precisa ser bonzinho com os jogadores, precisa ser coerente. Os monstros mordem pra valer, as profecias se cumprem do jeito mais cruel possível e os deuses quase nunca aparecem na hora em que deviam. Mas no meio do perigo também tem riso, amizades improváveis e aquele momento em que um bando de adolescentes faz algo impossível.*

*Este livro reúne monstros para soltar, tesouros para recompensar e o que você precisa para escrever uma profecia que assombre a mesa. Use com a leveza do Rick e a mão firme das Moiras. Uma morte de PJ na hora certa a mesa vai lembrar por anos.*

---

## Sumário

- [1. Princípios de mestre](#1-princípios-de-mestre)
- [2. Monstros (Bestiário)](#2-monstros)
  - 2.1 Como ler · 2.2 Sistema de Tier · 2.3 Dano padrão · 2.4 Montando um encontro · Tier 1 · Tier 2 · Tier 3 · Tier 4
- [3. Suvenires e drops](#3-suvenires-e-drops--regras-gerais)
- [4. Recuperação (referência rápida)](#4-recuperação--referência-rápida)
- [5. Itens mágicos](#5-itens-mágicos)
  - 5.1 Consumíveis · 5.2 Armas · 5.3 Armaduras · 5.4 Acessórios · 5.5 Ferramentas míticas · 5.6 Artefatos lendários · 5.7 Itens únicos de herói · 5.8 Relíquias de campanha · 5.9 Dádivas divinas
- [6. Tabelas de críticos](#6-tabelas-de-críticos)
  - 6.1 Erros (1d100) · 6.2 Acertos (1d20)
- [7. NPCs recorrentes](#7-npcs-recorrentes)
- [8. Profecia e escala narrativa](#8-profecia-e-escala-narrativa)
- [9. Economia, moedas e loja](#9-economia-moedas-e-loja)
- [10. O Acampamento e o entre-aventuras](#10-o-acampamento-e-o-entre-aventuras)

---

## 1. Princípios de mestre

Dicas curtas para conduzir uma campanha de RPG Mitos:

**Tom de jogo:**
- **Humor + perigo lado a lado.** Os livros do Rick Riordan são engraçados, mas as ameaças são reais. Não tenha medo de matar PJs em momentos dramáticos.
- **Mundo moderno com mitologia escondida.** Centauros na escola, sátiros como conselheiros, Olimpo no 600º andar do Empire State. Os mortais não veem (Mistério).
- **Conflitos familiares importam.** A maior parte da emoção vem de ter um pai/mãe divino ausente, irmãos rivais, ou bênção de uma deusa ciumenta.

**Escala de poder:**
- **Nível 1–5:** semideuses descobrindo poderes, treinando. Combatem Tier 1 (cães infernais, harpias).
- **Nível 6–10:** missões importantes. Combatem Tier 2 (dracaenae, ciclopes, esfinges).
- **Nível 11–15:** heróis em ascensão. Confrontam Tier 3 (mantícoras, minotauros, drakons).
- **Nível 16–20:** lendários. Enfrentam Tier 4 (Cérbero, Campe, Tifão). Atenção: Gigantes e Tifão **só morrem definitivamente com ajuda divina direta** (regra do cânone).

**Profecia:**
- Toda campanha grande tem **uma profecia central** que guia o arco. Ver seção 8.
- Use as habilidades de profecia do Apolo (**Profecia Pessoal** — Escolha nv 15; **Profecia Auxiliar** — magia nv 13) e o Oráculo de Delfos para distribuir pistas aos jogadores. Ver seção 8.3.

**Encontros:**
- **Aleatórios:** 1 monstro Tier 1-2 por sessão é razoável.
- **Chefões:** monstros Tier 3+ devem ter contexto narrativo (missão específica, traição, profecia se realizando).
- **Diplomacia:** muitos monstros podem ser negociados (Esfinge, Empousai). Recompense criatividade dos jogadores.

**Mortes de PJ:**
- Permita que aconteçam quando narrativamente justas.
- Néctar/Ambrosia salvam quem está morrendo; quem já morreu só volta por intervenção divina, e com custo (sequela, dívida, ferimento grave).
- Em campanhas longas, considere "queda em Tártaro" como alternativa à morte: o PJ desce ao submundo e os outros precisam resgatá-lo.

## 2. Monstros

> Bestiário consolidado. Cada criatura tem: stats, ataques, habilidades, comportamento e suvenires.

### 2.1. Como ler uma ficha

```
#### [Nome]
> Categoria · Tamanho · Tier · Origem
> Resumo curto

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |

**Atributos:** For · Des · Int · Car
**Resistência:** bônus de cada atributo nos testes de resistência
**No turno:** quantos ataques o monstro faz e quais
**Ataques:** nome: dano (e efeito no acerto)
**Habilidades especiais:** imunidades, resistências, poderes
**Comportamento:** como luta e quando foge
**Suvenires (1d20):** o que pode deixar
```

- **Ataque** é o bônus de todas as rolagens de ataque do monstro: d20 + Ataque contra a AC do herói. Ele vem do Tier (2.2) e já inclui atributo e treino; é o equivalente ao BDP de um herói. Não some o modificador de atributo.
- **DC** é a dificuldade de tudo o que o monstro obriga o herói a testar (veneno, olhar, canto, agarrão, derrubar): **8 + Ataque**. Quando o texto da ficha cita "For DC 14", o número já é esse. Quatro fichas têm DCs próprias, de propósito: Leão da Neméia, Atlas, Cronos e Caríbdis.
- **Resistência** é o que o monstro soma quando testa contra a DC de um herói: modificador do atributo + bônus de resistência do Tier.
- **Deslocamento** funciona como o dos heróis (9 m por turno). "Voo", "nado" e "escalada" são outros modos de movimento; "não anda" quer dizer que só tem aquele modo.
- **No turno:** o monstro usa o Feito para fazer os ataques dessa linha, além do Deslocamento. Ele também tem 1 Reflexo por rodada, que normalmente gasta em **Bote** (um ataque da lista contra quem sai do alcance dele), e usa Gestos quando a ficha disser. Monstros não têm Rompante.
- **Ataques sem alcance escrito são corpo a corpo:** 1,5 m para criaturas Pequenas e Médias, 3 m para Grandes e 4,5 m para Enormes ou maiores. O número depois dos dados já é o modificador de atributo. O tipo de dano segue o nome (mordida, presa e ferrão: perfurante; garra e lâmina: cortante; soco, cauda, chifrada e pisão: contundente), a não ser que a ficha diga outro.
- **Ataques que pedem teste** (Olhar, Canto, Sopro, Cuspe em cone) não rolam ataque: cada alvo testa contra a DC. "1× a cada 2 turnos" quer dizer que, depois de usar, o monstro passa o turno seguinte sem aquele ataque.
- **Fibra de chefe.** Todo monstro Tier 4, e qualquer monstro que o Mestre ponha como chefe solitário de um encontro, aguenta melhor o controle do grupo inteiro em cima dele:
  - **Teimosia:** quando falha num teste de resistência, pode passar nele. **2× por combate** (Titãs, 3×; chefe de Tier 1 a 3, 1×). O Mestre decide depois de ver o dado.
  - **Não cede:** quando sai de **Atordoado**, **Confuso**, **Fascinado**, **Inconsciente**, **Paralisado** ou **Petrificado**, fica imune àquela condição até o fim do próximo turno dele.
  - Sem isso, quatro heróis que se revezam em sono, confusão e encanto deixam um chefe sem jogar. Com isso, o controle ainda funciona, mas não toda rodada.
- **Imunidade, resistência e fraqueza** seguem o Jogador 8.7 (resistência = metade, fraqueza = +50%). Termos como empurrar, queda, voo, terreno difícil e escuridão também estão lá.
- **Tamanho:** Pequeno e Médio ocupam 1,5 m; Grande, 3 m; Enorme, 4,5 m; Imenso, 6 m ou mais; Colossal é do tamanho de um prédio. Agarrar só funciona contra criaturas até uma categoria acima da sua (Jogador 6.3.1).

### 2.2. Sistema de Tier
Cada monstro tem um **Tier de desafio** que indica o nível de personagem para o qual é apropriado:

| Tier | Faixa de nível | Descrição | XP de referência | Bônus de ataque | Bônus de resistência | DC |
|---|---|---|---|---|---|---|
| 1 | nv 1-5 | Encontros básicos, treino, escaramuças | 15–40 | +4 | +2 | 12 |
| 2 | nv 6-10 | Desafios médios, missões importantes | 40–90 | +6 | +3 | 14 |
| 3 | nv 11-15 | Bosses de missão, eventos grandes | 90–200 | +8 | +4 | 16 |
| 4 | nv 16-20 | Lendários, finais de campanha | 250–600 | +10 | +5 | 18 |

> **Como o monstro rola.** **Ataque:** d20 + **bônus de ataque do Tier** contra a AC do herói (o bônus já embute atributo e treino — não some o mod). **Resistência:** d20 + **mod do atributo** + **bônus de resistência do Tier** contra a DC do herói. Modificadores da ficha ("+2 no acerto em matilha", variante Alfa) somam por cima. Criaturas sem Tier (Hipocampo, Pégaso, Ophiotaurus) usam Tier 1; antagonistas humanos usam o Tier da faixa do grupo.

> **O XP reflete o desafio, não o PV.** Um monstro de pouco PV mas quase impossível de matar (o Leão da Neméia) vale como um chefe. Criaturas que vêm **em enxame** (Gegêneris, Hidra por cabeça, Esparto) listam XP **por unidade** — some conforme a horda. Use a faixa acima como cola e ajuste pela ameaça real que a criatura representou.

### 2.3. Dano padrão por tipo de ataque
Quando o monstro não tem ataque explícito, use a tabela base:

| Ataque | Dano |
|---|---|
| Soco | 1d10 + mdf |
| Chute | 2d6 + mdf |
| Mordida | 3d4 + mdd |
| Arranhão | 2d4 + mdd |
| Arranhão duplo | 2d8 + mdd |
| Cuspe de fogo | 4d8 (1× por turno) |
| Cuspe de veneno | 4d8 (1× por turno) |
| Rabada/Caudada | 2d8 + mdf |
| Chifrada | 3d6 + mdf |
| Bicada | 2d4 + mdd |
| Voadora | 2d8 + mdf |
| Cabeçada | 3d4 + mdf |

### 2.4. Montando um encontro

O **XP** de cada monstro (seção 2.2) também serve de **orçamento de ameaça**. Para montar um encontro equilibrado:

1. Escolha a **dificuldade** e multiplique o valor abaixo pelo **número de heróis** → esse é o **orçamento de XP** do encontro.
2. Junte monstros cujos XP **somados** caibam no orçamento.

**Orçamento de XP por herói** (pelo nível médio do grupo):

| Nível | Fácil | Padrão | Difícil | Mortal |
|---|---|---|---|---|
| 1 | 10 | 15 | 25 | 30 |
| 2 | 15 | 20 | 25 | 35 |
| 3 | 15 | 25 | 30 | 40 |
| 4 | 20 | 25 | 35 | 45 |
| 5 | 20 | 30 | 45 | 55 |
| 6 | 25 | 35 | 45 | 60 |
| 7 | 25 | 35 | 50 | 60 |
| 8 | 25 | 40 | 55 | 65 |
| 9 | 30 | 45 | 60 | 75 |
| 10 | 35 | 50 | 65 | 80 |
| 11 | 45 | 65 | 90 | 110 |
| 12 | 45 | 70 | 90 | 115 |
| 13 | 55 | 85 | 110 | 140 |
| 14 | 60 | 90 | 115 | 145 |
| 15 | 60 | 90 | 120 | 150 |
| 16 | 75 | 110 | 140 | 175 |
| 17 | 80 | 115 | 155 | 190 |
| 18 | 80 | 120 | 160 | 195 |
| 19 | 85 | 125 | 165 | 200 |
| 20 | 90 | 135 | 175 | 215 |

> **Orçamento total = valor da tabela × nº de heróis.** O que cada dificuldade quer dizer: **fácil** gasta cerca de 15% do PV somado do grupo, **padrão** cerca de 30%, **difícil** metade, e **mortal** três quartos, com boa chance de alguém cair. A tabela foi calculada com um grupo-tipo (um guerreiro, um semideus de linha de frente, um arqueiro e um conjurador) contra monstros medianos de cada Tier; grupos muito otimizados aguentam um degrau acima.

**Regra do bando (ação-economia).** Muitos inimigos agem mais vezes do que um só. Se o encontro tiver **mais monstros que heróis**, multiplique o XP somado dos monstros por **1,25** antes de comparar ao orçamento. Já um **chefe solitário** pode custar até **1,5×** o orçamento e ainda ser justo, porque o grupo inteiro concentra o ataque nele.

**Exemplos (grupo de 4 heróis):**
- **Nv 2, padrão** → 4 × 20 = **80 XP.** Ex.: 2 Harpias (35 + 35 = 70). ✓
- **Nv 8, padrão** → 4 × 40 = **160 XP.** Ex.: 2 Empousai (80 + 80). ✓
- **Nv 13, difícil** → 4 × 110 = **440 XP.** Ex.: Minotauro (100) + 2 Lobisomens de Lycaon (220) + uma Fúria (90) = 410. ✓
- **Nv 18, padrão** → 4 × 120 = **480 XP.** Ex.: 1 Gigante (350) como chefe, com 1 Fúria (90) ao lado. ✓
- **Nv 4, chefe** → padrão 4 × 25 = 100, × 1,5 = **150.** Ex.: 1 Minotauro (100) como chefe da missão. ✓

> **Quantos encontros por dia?** O orçamento mede um encontro só. Com os descansos normais (dois curtos de 50% e um longo por dia, Jogador 9.1), um grupo aguenta **3 a 5 encontros padrão** entre um descanso longo e outro; a reserva de PM de um conjurador que solta a melhor magia dele toda rodada dura uns **2 a 3 combates**. Se quiser pressão de recursos, negue os descansos curtos (perseguição, prazo, terreno hostil) em vez de inflar os encontros.

> **Sem tempo para contas?** Regra de bolso para um encontro padrão com 4 heróis: **4 monstros Tier 1** (nv 1-5), **3 monstros Tier 2** (nv 6-10), **2 a 3 monstros Tier 3** (nv 11-15) ou **1 monstro Tier 4** com um ou dois ajudantes (nv 16-20). No começo de cada faixa, tire um monstro; no fim, ponha um.

> **Cuidado com instakills e controle.** Algumas criaturas (Medusa, Sereia, Cão Infernal em emboscada) podem tirar um herói da luta com **um** teste falho. Num grupo pequeno, isso pesa mais que o XP sugere — dê aos heróis pistas (Saber dos Monstros) e rotas de fuga.

> **Tier 4 é chefe, não tropa.** Um monstro Tier 4 tem centenas de PV e bate como um caminhão: contra 4 heróis do nível 16 a 20, **um só** já é um encontro padrão. Quatro de uma vez matam o grupo. Lembre da **Fibra de chefe** (2.1). Para variar o combate no nível alto, cerque o chefe Tier 4 com monstros Tier 3 ou use bandos de Tier 3 com variantes (**Alfa**, **Veterano**), em vez de empilhar lendários.

---

### Tier 1 — Monstros básicos (nv 1-5)

#### Cão Infernal
> Besta sombria · Grande · Tier 1 · Origem grega
> *Um rottweiler do tamanho de um caminhão, feito de sombra e ódio, que adora aparecer do nada — de noite, calado, já em cima de você. Nem todo cão infernal é inimigo, mas aposte que sim até provarem o contrário.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 29 | 10 | 15 m | +2 | **+4** | **12** | 20 |

**Atributos:** For 12 (+1) · Des 14 (+2) · Int 9 (−1) · Car 10 (0)

**Resistência:** For +3, Des +4, Int +1, Car +2

**No turno:** 1 ataque: Mordida **ou** Garras.

**Ataques:**
- **Mordida:** 3d4 + 1
- **Garras:** 2d4 + 2

**Habilidades especiais:** Visão noturna perfeita. Pode "saltar das sombras" como Gesto (próximo ataque com vantagem se em ambiente escuro).

**Comportamento:** Ataca o alvo mais frágil. Foge se ferido a < 25% PV.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 1, 5, 17 | Presa (troféu) |
| 7-10 | Pele (1d4: tapete ou cobertor +1 AC quando vestido) |
| 19 | Garra (1d4: adaga +2 dano contra criaturas das trevas) |

#### Karpoi
> Espírito do grão · Pequeno · Tier 1 · Origem grega
> *Parecem cupidos fofinhos feitos de trigo — até abrirem a boca cheia de dentes. Servem Demeter, mas em bando e com fome viram um problema rural surpreendentemente sério.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 23 | 8 | 9 m | +2 | **+4** | **12** | 20 |

**Atributos:** For 11 (0) · Des 15 (+2) · Int 8 (−1) · Car 8 (−1)

**Resistência:** For +2, Des +4, Int +1, Car +1

**No turno:** 1 ataque: Arranhão.

**Ataques:**
- **Arranhão:** 2d4 + 2

**Habilidades especiais:** **Virar grãos** (Reflexo, 1× por combate): quando um ataque o acertaria, ele se desfaz em grãos e não sofre dano desse ataque nem de nenhum outro até o início do próximo turno dele. **Medo do sol:** se começa o turno sob luz solar direta, testa Car (Resistência) contra DC 12; na falha, gasta o turno fugindo para a sombra.

**Comportamento:** Ataca em bando quem estiver perto de plantações e cereais; vira grãos e foge quando sobra só um.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Semente (fruto curativo: ao comer, cura 1d6 PV) |

#### Cabras Carnívoras
> Besta corrupta · Médio · Tier 1 · Origem cretense
> *Cabras que comem carne e andam em bando. Uma sozinha chega a ser engraçada; seis cercando você no meio de um pasto, nem tanto.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 17 | 8 | 12 m | +1 | **+4** | **12** | 15 |

**Atributos:** For 10 (0) · Des 12 (+1) · Int 6 (−2) · Car 8 (−1)

**Resistência:** For +2, Des +3, Int +0, Car +1

**No turno:** 1 ataque: Chifrada **ou** Mordida.

**Ataques:**
- **Chifrada:** 3d6
- **Mordida:** 3d4 + 1

**Habilidades especiais:** **Em manada:** +2 dano se há 3 ou mais cabras vivas a 3 m. **Doença:** quem é acertado pela Mordida testa For DC 12; na falha, ganha 1 nível de exaustão (6.5.1 do Jogador), no máximo 1 por combate.

**Comportamento:** Cercam o alvo mais próximo e só recuam quando a manada cai para menos de 3.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 5 | Chifre (adaga +1 dano) |
| 15 | Pele (jaqueta +1 AC) |

#### Zumbis Armados
> Morto-vivo · Médio · Tier 1 · Origem helênica
> *Soldados mortos há séculos, ainda em formação, ainda empunhando a lâmina enferrujada com que morreram. Não sentem dor, não sentem medo e não param — até alguém decapitá-los ou tacar fogo. Recomendo o fogo.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 34 | 8 | 6 m | +1 | **+4** | **12** | 28 |

**Atributos:** For 10 (0) · Des 12 (+1) · Int 4 (−3) · Car 4 (−3)

**Resistência:** For +2, Des +3, Int −1, Car −1

**No turno:** 1 ataque: Espada antiga **ou** Soco podre.

**Ataques:**
- **Espada antiga:** 3d6
- **Soco podre:** 2d4 contundente + 1d4 necrótico

**Habilidades especiais:** **Imune** a charme, medo, paralisia, sono. **Fraqueza a fogo.** **Teimoso:** ao cair a 0 PV, levanta com 1 PV no início do próximo turno dele, a menos que o golpe final tenha sido de fogo ou um crítico corpo a corpo (decapitado).

**Comportamento:** Avançam em linha reta contra quem estiver mais perto; não fogem nem negociam.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 1 | Osso (troféu) |
| 10 | Espada antiga (espada comum, sem bônus) |

#### Venti
> Espírito do vento · Médio · Tier 1 · Origem itálica
> *Rajadas de vento com atitude. Voam, cortam e somem antes de você revidar. Empurrar não adianta (são feitos de ar), mas fogo resolve — eles odeiam fogo.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 33 | 10 (em voo: 13) | voo 12 m (não anda) | +3 | **+4** | **12** | 20 |

**Atributos:** For 10 (0) · Des 16 (+3) · Int 12 (+1) · Car 10 (0)

**Resistência:** For +2, Des +5, Int +3, Car +2

**No turno:** 1 ataque: Rajada de Ar **ou** Voo Cortante.

**Ataques:**
- **Rajada de Ar:** 2d6 + 3 (alcance 5 m)
- **Voo Cortante:** 3d4 + 3

**Habilidades especiais:** Voa naturalmente. **Imune a empurrão e derrubada** (etéreo). **Fraqueza a fogo.**

**Comportamento:** Atacam de longe com Rajada e mudam de alvo a cada turno; se dispersam quando metade do grupo cai.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 5 | "Pó de Vento" (frasco — pode ser usado 1× para criar pequeno redemoinho) |

#### Pássaro de Estinfália
> Ave gigante · Pequeno · Tier 1 · Origem grega
> *Aves de bico e penas de bronze que atiram as penas como facas e quase sempre aparecem em bando. Héracles as espantou com barulho, e barulho alto ainda funciona.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 18 | 12 (em voo: 15) | 6 m, voo 15 m | +3 | **+4** | **12** | 25 |

**Atributos:** For 8 (−1) · Des 16 (+3) · Int 6 (−2) · Car 4 (−3)

**Resistência:** For +1, Des +5, Int +0, Car −1

**No turno:** 1 ataque: Bicada **ou** Lança Penas.

**Ataques:**
- **Bicada:** 2d4 + 3
- **Lança Penas:** 2d6 perfurante (alcance 30 m); no acerto, o alvo fica **Sangrando** (1d4 por turno, 2 turnos)

**Habilidades especiais:** Voa (15 m/turno). **Em bando:** +2 dano se 5+ presentes.

**Comportamento:** Ficam no alto e lançam penas em quem está sem cobertura; barulho forte (sino, címbalo, explosão) espanta o bando por 1d4 turnos.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 3 | Pena (1d20 quantidade — troféu) |
| 6 | Bico (troféu) |
| 10 | Garra (troféu) |

#### Telequine
> Forjador marinho · Médio · Tier 1 · Origem grega
> *Criaturas do mar com corpo de foca e cara de cachorro, que forjavam metal antes de Hefesto e nunca perdoaram os deuses. Espertos e rancorosos, fabricam armas no meio da briga. No cânone, trabalharam para Cronos nas forjas do Monte Santa Helena.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 38 | 11 | 9 m, nado 12 m | +2 | **+4** | **12** | 30 |

**Atributos:** For 12 (+1) · Des 15 (+2) · Int 12 (+1) · Car 8 (−1)

**Resistência:** For +3, Des +4, Int +3, Car +1

**No turno:** 2 ataques, em qualquer combinação de Soco metálico e Forjar Lâmina.

**Ataques:**
- **Soco metálico:** 2d4 + 1
- **Forjar Lâmina (cria pequena lâmina e arremessa):** 2d6 (alcance 10 m)

**Habilidades especiais:** Fala. Fora de combate, forja pequenos objetos de metal em minutos. Resistência a fogo.

**Comportamento:** Preferem armadilhas e emboscadas perto de forjas e da água; fogem pelo mar quando estão perdendo.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 5 | Chave inglesa mágica (martelo +2 dano) |
| 15 | Pele endurecida (couro reforçado +3 AC) |

#### Catoblepas
> Besta venenosa · Grande · Tier 1 · Origem helênica
> *Um bicho lento e feio, com uma cabeça pesada demais para o pescoço. O perigo está no bafo venenoso e no olhar que paralisa de medo. Dá para fugir, desde que ninguém fique parado na frente dele.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 29 | 11 | 6 m | +0 | **+4** | **12** | 20 |

**Atributos:** For 12 (+1) · Des 10 (0) · Int 8 (−1) · Car 8 (−1)

**Resistência:** For +3, Des +2, Int +1, Car +1

**No turno:** 1 ataque: Chifre, **ou** Sopro Venenoso no lugar dele. Olhar Mortífero é um Gesto.

**Ataques:**
- **Sopro Venenoso (cone 3 m):** 4d4 veneno, For DC 12 para metade; na falha, o alvo também fica doente: −2 em todos os testes por 24 horas
- **Chifre:** 2d6 + 1

**Habilidades especiais:** **Olhar Mortífero** (Gesto, 1× por combate): uma criatura a até 9 m que o veja testa Car DC 12; na falha, fica **Atordoado** por 1 turno, travada de terror.

**Comportamento:** Lento e mal-humorado: usa o Olhar no primeiro herói que se aproxima e o Sopro quando é cercado.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 7 | Chifre (anel +1 Car) |
| 15 | Pele (touca +1 AC contra venenos) |

#### Harpia
> Ave humanoide · Médio · Tier 1 · Origem grega
> *Mulheres-aves rápidas, barulhentas e de mãos leves — voam, arranham e somem com o que era seu antes de você gritar. Cuide da mochila. E da cabeça.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 32 | 12 (em voo: 15) | 6 m, voo 15 m | +3 | **+4** | **12** | 35 |

**Atributos:** For 10 (0) · Des 16 (+3) · Int 12 (+1) · Car 14 (+2)

**Resistência:** For +2, Des +5, Int +3, Car +4

**No turno:** 1 ataque: Garras, **ou** Voo de Captura no lugar dele.

**Ataques:**
- **Garras:** 2d6 + 3
- **Voo de Captura:** uma criatura Média ou menor adjacente testa For DC 12; na falha, a harpia a agarra e sobe até 10 m com ela (Jogador 8.7, carregar pelo ar). Para escapar, a vítima gasta o Feito e testa For DC 12; a harpia também a solta se sofrer 10 ou mais de dano num golpe.

**Habilidades especiais:** Voa (15 m/turno). **Roubar:** quando acerta as Garras, pode pegar 1 item pequeno que o alvo carrega à vista (não arma empunhada nem armadura). **Fraqueza a fogo.**

**Comportamento:** Mergulha, rouba e sobe de novo; prefere alvos isolados e foge levando o que pegou quando perde metade do PV.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Asa (capa +5 m de voo por 1 uso) |
| 15 | Garra (anel +2 Des) |

#### Hipocampo
> Cavalo-marinho mítico · Grande · Tier 1 · Origem grega
> *Cavalo na frente, peixe atrás, e leal a quem cheira a maresia. Filho de Poseidon ganha carona; o resto, no máximo, um olhar desconfiado. Raramente briga — mas pisoteia muito bem quando precisa.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 30 | 12 (em água: 14) | 3 m, nado 24 m | +2 | **+4** | **12** | — (raramente combate) |

**Atributos:** For 14 (+2) · Des 14 (+2) · Int 10 (0) · Car 12 (+1)

**Resistência:** For +4, Des +4, Int +2, Car +3

**No turno:** 1 ataque: Pisotear **ou** Mordida.

**Ataques:**
- **Pisotear:** 2d6 + 2
- **Mordida:** 1d8

**Habilidades especiais:** Aquático. Em viagem, cobre até 90 m por turno na água. Pode carregar 2 pessoas. Obedece filhos de Poseidon/Netuno.

**Comportamento:** Só luta para defender o rebanho ou um filho de Poseidon; foge para o fundo quando ferido.

**Suvenires:** Aliado natural — normalmente sem drops. Se hostil (raro), 1d20=15: escama (talismã, vantagem em testes aquáticos por 1 dia, 1 uso).

#### Lobo de Lupa
> Besta selvagem · Médio · Tier 1 · Origem romana
> *Os lobos de Lupa testam quem chega ao Acampamento Júpiter. Caçam em grupo, farejam o medo de longe e costumam poupar quem os enfrenta de cabeça erguida. Quem foge vira presa.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 22 | 13 | 15 m | +3 | **+4** | **12** | 18 |

**Atributos:** For 13 (+1) · Des 16 (+3) · Int 8 (−1) · Car 10 (0)

**Resistência:** For +3, Des +5, Int +1, Car +2

**No turno:** 1 ataque: Mordida, **ou** Salto no lugar dela se andou 4 m em linha reta neste turno.

**Ataques:**
- **Mordida:** 2d6 + 1
- **Salto (após mover 4 m):** 2d4 + 1; o alvo testa For DC 12 ou fica **Caído**

**Habilidades especiais:** **Em matilha:** +2 no acerto se houver outro lobo a 3 m do alvo. Faro aguçado (vantagem em rastreio). Poupa quem demonstra valor (decisão do Mestre).

**Comportamento:** A matilha testa o grupo antes de matar: ataca, recua e observa. Poupa quem mostra coragem; foge se o alfa cair.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Pele (1d2: capa ou luva +1 Des) |

---

### Tier 2 — Monstros médios (nv 6-10)

#### Dracaenae
> Mulher-serpente · Médio · Tier 2 · Origem grega
> *Da cintura para cima, guerreira; da cintura para baixo, duas caudas de serpente e zero paciência. Inteligentes, organizadas e quase sempre em maior número — o tipo de inimigo que monta a emboscada e ainda critica a sua postura de luta.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 53 | 13 | 9 m | +2 | **+6** | **14** | 55 |

**Atributos:** For 12 (+1) · Des 14 (+2) · Int 12 (+1) · Car 8 (−1)

**Resistência:** For +4, Des +5, Int +4, Car +2

**No turno:** 2 ataques: Mordida Venenosa e Cauda Esmagadora.

**Ataques:**
- **Mordida Venenosa:** 2d6 + 1d4 veneno
- **Cauda Esmagadora:** 2d6 + 1

**Habilidades especiais:** Pele de cobra (+2 AC inerente, já incluso). **Imune a paralisia.** **Veneno:** quem é acertado pela Mordida testa For DC 14; na falha, fica **Envenenado** e sofre 1d4 veneno por turno, por 3 turnos.

**Comportamento:** Lutam em pares, cercando um alvo; preferem quem está sem armadura pesada.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 2, 10 | Cauda (chicote dano normal +3) |
| 7, 15 | Pele (1d2: cinto ou bota +2 Des) |

#### Empousai
> Vampira encantadora · Médio · Tier 2 · Origem grega
> *Aparecem como a pessoa mais bonita da festa, sorriem e puxam conversa. Quando você repara na perna de bronze e na perna de jumento, já é tarde. Servem a Hécate, bebem sangue e têm uma preferência especial por semideuses.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 54 | 13 | 12 m | +4 | **+6** | **14** | 80 |

**Atributos:** For 13 (+1) · Des 18 (+4) · Int 15 (+2) · Car 9 (−1 / +3 quando transformada)

**Resistência:** For +4, Des +7, Int +5, Car +2

**No turno:** 2 ataques: Garras e Mordida. A sedução da Forma de Mulher Bela substitui os dois.

**Ataques:**
- **Garras:** 2d6 + 4
- **Mordida:** 1d8 perfurante + 1d4 necrótico; ela recupera PV igual ao dano necrótico

**Habilidades especiais:** **Forma de Mulher Bela:** fora de combate, parece uma moça bonita (Domínio da Névoa contra DC 14 revela a verdade). **Sedução** (Feito, no lugar dos ataques): uma criatura a até 9 m que a veja testa Car DC 14; na falha, fica **Encantada** por ela e **Atordoada** até o fim do próximo turno dela.

**Comportamento:** Abrem com a Sedução e atacam quem ficou sozinho; fogem quando a farsa é descoberta e estão em desvantagem.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 3, 19 | Perna de bronze (1d4: clava ou martelo +2 dano) |
| 1, 6, 13 | Perna de jumento (troféu) |
| 15 | Presa (1d6: brinco +3 Car). Podem cair 2 presas. |

#### Ciclopes
> Gigante de um olho · Grande · Tier 2 · Origem grega
> *Gigantes de um olho só, fortes o bastante para arremessar um carro. Os selvagens comem gente e são fáceis de enganar; os civilizados forjam armas para os deuses, como Tyson, meio-irmão de Percy. Os que aparecem na estrada costumam ser do primeiro tipo.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 48 | 13 | 9 m | +2 | **+6** | **14** | 65 |

**Atributos:** For 16 (+3) · Des 14 (+2) · Int 11 (0) · Car 9 (−1)

**Resistência:** For +6, Des +5, Int +3, Car +2

**No turno:** 2 ataques, em qualquer combinação de Soco Bruto e Arremesso de Pedra.

**Ataques:**
- **Soco Bruto:** 3d8 + 3
- **Arremesso de Pedra:** 2d6 + 3 (alcance 20 m)

**Habilidades especiais:** **Olho único:** antes de rolar, um atacante pode mirar no olho: o ataque tem **desvantagem** e, se acertar, é **crítico automático** com +5 de dano. Pode lançar pedras de até 30 kg.

**Comportamento:** Arremessam pedras de longe e partem para o Soco quando o alvo chega perto; brigam até o fim por comida ou por ordem do dono.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 5 | Pele (1d6: jaqueta +1 For) |

#### Lestrigões
> Canibal gigante · Grande · Tier 2 · Origem grega
> *Gigantes canibais do norte, enormes e sempre com fome. Em O Mar de Monstros, eles se disfarçaram de alunos numa aula de educação física e jogaram queimada com bolas de bronze em chamas, então fogo não os incomoda muito.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 42 | 12 | 9 m | +2 | **+6** | **14** | 55 |

**Atributos:** For 15 (+2) · Des 14 (+2) · Int 8 (−1) · Car 6 (−2)

**Resistência:** For +5, Des +5, Int +2, Car +1

**No turno:** 2 ataques: Mordida e Soco de Pedra.

**Ataques:**
- **Mordida:** 3d6 + 2
- **Soco de Pedra:** 2d8 + 2

**Habilidades especiais:** **Resistência a fogo** (metade do dano). **Imune a frio.**

**Comportamento:** Caçam em grupo, jogando bolas de fogo e pedras antes de partir para cima; querem comer, não negociar.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 5-17 | Pele (1d4: jaqueta com resistência a fogo, metade do dano) |

#### Sereias
> Encantadora marítima · Médio · Tier 2 · Origem grega
> *Mulheres-pássaro que vivem em ilhas e cantam o que cada um mais quer ouvir. Quem escuta segue o canto, feliz, até as pedras. De perto são frágeis; o difícil é chegar perto sem ouvir. Cera nos ouvidos ainda funciona.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 20 | 10 | 3 m, voo 12 m, nado 12 m | +0 | **+6** | **14** | 60 |

**Atributos:** For 8 (−1) · Des 10 (0) · Int 12 (+1) · Car 18 (+4)

**Resistência:** For +2, Des +3, Int +4, Car +7

**No turno:** Canto Hipnótico **ou** 1 ataque de Garras.

**Ataques:**
- **Garras (fracas):** 1d6
- **Canto Hipnótico:** cada criatura a até 30 m que ouça testa Car DC 14; na falha, fica **Fascinada** e, em vez de ficar parada, gasta o Deslocamento indo até a sereia (ou levando o barco até ela). Testa de novo no fim de cada turno dela; acaba com sucesso, depois de 5 turnos, com dano ou se um aliado a sacudir. Tapar os ouvidos dá imunidade ao canto.

**Habilidades especiais:** Frágeis em corpo a corpo. **Imunes a sono.**

**Comportamento:** Ficam fora de alcance, cantando; quando alguém chega perto, atacam com as garras e fogem se a vítima resiste.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 5 | Escama (colar +1 Car) |

#### Pegasus
> Cavalo alado · Grande · Tier 2 · Origem grega
> *Cavalo com asas e bom gosto: só anda com quem merece. Voa rápido, carrega dois e salva o seu dia — se você for o tipo de herói digno de uma carona. Trate com respeito; Pégaso tem memória.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 50 | 14 | 15 m, voo 24 m | +3 | **+6** | **14** | — (raramente combate) |

**Atributos:** For 16 (+3) · Des 16 (+3) · Int 12 (+1) · Car 14 (+2)

**Resistência:** For +6, Des +6, Int +4, Car +5

**No turno:** 1 ataque: Pisotear, **ou** Voo de Carga no lugar dele depois de voar 5 m em linha reta.

**Ataques:**
- **Pisotear:** 3d6 + 3
- **Voo de Carga:** 4d4 + 3 (após carregada de 5+ m)

**Habilidades especiais:** Em viagem, voa até 90 m por turno. Carrega 2 pessoas. Obedece heróis honrados.

**Comportamento:** Selvagens fogem de briga; se acuados ou defendendo o dono, atacam com Voo de Carga.

**Suvenires:** Aliado natural — normalmente sem drops.

#### Touros de Bronze
> Autômato bélico · Grande · Tier 2 · Origem grega
> *Touros de metal, imunes a fogo, imunes a charme e absolutamente sem senso de humor. Carregam em linha reta como um trem desgovernado — o que, convenientemente, também é o jeito mais fácil de fazê-los errar o alvo. Pense rápido e saia da frente.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 80 | 16 | 12 m | +0 | **+6** | **14** | 90 |

**Atributos:** For 18 (+4) · Des 10 (0) · Int 6 (−2) · Car 8 (−1)

**Resistência:** For +7, Des +3, Int +1, Car +2

**No turno:** 2 ataques: Chifrada e Patada.

**Ataques:**
- **Chifrada:** 3d8 + 4
- **Patada:** 2d8 + 4

**Habilidades especiais:** **Imune a fogo** (incluindo fogo grego). **Imune a charme.** **Carga:** se moveu 5 m em linha reta antes do ataque, +1d6 dano.

**Comportamento:** Carregam contra o alvo mais próximo e voltam a carregar; não sentem dor e não fogem.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 5 | Chifre (lança de bronze celestial +3 dano) |
| 15 | Placa de couro (armadura média +5 AC) |

#### Esfinge
> Enigmista carnívora · Grande · Tier 2 · Origem grega/egípcia
> *Antes de te comer, ela faz uma pergunta. Acertou? Você passa. Errou? Vira refeição. É um leão alado com diploma — a única monstra capaz de te matar por você ter ido mal na prova. Estude.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 70 | 14 | 12 m, voo 18 m | +2 | **+6** | **14** | 90 |

**Atributos:** For 14 (+2) · Des 14 (+2) · Int 18 (+4) · Car 14 (+2)

**Resistência:** For +5, Des +5, Int +7, Car +5

**No turno:** 2 ataques: Garras e Mordida. O Enigma Sagrado é um Gesto, antes de atacar.

**Ataques:**
- **Garras:** 2d8 + 2
- **Mordida:** 3d6 + 2

**Habilidades especiais:** **Voa.** **Enigma Sagrado:** Gesto, antes de atacar: faz uma pergunta enigmática a uma criatura que a ouça; o alvo testa Int DC 14 ou fica **Atordoado** por 1 turno, pensando. Pode ser convencida a deixar passar se respondida corretamente (3 perguntas).

**Comportamento:** Prefere o enigma à luta e só ataca quem erra ou tenta passar sem responder; respeita quem acerta as três perguntas.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Pena (vantagem em testes de Int por 1 dia, 1 uso) |
| 15 | Garra (espada curta +3 dano) |

#### Grifo
> Híbrido alado · Grande · Tier 2 · Origem grega
> *Metade águia, metade leão, cem por cento territorial — e com mania de pega-pega por tudo que brilha. Voa rápido, mergulha mais rápido e leva embora o que conseguir agarrar (você incluído). Não acene com nada reluzente.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 58 | 14 (em voo: 16) | 9 m, voo 18 m | +3 | **+6** | **14** | 70 |

**Atributos:** For 16 (+3) · Des 16 (+3) · Int 9 (−1) · Car 10 (0)

**Resistência:** For +6, Des +6, Int +2, Car +3

**No turno:** 2 ataques: Garras e Bicada.

**Ataques:**
- **Garras:** 2d6 + 3
- **Bicada:** 2d8 + 3

**Habilidades especiais:** **Voa** (18 m/turno). **Rapina:** quando acerta as Garras numa criatura Pequena, ela testa For DC 14; na falha, o grifo a leva para o ar (Jogador 8.7, carregar pelo ar; escapar: Feito e For DC 14). Também pode pegar um objeto solto. **Mergulho:** após voar 6 m em linha reta, +1d6 dano.

**Comportamento:** Defende o ninho e o ouro; ataca do alto, leva alvos pequenos e foge se perde metade do PV longe do ninho.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 5 | Pena (1d2: amuleto +1 Des ou flecha +1d6) |
| 15 | Garra (adaga +2 dano) |

#### Cavalos de Diomedes
> Cavalos carnívoros · Grande · Tier 2 · Origem grega
> *Cavalo é fofo, certo? Esses não. São carnívoros, andam em manada e ficam mais perigosos quanto mais ferido você está. Só se domam com correntes de bronze celestial — e, mesmo assim, guardam rancor.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 48 | 12 | 18 m | +2 | **+6** | **14** | 60 |

**Atributos:** For 16 (+3) · Des 14 (+2) · Int 5 (−3) · Car 6 (−2)

**Resistência:** For +6, Des +5, Int +0, Car +1

**No turno:** 2 ataques: Mordida e Coice.

**Ataques:**
- **Mordida:** 3d6 + 3
- **Coice:** 2d8 + 3; o alvo testa For DC 14 ou fica **Caído**

**Habilidades especiais:** **Em manada:** +2 dano se houver 3+ a 5 m. **Sede de sangue:** +1d6 dano contra alvos já feridos (PV ≤ 50%). Só podem ser domados com correntes de bronze celestial.

**Comportamento:** Atacam primeiro o alvo mais ferido; só param de lutar se forem acorrentados ou alimentados.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 7-12 | Crina (corda resistente, ou tira de montaria: +1 acerto montado) |

#### Espartos
> Morto-vivo guerreiro · Médio · Tier 2 · Origem grega
> *Plante dentes de dragão, colha um pelotão de esqueletos com espada. O detalhe chato: despedace um e ele se remonta no turno seguinte, feito um móvel de montar do inferno. Fogo, esmagamento total ou uma bênção divina — escolha o seu, e seja rápido.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 30 | 14 | 9 m | +2 | **+6** | **14** | 50 |

**Atributos:** For 14 (+2) · Des 13 (+1) · Int 6 (−2) · Car 4 (−3)

**Resistência:** For +5, Des +4, Int +1, Car +0

**No turno:** 1 ataque: Espada ou lança.

**Ataques:**
- **Espada ou lança:** 2d8 + 2

**Habilidades especiais:** **Recomposição:** ao cair a 0 PV, reergue-se com **metade do PV** no início do próximo turno — a menos que o golpe final tenha sido de **fogo**, um crítico de arma **contundente** ou um poder **radiante**. **Imune** a veneno, charme, medo e paralisia. Surgem em grupo (semeados juntos).

**Comportamento:** Lutam em formação, como soldados; obedecem a quem os semeou e não fogem.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 1 | Dente de dragão (replantável: semeia 1 Esparto aliado; 1 uso) |
| 10 | Espada antiga (espada comum, sem bônus) |

#### Escorpião Gigante
> Aberração do Labirinto · Grande · Tier 2 · Origem grega
> *Do tamanho de um carro, com uma cauda que fura armadura. Sai da areia ou do chão do Labirinto sem aviso, e o veneno faz o resto.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 44 | 15 | 12 m | +2 | **+6** | **14** | 55 |

**Atributos:** For 15 (+2) · Des 14 (+2) · Int 3 (−4) · Car 6 (−2)

**Resistência:** For +5, Des +5, Int −1, Car +1

**No turno:** 3 ataques: 2 Pinças e Ferrão Venenoso.

**Ataques:**
- **Pinça:** 2d6 + 2 (no acerto, o alvo fica **Restrito** — agarrado —, For DC 14 para soltar)
- **Ferrão Venenoso:** 2d8 perfurante; o alvo testa For DC 14 ou fica **Envenenado** e sofre 2d6 veneno por turno, por 3 turnos

**Habilidades especiais:** **Emboscada da areia:** espera enterrado e costuma pegar o grupo de **surpresa** (Jogador 8.1.1); carapaça (+2 AC, já incluso).

**Comportamento:** Espera enterrado, ataca de surpresa, prende com as pinças e ferroa quem está preso.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Ferrão (adaga envenenada, +3 dano) |
| 15 | Carapaça (escudo +2 AC) |

---

### Tier 3 — Monstros poderosos (nv 11-15)

#### Mantícora
> Quimera mortal · Grande · Tier 3 · Origem persa/grega
> *Cara de gente, corpo de leão, asas de morcego e uma cauda que dispara espinhos feito metralhadora. Some no escuro, atira de longe e tem aquele sorriso de quem já te venceu. Spoiler: o Dr. Thorn era um desses.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 150 | 12 (invisível: +4) | 12 m | +3 | **+8** | **16** | 165 |

**Atributos:** For 14 (+2) · Des 16 (+3) · Int 15 (+2) · Car 10 (0)

**Resistência:** For +6, Des +7, Int +6, Car +4

**No turno:** 2 ataques: Garras e Mordida. Lança Espinhos da Cauda é um Gesto (1× por turno).

**Ataques:**
- **Garras:** 2d6 + 3
- **Mordida:** 2d8 + 2
- **Lança Espinhos da Cauda:** 2d6 + 3 (alcance 30 m)

**Habilidades especiais:** **Pelagem de sombra:** +4 AC na penumbra ou no escuro. **Voa** (15 m/turno). **Espinhos da cauda regeneram** 1 por turno (limite 10).

**Comportamento:** Atira espinhos de longe e foge para o alto quando o grupo se aproxima; fala e tenta enganar antes de atacar.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 2 | Garra (anel +1 Des e +1 For) |
| 7, 16 | Rabo (chicote de espinhos: 1d8 espinhos × +2 dano cada) |
| 4, 12 | Pele (mochila +2 For) |

#### Leão da Neméia
> Besta lendária · Grande · Tier 3 · Origem grega
> *Pele dourada que nenhuma lâmina atravessa — bater nele é como bater num cofre. O truque, que Hércules já sabia: o couro é à prova de tudo, menos por dentro. Faça-o abrir a boca. Ou traga ferro estígio e seja prático.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 30 | 19 | 12 m | +2 | **+8** | **16** | 100 (PV baixo, mas dificílimo de matar — o XP reflete o desafio, não o PV) |

**Atributos:** For 14 (+2) · Des 14 (+2) · Int 8 (−1) · Car 10 (0)

**Resistência:** For +6, Des +6, Int +3, Car +4

**No turno:** 2 ataques: Mordida e Garras.

**Ataques:**
- **Mordida:** 3d8 + 2
- **Garras:** 2d6 + 2

**Habilidades especiais:** **AC 19** (pele dourada). **Pele invulnerável:** imune a todo dano que venha de fora, exceto armas de **ferro estígio**. **Abrir a boca:** um herói adjacente gasta o Feito e testa For contra DC 18; no sucesso, a boca fica aberta até o início do próximo turno do leão, e ataques e poderes contra a boca o ferem normalmente.

**Comportamento:** Ataca o mais forte primeiro e não foge; se perceber que alguém tenta abrir a boca dele, foca nesse herói.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| Garantido | **Pele** (jaqueta +4 a +8 AC), se morto adequadamente |

#### Gegêneris
> Gigantes da terra · Grande · Tier 3 · Origem grega
> *Brotam do chão com seis braços e zero noção do que fazer com eles além de socar. Burros como uma porta, fortes como um trator e em número que assusta. Clava e martelo ricocheteiam neles — escolha outra coisa.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 29 (uma cabeça do grupo) | 12 | 9 m | +0 | **+8** | **16** | 60 (por unidade) |

**Atributos:** For 16 (+3) · Des 10 (0) · Int 6 (−2) · Car 8 (−1)

**Resistência:** For +7, Des +4, Int +2, Car +3

**No turno:** 6 ataques de Soco (um por braço), contra um ou mais alvos ao alcance.

**Ataques:**
- Soco 1d4 + 3

**Habilidades especiais:** Sai do chão. **Resistência a impacto contundente** (metade do dano de clavas, martelos, etc).

**Comportamento:** Brotam em grupo e socam o que estiver ao alcance; burros demais para recuar.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Mão (luva +1 For) |

#### Fúrias
> Demônia alada · Médio · Tier 3 · Origem grega
> *As cobradoras do Hades: velhas aladas em chamas que aparecem quando alguém merece pagar. Voam, chicoteiam fogo e não esquecem uma dívida. A boa notícia? Se você está do lado de Hades, uma palavra dele e elas batem em retirada.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 64 | 11 (em voo: 14) | 9 m, voo 15 m | +2 | **+8** | **16** | 90 |

**Atributos:** For 12 (+1) · Des 14 (+2) · Int 16 (+3) · Car 6 (−2)

**Resistência:** For +5, Des +6, Int +7, Car +2

**No turno:** 2 ataques: Garras Flamejantes e Chicote em Chamas.

**Ataques:**
- **Garras Flamejantes:** 2d8 + 1d6 fogo
- **Chicote em Chamas:** 3d6 + 1d6 fogo (alcance 5 m)

**Habilidades especiais:** **Voa.** **Imune a fogo.** **Servem Hades:** um filho de Hades ou Plutão pode gastar o Feito e testar Car contra DC 16; no sucesso, uma Fúria que o ouça vai embora.

**Comportamento:** Perseguem um alvo marcado (quem ofendeu Hades) e ignoram o resto até derrubá-lo; recuam se o alvo for protegido por um filho de Hades.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 4, 13 | Pele (1d2: pulseira ou luva +2 Des) |
| 15 | Chicote flamejante (+10 dano de fogo, encantado) |

#### Tia M. (Medusa)
> Górgona lendária · Médio · Tier 3 · Origem grega
> *Não. Olhe. Nos olhos. Dela. Cabelo de serpentes, garras afiadas e um olhar que te vira estátua de jardim. Lute pelo reflexo — espelho, lâmina polida, tela de celular, o que tiver. E cuidado: a cabeça dela continua perigosa mesmo depois de decepada.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 90 | 12 | 9 m | +2 | **+8** | **16** | 105 |

**Atributos:** For 12 (+1) · Des 14 (+2) · Int 16 (+3) · Car 8 (−1 · ou +3 com cabeça coberta)

**Resistência:** For +5, Des +6, Int +7, Car +3

**No turno:** Garras (1 ataque) e Olhar Petrificador (teste de resistência, não rolagem de ataque).

**Ataques:**
- **Olhar Petrificador:** uma criatura a até 9 m que a encare testa Car DC 16; na falha, fica **Petrificada** (Jogador 6.5). Se a Medusa morrer, as vítimas voltam ao normal em 1d6 dias; se não, só um poder divino as desfaz. Lutar de olhos fechados ou pelo reflexo dá imunidade, mas o herói fica **Cego** em relação a ela.
- **Garras:** 3d6 + 2

**Habilidades especiais:** **Serpentes do cabelo:** além dos ataques, 1× por turno mordem uma criatura adjacente: 1d6 perfurante + 1d4 veneno. Sua cabeça mantém poder mesmo após decapitada (cuidado!).

**Comportamento:** Conversa, oferece comida e tenta fazer o herói olhar para ela; só parte para as garras quando o grupo está de olhos fechados.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | **Cabeça** (item lendário em saco: 1× uso, transforma 1 alvo em pedra com Car DC 18) |

#### Skolopendra
> Centopeia marinha gigantesca · Enorme · Tier 3 · Origem grega
> *Imagine uma centopeia. Agora imagine que ela tem o tamanho de um navio, vive no fundo do mar e ataca seis vezes por turno. Pronto, está com pesadelo. O veneno é mortal e os ferrões não param — boa sorte contando as pernas.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 160 | 17 | nado 18 m | +4 | **+8** | **16** | 200 |

**Atributos:** For 14 (+2) · Des 18 (+4) · Int 12 (+1) · Car 6 (−2)

**Resistência:** For +6, Des +8, Int +5, Car +2

**No turno:** 4 ataques, divididos como quiser entre Mordida e Ferrão da Cauda.

**Ataques:**
- **Mordida:** 4d6 + 2
- **Ferrão da Cauda:** 3d8 + 1d6 veneno

**Habilidades especiais:** Aquático. **Veneno mortífero:** quem é acertado pelo Ferrão testa For DC 16 ou fica **Envenenado** e sofre 1d6 veneno por turno, por 3 turnos.

**Comportamento:** Sobe do fundo, morde o barco ou o nadador mais próximo e volta a mergulhar; foge para o fundo com metade do PV.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Ferrão (lança envenenada: +3 dano + envenenamento por golpe) |

#### Quimera
> Quimera de fogo · Grande · Tier 3 · Origem grega
> *Três animais costurados num bicho só, todos com vontade de te machucar: leão na frente, cabra no meio, cobra no rabo — e fogo saindo no pacote. É feia, é absurda e cospe lava. Não tente entender; só não fique parado.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 120 | 15 | 12 m | +2 | **+8** | **16** | 150 |

**Atributos:** For 16 (+3) · Des 14 (+2) · Int 12 (+1) · Car 12 (+1)

**Resistência:** For +7, Des +6, Int +5, Car +5

**No turno:** 3 ataques, um por cabeça: Leão, Cabra e Cobra. A cada 2 turnos, o Cuspe de Fogo pode substituir a mordida do Leão.

**Ataques:**
- **Leão (mordida):** 3d6 + 3
- **Cabra (chifrada):** 2d8 + 3
- **Cobra (mordida):** 2d6 + 1d6 veneno

**Habilidades especiais:** **Cuspe de Fogo** (cone 5 m, 1× a cada 2 turnos): 4d8 fogo, Des DC 16 para metade. **Imune a fogo.**

**Comportamento:** Cospe fogo no grupo maior e morde quem chega perto; prefere filhos de Zeus e de Poseidon, que a humilharam no mito.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 5 | Presa (adaga +3 dano) |
| 15 | Presa envenenada (adaga +3 dano + envenenamento) |

#### Cetos
> Monstro marinho gigante · Enorme · Tier 3 · Origem grega
> *Uma baleia do tamanho de um pesadelo, com apetite por navios e tudo que estiver dentro deles. O ataque favorito é simples: te engolir. Se isso rolar, ainda dá pra sair — só corra antes de virar parte da digestão.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 130 | 14 | nado 18 m | +1 | **+8** | **16** | 160 |

**Atributos:** For 18 (+4) · Des 12 (+1) · Int 8 (−1) · Car 10 (0)

**Resistência:** For +8, Des +5, Int +3, Car +4

**No turno:** 1 ataque de Mordida; se acertar, pode tentar Engolir o mesmo alvo no mesmo turno.

**Ataques:**
- **Mordida:** 4d6 + 4
- **Engolir:** o alvo da Mordida, se for Médio ou menor, testa For DC 16; na falha, é engolido: fica **Cego** e **Restrito** e sofre 2d8 ácido no início de cada turno dele. Para sair, gasta o Feito e testa For DC 16, ou é cuspido se o Cetos sofrer 20 ou mais de dano num turno.

**Habilidades especiais:** Aquático. Pode levar pessoas para dentro do estômago.

**Comportamento:** Ataca de baixo d'água, engole e mergulha; solta a vítima e foge se sofre dano de dentro.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Dente (lança de bronze celestial +3 dano) |

#### Minotauro
> Touro humanoide lendário · Grande · Tier 3 · Origem grega
> *O monstro do Labirinto, em carne, chifre e mau humor. Não desvia, não cansa e não conhece a palavra "trégua" — só enxerga vermelho e a linha reta entre os chifres dele e você. Dica de veterano: ele também não faz curva. Use isso.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 90 | 14 | 12 m | +1 | **+8** | **16** | 100 |

**Atributos:** For 18 (+4) · Des 12 (+1) · Int 8 (−1) · Car 8 (−1)

**Resistência:** For +8, Des +5, Int +3, Car +3

**No turno:** 2 ataques: Chifrada e Machado.

**Ataques:**
- **Chifrada:** 3d8 + 4
- **Machado:** 2d8 + 4 (alcance 1,5 m)

**Habilidades especiais:** **Carga** (linha reta 5 m, +2d6 dano). **Imune a confusão e charme** (instinto puro). Machado é de bronze celestial.

**Comportamento:** Faz Carga contra o mais próximo e só para quando o alvo cai; persegue até o fim do labirinto.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 2, 7 | Chifre (lança de arremesso +3 dano) |
| 5, 17 | Casco (1 casco) |
| 11-17 | Pele (1d6: sobretudo +2 For, calça ou bota +1 AC) |

#### Drakon
> Serpente gigante · Enorme · Tier 3 · Origem grega
> *Uma serpente do tamanho de um ônibus, blindada em escamas e com hálito que derrete armadura. Sem asas (na maioria das vezes), sem piedade (em todas). O cuspe venenoso alcança longe e as escamas zombam da sua espada. Mire nas juntas.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 180 | 17 | 12 m | +0 | **+8** | **16** | 165 |

**Atributos:** For 16 (+3) · Des 10 (0) · Int 9 (−1) · Car 13 (+1)

**Resistência:** For +7, Des +4, Int +3, Car +5

**No turno:** 2 ataques: Mordida (alvo à escolha) e Cauda (alvo aleatório ao alcance). Cuspe de Veneno substitui os dois, 1× a cada 2 turnos.

**Ataques:**
- **Mordida:** 3d8 + 3
- **Cauda:** 2d8 + 3
- **Cuspe de Veneno** (cone 3 m): 3d6 ácido + 1d6 veneno, Des DC 16 para metade

**Habilidades especiais:** Escamas (+5 AC, já incluso). Algumas variações voam.

**Comportamento:** Cospe veneno no início da luta e depois morde o alvo mais perigoso; nunca deixa o que guarda.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 9 | Garra (anel +1 Car) |
| 6, 19 | Presa (adaga +3 dano) |
| 10 | Pele (armadura de escamas +5 AC, requer For 12) |
| 7, 15 | Osso (espada +4 dano) |

#### Górgonas Imortais (Esteno e Euríale)
> Górgona imortal · Médio · Tier 3 · Origem grega
> *As irmãs mais velhas e mais bravas da Medusa e, ao contrário dela, imortais. Você as despedaça, elas se recompõem em alguns dias e voltam farejando o seu rastro. Vencê-las de vez é impossível; o que dá para fazer é escapar, e elas não se cansam.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 80 (cada) | 13 | 9 m, voo 12 m | +2 | **+8** | **16** | 90 |

**Atributos:** For 14 (+2) · Des 14 (+2) · Int 12 (+1) · Car 10 (0)

**Resistência:** For +6, Des +6, Int +5, Car +4

**No turno:** 2 ataques: Garras de bronze e Presas venenosas.

**Ataques:**
- **Garras de bronze:** 2d8 + 2
- **Presas venenosas:** 2d6 + 1d6 veneno (For DC 16 ou fica **Envenenado** e sofre 1d4 veneno por turno, por 2 turnos)

**Habilidades especiais:** **Imortais:** ao cair a 0 PV, dissipam-se e **se recompõem em 1d4 dias** — não há como matá-las em definitivo, só afastá-las ou retardá-las. **Faro de sangue:** sempre sabem a direção de uma presa que marcaram. **Cabelo de serpentes:** no início do turno dela, cada inimigo adjacente sofre 1d4 perfurante + 1d4 veneno.

**Comportamento:** Caçam juntas um alvo marcado; dissipam-se e voltam dias depois para terminar o serviço.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 15 | Escama de bronze (talismã: resistência a veneno por 1 dia; 1 uso) |

#### Lobisomens de Lycaon
> Licantropo · Médio · Tier 3 · Origem grega
> *Alcateia do primeiro lobisomem da história, e eles fazem questão de lembrar disso. Bronze celestial? Atravessa. Ouro imperial? Nem cócegas. Só prata machuca essas feras — sem ela, você está só servindo o jantar com a própria perna. Venha armado de prata, ou não venha.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 90 | 14 | 15 m | +3 | **+8** | **16** | 110 |

**Atributos:** For 17 (+3) · Des 16 (+3) · Int 10 (0) · Car 9 (−1)

**Resistência:** For +7, Des +7, Int +4, Car +3

**No turno:** 2 ataques: Garras e Mordida.

**Ataques:**
- **Garras:** 2d8 + 3
- **Mordida:** 2d6 + 3; o alvo testa For DC 16 ou fica **Caído**

**Habilidades especiais:** **Maldição lupina:** só sofre dano de **prata** (armas, balas ou objetos de prata). **Qualquer outro material — inclusive bronze celestial e ouro imperial — não o fere** (atravessa, como aço mortal contra monstro). **Regeneração:** +1d8 PV/turno se não foi ferido por prata naquele turno. **Em alcateia:** +2 no acerto. (Lycaon, o líder, é imortal — só a prata o expulsa.)

**Comportamento:** Atacam em alcateia o alvo mais fraco; fogem da prata e voltam quando o portador dela está longe.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Presa (se morto com prata: adaga de prata, +1d8 contra licantropos) |

#### Basilisco
> Serpente régia · Médio · Tier 3 · Origem grega
> *Do tamanho de uma cobra grande, pequeno para um monstro com essa fama. O olhar mata, o hálito murcha as plantas em volta e o veneno corrói pedra. Ande com um espelho.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 60 | 15 | 9 m | +3 | **+8** | **16** | 110 |

**Atributos:** For 12 (+1) · Des 16 (+3) · Int 6 (−2) · Car 10 (0)

**Resistência:** For +5, Des +7, Int +2, Car +4

**No turno:** 1 ataque de Mordida. Olhar Mortal é um Gesto, 1× a cada 2 turnos.

**Ataques:**
- **Mordida:** 2d6 perfurante + **veneno fulminante**: For DC 16 ou fica **Envenenado** e sofre 3d6 veneno por turno, por 3 turnos
- **Olhar Mortal** (1× a cada 2 turnos): cada criatura a até 9 m que o encare testa For DC 16 ou sofre 4d8 necrótico. Quem luta de olhos fechados ou pelo reflexo é imune, mas fica **Cego** em relação a ele.

**Habilidades especiais:** **Hálito Murchante:** plantas e bichos pequenos morrem ao redor dele; a Mordida e o veneno estragam armas de aço mortal que o tocam (bronze celestial resiste).

**Comportamento:** Usa o Olhar assim que vê o grupo e se esconde para recarregar; morde quem chega perto.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Presa (adaga com veneno fulminante) |
| 15 | Pele (talismã: resistência a veneno por 1 dia) |

#### Polifemo
> Ciclope vilão · Enorme · Tier 3 · Origem grega
> *O ciclope que Ulisses cegou — e que guarda rancor desde então. Maior, mais velho e mais cruel que os ciclopes comuns, com um olho só e apetite por carne de herói (e de sátiro). Cego de um lado, mas o dobro de perigoso de perto.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 140 | 14 | 12 m | +1 | **+8** | **16** | 150 |

**Atributos:** For 20 (+5) · Des 10 (0) · Int 8 (−1) · Car 8 (−1)

**Resistência:** For +9, Des +4, Int +3, Car +3

**No turno:** 2 ataques, em qualquer combinação de Clava Descomunal e Arremesso de Pedra.

**Ataques:**
- **Clava Descomunal:** 4d8 + 5; o alvo testa For DC 16 ou fica **Atordoado** por 1 turno
- **Arremesso de Pedra:** 3d8 (alcance 30 m)

**Habilidades especiais:** **Olho único:** como o dos Ciclopes (mirar no olho: desvantagem; acerto = crítico automático com +5 de dano). **Faro de sátiro:** rastreia sátiros e semideuses pelo cheiro. **Enganável:** Ulisses o venceu com astúcia, não força — uma solução esperta (Atena/Hermes) rende XP total.

**Comportamento:** Arremessa pedras e depois esmaga; cai em truques bobos e fica furioso quando percebe.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Pele (jaqueta +2 For) |
| 15 | Clava (clava +3 dano) |

#### Dragão de Cólquida
> Dragão guardião · Enorme · Tier 3 · Origem grega
> *A serpente que nunca dorme, guardiã do Velocino de Ouro. Escamas de bronze, presas como lanças e a paciência de quem guarda a mesma coisa há mil anos. Não voa, mas também não precisa: ninguém passa. (Não confundir com o Festus, o dragão-autômato de bronze construído pelo chalé de Hefesto e reconstruído pelo Leo.)*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 200 | 18 | 12 m | +1 | **+8** | **16** | 200 |

**Atributos:** For 18 (+4) · Des 12 (+1) · Int 8 (−1) · Car 10 (0)

**Resistência:** For +8, Des +5, Int +3, Car +4

**No turno:** 2 ataques: Mordida e Cauda.

**Ataques:**
- **Mordida:** 3d10 + 4
- **Cauda:** 3d8 + 4; o alvo testa For DC 16 ou fica **Caído**

**Habilidades especiais:** **Nunca dorme** — imune a sono e hipnose, salvo **música mágica poderosa** (à la Medéia/Orfeu: solução temática de Apolo/Dionísio). Escamas de bronze (+5 AC, incluso), resistência a fogo.

**Comportamento:** Não sai de perto do que guarda; morde quem se aproxima e derruba com a cauda quem tenta passar.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Escama (armadura de escamas +6 AC) |
| 15 | Presa (lança +4 dano) |

---

### Tier 4 — Monstros lendários (nv 16-20)

#### Campe
> Carcereira do Tártaro · Enorme · Tier 4 · Origem grega
> *A carcereira do Tártaro: uma dragoa colossal, com cobras venenosas na cintura, dois kopis (lâminas curvas gêmeas) e zero interesse em te deixar passar. Guardou os monstros mais antigos do mundo por eras. Magia a deixa mais forte — então guarde os feitiços e venha de lâmina.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 470 | 15 (em voo: 18) | 12 m, voo 18 m | +3 | **+10** | **18** | 340 |

**Atributos:** For 18 (+4) · Des 16 (+3) · Int 10 (0) · Car 8 (−1)

**Resistência:** For +9, Des +8, Int +5, Car +4

**No turno:** 3 ataques: 2 Kopis e as Cobras.

**Ataques:**
- **2× Kopis:** 3d8 cada
- **Cobras:** cada inimigo adjacente testa Des DC 18 ou sofre 4d4 veneno

**Habilidades especiais:** **Voa.** **Fome de magia:** cada vez que sofre dano de um poder, recupera 1d4 PV depois do dano.

**Comportamento:** Carcereira do Tártaro: ataca quem tenta libertar prisioneiros e persegue fugitivos sem parar.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 11 | Kopis (1d4: par dropa 2, ímpar 1 — espada curva de bronze celestial +4 dano) |
| 3, 20 | Pele (armadura de couro de primeira +3 AC, leve) |

#### Cérbero
> Cão de 3 cabeças · Imenso · Tier 4 · Origem grega
> *Três cabeças, dentes infinitos e a missão de garantir que ninguém saia do submundo sem permissão. Imune a medo e charme — nada de papo. A única brecha: ele tem um lado cachorro. Um filho de Hades, uma bolinha gigante, e às vezes dá pra negociar. Às vezes.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 500 | 14 | 15 m | +2 | **+10** | **18** | 400 |

**Atributos:** For 15 (+2) · Des 15 (+2) · Int 10 (0) · Car 11 (0)

**Resistência:** For +7, Des +7, Int +5, Car +5

**No turno:** 3 Mordidas, uma por cabeça, contra até 3 alvos.

**Ataques:**
- Mordida 4d8 + 2 cada

**Habilidades especiais:** **Imune a charme, medo, paralisia.** Reconhece e respeita filhos de Hades/Plutão (não os ataca).

**Comportamento:** Não deixa ninguém sair do Mundo Inferior; entrar é fácil. Uma bola, música ou comida o distrai por alguns turnos.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 1, 5, 17 | Presa (chance de 1-3 presas) |
| 7, 10 | Pele (1d4: tapete ou cobertor +1 AC) |
| 19 | Garra (1d4: adaga +2 dano) |
| 20 | Coleira de espinhos (colar +3 For, +35 PV — item lendário) |

#### Hidra
> Serpente multicefálica · Enorme · Tier 4 · Origem grega
> *A lição mais cara da mitologia: corte uma cabeça e nascem duas. Quanto mais você ataca, mais cabeças, mais bocas, mais veneno. O segredo é o fogo — cauterize o toco antes que ele rebrote. Bater sem pensar só multiplica o seu problema.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 12 por cabeça (mínimo 2 cabeças) | 11 | 9 m, nado 9 m | +1 | **+10** | **18** | 32 por cabeça |

**Atributos:** For 12 (+1) · Des 12 (+1) · Int 8 (−1) · Car 4 (−3)

**Resistência:** For +6, Des +6, Int +4, Car +2

**No turno:** 1 Mordida por cabeça. Uma cabeça por turno pode usar o Cuspe de Veneno no lugar da mordida.

**Ataques:**
- **Mordida:** 3d6 + 1
- **Cuspe de Veneno** (1 cabeça por turno, alcance 9 m): 2d8 ácido; o alvo testa For DC 18 ou fica **Envenenado** e sofre 1d4 veneno por turno, por 3 turnos

**Habilidades especiais:** **Cabeças:** começa com **5**. Cada ataque contra a Hidra mira uma cabeça; a cabeça cai ao perder os 12 PV dela. No início do próximo turno da Hidra, nascem **2 cabeças** no lugar, a menos que o toco tenha sofrido dano de **fogo** depois do corte (máximo de 12 cabeças). A Hidra morre quando não sobra nenhuma.

**Comportamento:** Morde tudo ao alcance e cospe em quem fica longe; não recua e fica mais perigosa a cada cabeça cortada sem fogo.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 1, 3 | Cabeças (1d4 quantidade — troféu) |
| 10 | Pele (1d4: armadura de couro +3 AC) |
| 15 | 1d4 × 10 ml de sangue em frasco (lâmina banhada vira "envenenada" +5 dano) |

#### Gigante (anti-deus)
> Filho de Gaia · Imenso · Tier 4 · Origem grega
> *Do tamanho de prédios, criados por Gaia com um único propósito: matar deuses — cada um talhado para anular um Olimpiano específico. A pegadinha cruel é que um semideus sozinho não os mata de vez: precisa de um deus na jogada. Sem isso, o máximo que você faz é machucar, fugir e rezar. Literalmente.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 300 | 16 | 12 m | +0 | **+10** | **18** | 350 |

**Atributos:** For 20 (+5) · Des 10 (0) · Int 12 (+1) · Car 12 (+1)

**Resistência:** For +10, Des +5, Int +6, Car +6

**No turno:** 2 ataques, em qualquer combinação de Machado Gigante e Arremesso de Pedra.

**Ataques:**
- **Machado Gigante:** 5d8 + 5
- **Arremesso de Pedra:** 3d10 + 5 (alcance 30 m)

**Habilidades especiais:**
- **REGRA DO CÂNONE:** só morre de vez por **deus + semideus juntos** (idealmente o deus-antípoda dele). Sem isso, volta à terra em 1 ano; os heróis apenas ferem e fogem.
- **Criado contra um deus (framework):** todo Gigante é o "anti" de um Olimpiano. O Mestre escolhe o deus-alvo e dá ao Gigante **(a) uma anulação do domínio** desse deus (imunidade a um efeito-chave ou metade do dano) e **(b) um golpe de escárnio** que zomba dele. Use a tabela.

**Gigantes nomeados (menu de referência):**
| Gigante | Anti- | Anulação + golpe (sugestão) |
|---|---|---|
| **Porfírio** | Zeus/Júpiter | Rei dos Gigantes — ficha própria abaixo |
| **Alcioneu** | Hades/Plutão | **Imortal em seu solo natal** (só morre arrastado para outra terra); comanda mortos-vivos |
| **Polybotes** | Poseidon/Netuno | Imune a água; racha o chão (Des DC 18 ou caído); cospe veneno marinho |
| **Encélado** | Atena/Minerva | Imune a ilusão e a truques táticos; incendeia áreas |
| **Clytius** | Hécate | **Zona morta**: magia falha num raio de 10 m dele; envolto em sombras/fumaça |
| **Mimas** | Hefesto/Vulcano | Imune a fogo; forja armas na hora (ataques variados) |
| **Hipólito** | Hermes/Mercúrio | Rápido (2 Feitos por turno); rouba itens no acerto; impede teleporte/fuga |
| **Orion** | Ártemis/Apolo | Caçador infalível (rastreia qualquer alvo); arco gigante (3d10 à distância) |
| **Efialtes & Otis** | Dionísio/Baco | Gêmeos teatrais; ilusões e loucura que se voltam contra o grupo |
| **Damasen** | Ares/Marte | Criado contra a Guerra — mas **pacífico**; gigante bom, aliado em potencial (cânone) |

**Comportamento:** Persegue o filho do deus que odeia e zomba dele; recua para a terra quando está perdendo, para voltar depois.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Pedaço de cinto (cinturão +5 For) |
| 15 | Dente (clava +3 dano) |

#### Porfírio — o Rei dos Gigantes
> Rei dos Gigantes · Imenso · Tier 4 · Origem grega
> *O maior e o primeiro, criado por Gaia para ser a antítese do rei do céu. Ergue-se mais alto que os outros, cabelo trançado com armas de guerra e a arrogância de quem foi feito para sentar no trono do Olimpo. Zomba do trovão — porque foi projetado exatamente para engoli-lo.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 550 | 18 | 12 m | +2 | **+10** | **18** | 500 |

**Atributos:** For 24 (+7) · Des 12 (+1) · Int 14 (+2) · Car 16 (+3)

**Resistência:** For +12, Des +6, Int +7, Car +8

**No turno:** Lança de Guerra Colossal (1 ataque) e Tempestade Roubada (teste de resistência, 1× a cada 2 turnos).

**Ataques:**
- **Lança de Guerra Colossal:** 5d10 + 7 (alcance 3 m)
- **Tempestade Roubada** (raio 15 m ao redor dele): 4d8 elétrico, Des DC 18 para metade — o poder do próprio Zeus, virado contra os heróis

**Habilidades especiais:**
- **Anti-Zeus:** imune a dano elétrico e a vento; ataques de raio **o curam** (metade do dano vira PV).
- **REGRA DO CÂNONE (mais rígida):** só pode ser morto por **Zeus/Júpiter + um semideus** juntos (foi assim que Jason e Júpiter o derrubaram). Qualquer outra combinação apenas o retarda.
- **Presença de rei:** gigantes aliados a 20 m ganham +2 no acerto e no dano.

**Comportamento:** Comanda os outros gigantes e guarda a Tempestade para quando o grupo se junta; quer humilhar Zeus, não só vencer.

**Suvenires:** itens de campanha — a queda do Rei dos Gigantes é um marco, não um saque.

#### Tifão
> Pai dos monstros · Colossal · Tier 4 · Origem grega
> *O Pai dos Monstros. A coisa que fez o Olimpo inteiro fugir disfarçado de animal. Quatro cabeças, tempestades de brinde e tamanho de cordilheira. Você não vai matar o Tifão — ninguém vai, sozinho. O melhor que um herói faz é atrasá-lo e convencer doze deuses teimosos a finalmente trabalharem juntos. Boa sorte com a parte dos deuses; é a mais difícil.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 1000 | 20 | 18 m, voo 24 m | +2 | **+10** | **18** | 600 |

**Atributos:** For 25 (+7) · Des 15 (+2) · Int 18 (+4) · Car 14 (+2)

**Resistência:** For +12, Des +7, Int +9, Car +7

**No turno:** 4 ataques, um por cabeça.

**Ataques:**
- **Cada cabeça:** 4d10 + 7, mais o efeito da cabeça: **fogo** (+2d6 fogo), **gelo** (+2d6 frio e −3 m de Deslocamento até o fim do próximo turno do alvo), **raio** (+2d6 elétrico) ou **veneno** (For DC 18 ou **Envenenado**, 2d6 veneno por turno, por 3 turnos)

**Habilidades especiais:**
- **Regeneração:** +50 PV por turno
- **Imune a:** charme, medo, paralisia, sono, confusão
- **Catástrofe:** fora do combate, a passagem dele causa tempestades, terremotos e ondas num raio de 1 km (efeito de cena)
- **Regra especial (cânone):** **só pode ser derrotado pelos deuses do Olimpo lutando juntos**. Semideuses não podem feri-lo de morte — podem distraí-lo, retardá-lo, machucar, mas não matar. Em *O Último Olimpiano*, os Olimpianos só o venceram quando **Poseidon largou a própria guerra no mar** e se juntou a Zeus e aos outros; juntos o lançaram de volta ao Tártaro. Em campanha, esse momento exige que os PJs convençam ou forcem a união dos deuses divididos.

**Comportamento:** Não luta contra semideuses, passa por cima deles; os heróis só conseguem atrasá-lo.

**Suvenires:** Itens lendários (mestre define ao morrer — armas mitológicas únicas, artefatos divinos).

#### Drakon Maior
> Drakon ancestral · Imenso · Tier 4 · Origem grega
> *Os drakons que envelheceram, engordaram de poder e agora têm o tamanho de um arranha-céu. Escamas que riem da sua arma, cuspe que limpa um quarteirão e, às vezes, asas. É o tipo de inimigo que pede um exército — ou uma profecia muito boa.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 400 | 18 | 12 m | +0 | **+10** | **18** | 350 |

**Atributos:** For 18 (+4) · Des 10 (0) · Int 12 (+1) · Car 15 (+2)

**Resistência:** For +9, Des +5, Int +6, Car +7

**No turno:** 3 ataques: 2 Mordidas e Cauda Esmagadora. O Cuspe substitui os três, 1× a cada 2 turnos.

**Ataques:**
- **2× Mordida:** 4d8 cada
- **Cauda Esmagadora:** 4d8 + 4
- **Cuspe (cone 10 m):** 5d6 ácido, Des DC 18 para metade; quem falhar também fica **Envenenado** e sofre 1d6 veneno por turno, por 3 turnos

**Habilidades especiais:** **Escamas espessas** (resistência a cortante e perfurante, metade do dano). Algumas variações **voam** (mestre escolhe).

**Comportamento:** Cospe no grupo e depois esmaga quem estiver mais perto; guarda território e não foge.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Escama (armadura de escamas +6 AC, leve) |
| 15 | Osso (espada +5 dano) |

#### Aracne
> Tecelã monstruosa · Enorme · Tier 4 · Origem grega
> *A tecelã que ousou se achar melhor que Atena — e virou aranha gigante por isso. Guarda um rancor de milênios contra todo filho de Atena. Teia em todo canto, presas venenosas e uma vaidade que é, ironicamente, a maior fraqueza dela. Foi a esperteza, não a força, que a derrubou da última vez.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 360 | 16 | 9 m, escalada 9 m | +2 | **+10** | **18** | 360 |

**Atributos:** For 18 (+4) · Des 15 (+2) · Int 16 (+3) · Car 10 (0)

**Resistência:** For +9, Des +7, Int +8, Car +5

**No turno:** 3 ataques: Presas venenosas e 2 Patas afiadas. A Teia mestra substitui os três.

**Ataques:**
- **Presas venenosas:** 3d8 + 2d6 veneno (For DC 18 ou fica **Envenenado** e sofre 1d6 veneno por turno, por 3 turnos)
- **2× Patas afiadas:** 2d8 + 4 cada

**Habilidades especiais:** **Teia mestra** (Feito, no lugar dos ataques): cada criatura num raio de 10 m dela testa For DC 18 ou fica **Restrita** (escapa gastando o Feito e vencendo For DC 18). **Fio de teia** (Gesto, 1× por turno): uma criatura a até 15 m testa For DC 18 ou fica **Restrita** do mesmo jeito. **Sentir vibrações:** imune a furtividade e invisibilidade enquanto o alvo toca a teia. **Obsessão por Atena:** prioriza filhos de Atena, com +1d6 dano contra eles. **Fraqueza:** é vencida pela própria vaidade — desafios de tecelagem/astúcia podem derrotá-la onde a força falha (uso narrativo).

**Comportamento:** Prende o grupo na teia e ataca primeiro os filhos de Atena; aceita um desafio de tecelagem ou astúcia se for provocada.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Seda de Aracne (1d4 × tecido: corda inquebrável ou manto +2 AC) |
| 20 | Tear de Aracne (item lendário: tece encantamentos; Mestre define) |

#### Cila (Scylla)
> Horror de seis cabeças · Imenso · Tier 4 · Origem grega
> *Já foi uma ninfa. Hoje tem seis cabeças em pescoços compridos, que descem do penhasco e arrancam marinheiros do convés, um de cada vez. Ninguém espera vencer Cila: o objetivo é passar por ela remando o mais rápido possível.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 300 | 16 | 0 m (presa à rocha) | +4 | **+10** | **18** | 450 |

**Atributos:** For 20 (+5) · Des 18 (+4) · Int 10 (0) · Car 8 (−1)

**Resistência:** For +10, Des +9, Int +5, Car +4

**No turno:** 6 Mordidas, uma por cabeça, contra alvos a até 15 m.

**Ataques:**
- **Mordida:** 3d8 + 5; no acerto pode **agarrar** e erguer um alvo Médio (For DC 18 para escapar; senão é engolido no turno seguinte, 4d8/turno)

**Habilidades especiais:** **Presa ao penhasco** — não sai da toca; é um perigo de **passagem**, não de perseguição. Cortar uma cabeça não a mata (regenera em 1 dia). O clássico dilema: passar por ela é escolher **perder alguns em vez de todos** (Cila × Caríbdis).

**Comportamento:** Não sai da toca: ataca tudo o que passa a até 15 m e leva quem conseguir agarrar.

**Suvenires:** raramente derrotada; se sim, 15 — Presa (lança +5 dano, mortal contra marinhos).

#### Caríbdis (Charybdis)
> Redemoinho devorador · Tier 4 · Origem grega
> *Do outro lado do estreito de Cila fica a boca que engole o mar. Três vezes por dia, Caríbdis suga tudo (água, navios, heróis) para um abismo e depois cospe de volta o que sobrou. Não tem cabeça para cortar nem olho para furar.*

**Stats:** perigo ambiental (sem PV) | XP: 350 (por sobreviver à travessia)

**Mecânica:** a cada rodada, tudo num raio de 30 m testa **For DC 18** ou é **puxado 6 m** rumo ao vórtice. Quem chega ao centro sofre **6d10** e testa For DC 20 ou é **sugado** (afogando; escapar exige 3 sucessos de For em rodadas seguidas). Náiades, filhos de Poseidon e magia de água podem **estabilizar o barco** (solução temática).

**Como se resolve:** não se mata um redemoinho — atravessa-se. Rota, timing, sorte e o poder certo. É um **teste de grupo**, não um combate.

#### Ophiotaurus (Bessie)
> Criatura profética · Grande · sem Tier · Origem grega
> *Metade touro, metade serpente, inofensivo e meio carente; Percy o chamou de Bessie. Segundo a profecia, quem queimar as entranhas dele ganha poder para derrubar os deuses, e por isso todo mundo quer pegá-lo. O trabalho dos heróis é mantê-lo vivo e longe das mãos erradas.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 40 | 10 | nado 12 m | +0 | **+10** | **18** | — (protegê-lo, não matá-lo) |

**Atributos:** For 8 (−1) · Des 8 (−1) · Int 4 (−3) · Car 12 (+1)

**Resistência:** For +4, Des +4, Int +2, Car +6

**No turno:** Não ataca.

**Comportamento:** dócil, medroso, aquático. **Não é criatura de combate:** é um gancho de missão vivo — escoltá-lo, escondê-lo, impedir o sacrifício. Filhos de Poseidon o acalmam. Matá-lo é o ato de um vilão (e libera um poder terrível — use como consequência sombria da campanha).

---

### Titãs — os Primordiais (Tier 4)

> Os Titãs governaram o cosmos antes dos deuses e nunca aceitaram a derrota. Como qualquer monstro do mundo de Percy, um Titã derrotado não morre de verdade: se desfaz e volta ao Tártaro, onde pode levar séculos para se refazer. Na mesa, a **maioria** cai como qualquer chefe lendário, pela força ou pela profecia (os Quatro Pilares, o Titã Menor). Só **dois** pedem outra saída: **Atlas**, que pode ser preso de novo sob o peso do céu, e **Cronos**, que só se adia.

#### Cronos — o Senhor do Tempo
> Titã-rei · Médio (no hospedeiro) · Tier 4 · Origem grega
> *O Titã que engoliu os próprios filhos e foi cortado em pedaços por eles. Cronos não volta inteiro: precisa de um hospedeiro que aceite carregá-lo, e vai tomando conta dele aos poucos. Em O Último Olimpiano, esse hospedeiro foi Luke Castellan.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 900 | 19 | 9 m | +3 | **+10** | **18** | 600 |

**Atributos:** For 22 (+6) · Des 16 (+3) · Int 20 (+5) · Car 20 (+5)

**Resistência:** For +11, Des +8, Int +10, Car +10

**No turno:** Foice de Cronos (1 ataque) e Distorção Temporal (teste de resistência). Senhor do Tempo: 1× por rodada, sem ação.

**Ataques:**
- **Foice de Cronos** (a lâmina que castrou o céu): 6d8 — ignora resistências
- **Distorção Temporal** (raio 10 m): alvos testam Int DC 20 ou ficam **Atordoados** e sem Deslocamento por 1 turno (congelados no tempo)

**Habilidades especiais:**
- **Senhor do tempo:** 1× por rodada, acelera a si mesmo (um Feito extra) ou retarda um herói (perde o Reflexo e metade do Deslocamento).
- **Regeneração:** +40 PV/turno. **Imune** a charme, medo, sono, e a efeitos de tempo.
- **REGRA ESPECIAL (cânone):** Cronos manifesta-se **possuindo um hospedeiro** (mortal ou semideus). **Não pode ser destruído por dano** — reduzido a 0 PV, é apenas **banido**, e volta a se reformar por eras. Selá-lo de verdade é um ato de **história**, não de combate: libertar/redimir o hospedeiro, uma escolha das Moiras, um sacrifício (à la Luke). O confronto final é narrativo — o HP só mede quanto tempo os heróis aguentam.

**Comportamento:** Fala, oferece acordos e tenta dividir o grupo; usa o tempo para tirar de cena quem é mais perigoso.

**Suvenires:** — (o que Cronos deixa são itens de campanha e consequências, definidos pelo Mestre).

#### Atlas — o que Carrega o Céu
> Titã da resistência · Enorme · Tier 4 · Origem grega
> *Condenado a segurar a abóbada celeste nos ombros por toda a eternidade — e furioso com isso. Atlas é força pura e rancor mais puro ainda. A boa notícia: quem carrega o céu tem as duas mãos ocupadas. A má: se ele largar, é com você que ele vai brincar primeiro.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 480 | 18 | 12 m | +2 | **+10** | **18** | 400 |

**Atributos:** For 24 (+7) · Des 14 (+2) · Int 14 (+2) · Car 12 (+1)

**Resistência:** For +12, Des +7, Int +7, Car +6

**No turno:** 2 ataques: Soco Titânico e Lança de Atlas.

**Ataques:**
- **Soco Titânico:** 5d8 + 7
- **Lança de Atlas:** 4d10 (alcance 3 m)

**Habilidades especiais:**
- **Força colossal:** derruba estruturas, arremessa pedras de tonelada.
- **SAÍDA TEMÁTICA (cânone):** Atlas carrega a **maldição do fardo do céu**. Se for **enganado ou forçado a reassumir a abóbada celeste** (uma manobra narrativa engenhosa, ou um teste de Lábia/Imposição *lendário*, DC 22), fica preso de novo — derrota **sem precisar matá-lo**. Fora isso, é combatível, mas brutalmente forte.

**Comportamento:** Luta de frente, com desprezo; foca o líder do grupo e não percebe truques que mexam com o fardo do céu.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Lasca de lança (lança de ouro imperial +4 dano) |
| 15 | Pele (armadura pesada +7 AC, requer For 16) |

### Os Quatro Pilares (irmãos de Cronos)

> Os quatro irmãos que seguraram os cantos do céu enquanto Cronos derrubava o pai: Hipérion, Jápeto, Crio e Coio. Cada um governa um domínio e é um chefe e tanto, mas, ao contrário do irmão-rei, caem em combate como qualquer inimigo lendário. Cada ficha traz uma **skill opcional** que o Mestre pode ligar se quiser subir a ameaça.

#### Hipérion — o Titã da Luz
> Titã do sol oriente · Grande · Tier 4 · Origem grega
> *O brilho antes de Apolo. Hipérion arde tão forte que olhar para ele já dói — e ele sabe disso. Luz que cega, calor que consome, arrogância que ofusca o resto. Guerreiros correm para cima dele e passam metade da luta sem enxergar a própria espada.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 450 | 17 | 12 m | +3 | **+10** | **18** | 380 |

**Atributos:** For 20 (+5) · Des 16 (+3) · Int 14 (+2) · Car 16 (+3)

**Resistência:** For +10, Des +8, Int +7, Car +8

**No turno:** Golpe Flamejante (1 ataque) e Explosão Solar (teste de resistência, 1× a cada 2 turnos); nos outros turnos, 2 Golpes Flamejantes.

**Ataques:**
- **Golpe Flamejante:** 4d8 + 2d6 fogo
- **Explosão Solar** (cone 6 m, 1× a cada 2 turnos): 5d6 fogo + alvos testam For DC 18 ou ficam **Cegos** por 1 turno

**Habilidades especiais:**
- **Aura ofuscante:** inimigos que começam o turno adjacentes testam For DC 18 ou atacam com desvantagem (ofuscados). **Imune a fogo.**
- **Matável por combate.** No cânone foi *contido* — Grover o aprisionou numa árvore —, mas isso é uma **opção narrativa** de quem não quer (ou não consegue) matá-lo, não a única saída.
- **Skill opcional (Mestre):** *Nova* — 1× por combate explode em luz (raio 10 m): 6d6 fogo e todos testam For DC 18 ou ficam **Cegos** por 2 turnos.

**Comportamento:** Queima tudo ao redor e fica no meio do grupo; arrogante, persegue quem o feriu por último.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Fragmento solar (arma ganha +1d6 radiante permanente) |

#### Jápeto — o Titã da Mortalidade
> Pai de Atlas e Prometeu · Grande · Tier 4 · Origem grega
> *O mais sombrio dos quatro: seu domínio é o fim da vida, e ele empala com uma lança que parece feita de trevas. No cânone, Percy o derrubou no rio Lete, e Jápeto esqueceu quem era e virou o gentil "Bob", que mais tarde salvou Percy e Annabeth no Tártaro.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 480 | 17 | 12 m | +2 | **+10** | **18** | 400 |

**Atributos:** For 22 (+6) · Des 14 (+2) · Int 15 (+2) · Car 12 (+1)

**Resistência:** For +11, Des +7, Int +7, Car +6

**No turno:** 2 ataques: Lança do Impalador e Soco Titânico.

**Ataques:**
- **Lança do Impalador** (lança longa sombria): 4d10, alcance 3 m; no acerto, alvo testa For DC 18 ou fica **empalado** (restrito + 1d8/turno até se soltar gastando 1 Feito)
- **Soco Titânico:** 4d8 + 6

**Habilidades especiais:**
- **Regeneração da Morte:** recupera **30 PV/turno** (governa o próprio fim). Resistência a veneno e a dano necrótico.
- **Skill opcional (Mestre):** *Toque do Lethe* — pelo toque, o alvo testa Int DC 18 ou **esquece os últimos minutos** (perde concentração e alvos declarados); ou inverta o tema e deixe Jápeto **curar um aliado 3d8/turno**.

**Comportamento:** Empala um herói e luta perto dele; se regenera e espera o grupo cansar.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Ponta da lança (lança de ferro estígio +4 dano) |

#### Crio — o Titã das Constelações
> Guardião do sul · Grande · Tier 4 · Origem grega
> *O Titã cujo poder está escrito nas estrelas. Chifres de carneiro, olhar que reflete o céu noturno e uma vontade de esmagar quem se atreve a olhar para cima. Onde Crio pisa, a noite responde.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 430 | 16 | 12 m | +2 | **+10** | **18** | 370 |

**Atributos:** For 21 (+5) · Des 14 (+2) · Int 14 (+2) · Car 14 (+2)

**Resistência:** For +10, Des +7, Int +7, Car +7

**No turno:** 2 ataques, em qualquer combinação de Marreta Estelar e Meteoro.

**Ataques:**
- **Marreta Estelar:** 5d8 + 5
- **Meteoro** (à distância, 30 m): 4d6 + ignição (1d6/turno por 2 turnos)

**Habilidades especiais:**
- **Manto de Estrelas:** à noite ou sob céu aberto, **+3 AC e regenera 15 PV/turno**.
- **Skill opcional (Mestre):** *Chuva de Meteoros* — 1× por combate, meteoros caem num raio 10 m: 6d6 (Des DC 18 para metade).

**Comportamento:** Luta à noite ou a céu aberto sempre que pode; arremessa meteoros em quem fica longe.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Chifre (clava estelar +3 dano, brilha no escuro) |

#### Coio — o Titã do Intelecto
> Eixo do norte · Grande · Tier 4 · Origem grega
> *O Titã da mente inquisitiva e das profecias antigas — avô de Apolo e Ártemis por parte de Leto. Coio não é o mais forte dos irmãos, mas é o que já sabe o que você vai fazer. Enfrentá-lo é xadrez contra quem lê o tabuleiro três lances à frente.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 400 | 17 | 12 m | +4 | **+10** | **18** | 370 |

**Atributos:** For 18 (+4) · Des 16 (+3) · Int 20 (+5) · Car 16 (+3)

**Resistência:** For +9, Des +8, Int +10, Car +8

**No turno:** Cajado do Eixo (1 ataque) e Palavra Profética (teste de resistência, 1× a cada 2 turnos); nos outros turnos, 2 ataques de Cajado do Eixo.

**Ataques:**
- **Cajado do Eixo:** 4d8 + 4
- **Palavra Profética** (raio 10 m): inimigos testam Int DC 18 ou perdem o Reflexo e ficam **Atordoados** por 1 turno (visões do próprio fim)

**Habilidades especiais:**
- **Presciência:** sabe os golpes antes de virem — ataques contra Coio têm **desvantagem** no primeiro turno de cada inimigo; imune a surpresa e flanqueamento.
- **Skill opcional (Mestre):** *Decreto do Oráculo* — 1× por combate, declara um destino: escolhe um herói: o próximo ataque ou teste dele que daria certo vira falha ("estava escrito que falharia").

**Comportamento:** Prevê o grupo: desfaz o plano principal com o Decreto e ataca quem parece estar comandando.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Cajado do Eixo (foco arcano: +10 PM máximo enquanto empunhado) |

#### Titã Menor
> Primordial de segunda geração · Grande · Tier 4 · Origem grega
> *Além dos grandes nomes, há uma dúzia de Titãs menos famosos — mas nem por isso menos perigosos. Prometeu e sua astúcia, Perses e a destruição, Oceano e as marés, Têmis e a lei antiga. Cada um traz o poder do seu domínio, e nenhum deles tem um "ponto fraco" conveniente. Às vezes o monstro é só forte mesmo.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 350 | 16 | 9 m | +1 | **+10** | **18** | 320 |

**Atributos:** For 20 (+5) · Des 12 (+1) · Int 16 (+3) · Car 14 (+2)

**Resistência:** For +10, Des +6, Int +8, Car +7

**No turno:** 2 ataques: Golpe Titânico e Poder do Domínio.

**Ataques:**
- **Golpe Titânico:** 4d8 + 5
- **Poder do Domínio** (raio de 6 m num ponto a até 18 m): 4d6 do tipo do domínio (elétrico, frio, fogo, radiante…), Des DC 18 para metade; quem falhar sofre um efeito do tema à escolha do Mestre: **Caído**, **Cego** ou **Restrito** até o fim do próximo turno

**Habilidades especiais:**
- **Essência do domínio:** resistência ao próprio elemento; um truque ligado ao tema (Prometeu rouba fogo e engana; Oceano invoca água; Têmis impõe a lei antiga).
- **Sem condição especial:** este Titã **não** tem uma saída conveniente — é derrotado pela força, pela profecia, ou por muita criatividade. Um chefe difícil, e mortal por combate normal.

**Comportamento:** Luta pelo próprio domínio; aceita negociar se o grupo oferecer algo que sirva ao plano dele.

**Suvenires (1d20):**
| Rolagem | Item |
|---|---|
| 10 | Relíquia titânica (Mestre define — geralmente ligada ao domínio) |

---

### Antagonistas humanos

> Nem todo inimigo tem presas. Semideuses renegados, mortais que enxergam através da Névoa, cultistas a serviço de coisas antigas, e os raros mortais que roubaram poder para si. Esses vilões **pensam** — planejam, negociam, traem —, o que os torna mais perigosos que qualquer besta.

**Como montar:** antagonistas humanos usam **as mesmas regras dos PJs**. Um semideus inimigo tem ancestral, atributos, PV, PM/Ímpeto, estilo e poderes como um herói do mesmo nível — basta montá-lo pela ficha do deus dele. Para mortais, use atributos humanos (nada acima de 16) e bom equipamento. Escale a ameaça pelo Tier do grupo (orçamento de encontro, 2.4); um vilão "chefe" vale ~1,5× do orçamento e quase nunca luta sozinho.

#### Semideus Renegado
> Semideus hostil · escala com o nível · Origem: qualquer deus
> *Um semideus que escolheu o outro lado, por rancor, por poder ou porque alguém prometeu o que os deuses nunca deram. Luke Castellan é o exemplo mais famoso. Luta do mesmo jeito que vocês e conhece os mesmos truques.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 60 (nv 8) | 16 | 9 m | +3 | como um herói | DC de magia de herói | 100 (ajuste pelo nível) |

**Atributos:** conforme o deus (monte pela ficha da linhagem).

**No turno:** como um herói: Feito, Deslocamento, Reflexo, Gesto e Rompante.

**Ataques e poderes:** Arma Predileta, Estilo de Combate, Traço de Sangue do deus dele e 2 ou 3 heranças, escolhas ou magias até o nível escolhido. O ataque é d20 + mod + BDP, como o dos heróis.

**Comportamento:** pensa como um PJ — foca o alvo mais frágil, recua quando perde, negocia, trai. **Fraqueza:** o mesmo herói que é; sangra e morre como qualquer semideus.

#### Mercenário Mortal
> Humano treinado · Médio · Tier 2 · Origem mortal
> *Sem uma gota de sangue divino — e mesmo assim durão o bastante para caçar quem tem. Enxerga através da Névoa, compra bronze celestial no mercado negro e cobra caro. Subestime "só um mortal" e descubra o quanto uma emboscada bem armada machuca.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 45 | 15 | 9 m | +2 | **+6** | **14** | 50 |

**Atributos:** For 15 (+2) · Des 15 (+2) · Int 12 (+1) · Car 12 (+1)

**Resistência:** For +5, Des +5, Int +4, Car +4

**No turno:** 2 ataques, em qualquer combinação de Pistola e Faca de combate. A Granada substitui os dois.

**Ataques:**
- **Pistola** (à distância, 30 m): 2d6 + 2 perfurante, com balas de bronze celestial
- **Faca de combate:** 1d6 + 2 cortante, lâmina de bronze celestial
- **Granada** (1× por combate, raio 3 m num ponto a até 15 m): 3d6, Des DC 14 para metade

**Habilidades especiais:** Enxerga através da Névoa. Treinado em Espreita e Instinto. **Sem poderes divinos:** vence por número, preparo e terreno (emboscada, reféns, cobertura).

**Comportamento:** luta de trás da cobertura e se rende ou foge quando o pagamento deixa de valer o risco.

#### Cultista
> Fanático humano · Médio · Tier 1 · Origem mortal
> *Servem a coisas que não deviam existir — por fé, por medo ou por uma promessa de poder que nunca vem. Um sozinho é patético. Trinta entoando o mesmo cântico, cercando um altar, já é outra conversa. O perigo raramente são eles: é o que estão acordando.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 30 | 13 | 9 m | +1 | **+4** | **12** | 20 |

**Atributos:** For 10 (0) · Des 12 (+1) · Int 10 (0) · Car 13 (+1)

**Resistência:** For +2, Des +3, Int +2, Car +3

**No turno:** 1 ataque de Adaga ritual, **ou** o Feito no Ritual.

**Ataques:**
- **Adaga ritual:** 1d4 + 1

**Habilidades especiais:**
- **Ritual:** a cada rodada em que pelo menos **5 cultistas** gastam o Feito entoando, o ritual avança 1 passo. Com **3 passos**, ele se completa: o monstro que eles servem desperta, ou um monstro presente ganha a variante **Alfa** (Variantes rápidas). Derrubar cultistas até sobrarem menos de 5 interrompe a contagem, mas não a zera.
- **Fervor:** imunes a Amedrontado e Abalado enquanto o líder deles estiver de pé.

**Comportamento:** Protege o ritual: metade entoa, metade ataca quem se aproxima do altar; fogem quando o líder cai.

#### Senhor Mortal (Imperador)
> Vilão mortal de poder · Médio · Tier 3 · chefe de arco · Origem mortal (antiga)
> *Um mortal que roubou um naco de imortalidade e nunca devolveu. Séculos de riqueza, exércitos, monstros na coleira e uma paciência de quem tem todo o tempo do mundo. Não luta: comanda. E quando você finalmente o encara, descobre que matar o corpo é a parte fácil — arrancar as raízes é que leva uma campanha.*

| PV | AC | Deslocamento | Iniciativa | Ataque | DC | XP |
|---|---|---|---|---|---|---|
| 120 | 17 | 9 m | +2 | **+8** | **16** | 200 |

**Atributos:** For 14 (+2) · Des 14 (+2) · Int 18 (+4) · Car 20 (+5)

**Resistência:** For +6, Des +6, Int +8, Car +9

**No turno:** 2 ataques com a Arma encantada, **ou** 1 Ordem. A Presença imperial é um Gesto.

**Ataques:**
- **Arma encantada:** 2d8 + 2 (o Mestre escolhe a arma; é mágica e fere monstros)
- **Ordem:** um capanga ou monstro aliado a até 18 m que o ouça faz 1 ataque agora, usando o Reflexo dele.

**Habilidades especiais:** **Presença imperial:** os aliados dele são imunes a medo. **Gesto**, 1× por combate: inimigos a até 18 m testam Car DC 16 ou perdem o Deslocamento e o Reflexo no próximo turno deles. **Difícil de matar:** recursos, sósias e fortunas fazem dele um **arco inteiro**, não um combate. Vantagem nos testes contra **Encantado** e **Fascinado**.

**Comportamento:** Nunca luta primeiro: manda capangas e monstros, foge por uma rota preparada e volta em outro arco.

**Suvenires:** o que um humano deixa — dinheiro, equipamento, documentos, e as **consequências** de tê-lo derrubado.

---

### Variantes rápidas (modificadores)

> Você não precisa de uma ficha nova para variar um monstro. **Aplique um destes modificadores** a qualquer criatura do bestiário e ela vira outra ameaça — barato e instantâneo. Combine no máximo dois.

| Variante | Ajuste nos stats | Quando usar |
|---|---|---|
| **Alfa / Matriarca** | +50% PV · +2 no acerto e no dano · aliados do mesmo tipo a 6 m ganham +1 no acerto · XP +25% | o líder da matilha, o chefe do bando |
| **Filhote / Jovem** | −50% PV · −2 no dano · XP −50% | ninhadas, treino, encontro fácil de nv baixo |
| **Veterano** | +25% PV · ganha 1 manobra tática (desarmar, derrubar ou recuar de graça) · XP +15% | o sobrevivente calejado que já lutou com heróis |
| **Corrompido (do Tártaro)** | +25% PV · ataques causam +1d6 necrótico · imune a medo · XP +25% | criaturas tocadas pelo abismo |
| **Faminto / Enfurecido** | +3 no dano · −2 AC (ataca sem se defender) · não recua | besta desesperada, encurralada ou provocada |
| **Espectral** | metade do dano físico o atravessa (resistência) · move-se por paredes · **fraqueza a bronze celestial** (+50%) | o fantasma persistente da criatura |
| **Colossal** | dobra o PV e o tamanho · ataques atingem todos os adjacentes ao alvo · −2 iniciativa · XP +50% | a versão "boss" de um monstro comum |

## 3. Suvenires e drops — regras gerais

> Sistema de itens deixados por monstros mortos.

### 3.1. Como rolar
- **Para cada monstro morto, role 1d20** na tabela de suvenires daquele monstro.
- O número rolado indica qual item é dropado (ou nenhum, se o número não está na tabela).
- **Notação da coluna Rolagem:** números separados por vírgula (ex.: `1, 5, 17`) são resultados **avulsos** — cada um cai aquele item; um intervalo com traço (ex.: `7-10`) cobre **todos os valores entre eles**; `Garantido` cai sempre que o monstro for derrotado adequadamente.
- Itens que podem virar mais de um tipo de equipamento trazem um dado entre parênteses (ex.: `1d4: jaqueta ou bota`): role-o para definir qual.
- **Para grupos** de monstros (ex.: 5 cabras), role 1d20 individualmente para cada um.

### 3.2. Como itens "se transformam"
Quando um semideus toca uma parte de monstro recém-morto que pode virar item mágico, o item se manifesta naturalmente em sua mão (cinto, anel, arma, etc.). Esse é o "presente do monstro" para o herói que o derrotou.

### 3.3. Itens "troféu"
Itens marcados como "(troféu)" não viram equipamento mágico. São apenas itens decorativos/colecionáveis. Podem ser vendidos para mortais comuns por moedas, ou usados em rituais por filhos de Hécate/Hades.

### 3.4. Sangue de monstro
Item raríssimo. Apenas alguns monstros deixam sangue (Hidra, Drakon, certos especiais). Sangue de monstro pode ser usado em poções (filhos de Hécate) ou para banhar lâminas (vira lâmina envenenada).

### 3.5. Ouro/moedas e equipamentos mortais
Monstros não dropam ouro nem armas modernas. Esses vêm de inimigos humanos (guerreiros mortais, cultistas, etc.). Regras de moeda, paridade e preços na **seção 9**.

## 4. Recuperação — referência rápida

> Regras completas no **Livro do Jogador, seção 9** (descanso, Néctar/Ambrosia, recuperação temática, ferimentos graves). Abaixo, só a referência de mesa.

| Recurso | Recupera | Tempo | Restrição |
|---|---|---|---|
| Descanso curto | 50% PV/PM | 1h ininterrupta | até 2 por dia |
| Descanso longo | 100% PV/PM + Ímpeto | 8h dormindo | 1× por dia |
| Néctar/Ambrosia | 2d10 + 2 × nível PV E PM | 1 dose | doses com menos de 1h entre si são "seguidas"; a 4ª seguida = morte por queima |
| Ambiente temático do ancestral | 50% PV/PM | 30 min no ambiente | 1× por descanso longo |
| Refeição calma | 2d8+4 PV/PM | 30 min | 1× por descanso longo; interrompida = só 1d6 |
| **Ferimento grave** (PV < 25% pós-combate) | PV não passa de 75% até tratar | — | trata com cura mágica direta, Néctar/Ambrosia em dose dobrada, curandeiro semideus (1 dia) ou visita a Acampamento |

**0 PV e morte (resumo de mesa — regra completa no Livro do Jogador, seção 8.6):** a 0 PV o herói fica Caído (inconsciente, morrendo). No início de cada turno dele, **Teste das Moiras**: 1d20 puro, 10+ = sucesso (**+2** se há aliado consciente a 9 m). **3 sucessos** estabiliza, **3 falhas** morre; 1 nat = 2 falhas, 20 nat = acorda com 1 PV; dano enquanto Caído = 1 falha (2 se crítico). Cura acima de 0 traz de volta de pé. Golpe que leve a **−PV máximo** mata na hora. As **Condições** padronizadas (abalado, restrito, atordoado, exaustão, etc.) estão na seção 6.5 do Livro do Jogador.

## 5. Itens mágicos

> Catálogo de itens com efeitos mecânicos. Organizados em 7 categorias.

### 5.1. Consumíveis

| Item | Efeito | Doses/uso |
|---|---|---|
| **Néctar** | Cura **2d10 + 2 × nível** PV E PM. Doses com menos de 1h entre si contam como seguidas: até 3 é seguro; a 4ª = morte por queima. | 1 copo (~250 ml) |
| **Ambrosia** | Cura **2d10 + 2 × nível** PV E PM. Mesmas regras. | 1 tablete (~tamanho chiclete) |
| **Frasco de Fogo Grego** | Ao quebrar: **4d12 dano de fogo** em raio 3 m. Acende inflamáveis. Não acende em metal/bronze celestial. | 1 frasco, descartável |
| **Poção Curativa** | Cura **1d8 PV** ao beber. Efeito instantâneo. | 1 dose |
| **Poção Curativa Maior** | Cura **3d8 PV + remove 1 condição** (veneno, paralisia, charme). | 1 dose |
| **Poção de Resistência** | Resistência a 1 elemento (fogo/água/raio/frio) por 1h. Escolhe ao usar. | 1 dose |
| **Poção da Sorte** | Vantagem em 1 teste qualquer dentro de 1h após beber. | 1 dose |
| **Vapor de Náiades** | Frasco — ao quebrar perto de aliado, **cura 5d4 PV instantaneamente** (aspersão mágica). | 1 frasco, descartável |
| **Apito de Cão Infernal** | Sopra e quebra: invoca 1 cão infernal **aliado** (stats do bestiário) por 5 turnos. Referência: o apito do Dédalo para a Sra. O'Leary. | 1 uso |
| **Pó de Sono (Hipnos)** | Lançado em raio 3 m: alvos testam For DC 13 ou **dormem 1d4 turnos**. | 1 uso |
| **Antídoto de Pã** | Remove todo veneno e doença e cura **2d8 PV**. | 1 dose |

### 5.2. Armas mágicas

| Item | Efeito | Requisito |
|---|---|---|
| **Lâmina de Bronze Celestial** | Espada padrão de bronze celestial. Fere monstros e semideuses; atravessa mortais (regra de material, Jogador 8.4.2). Sem bônus extras. | – |
| **Lâmina do Pavor** | Espada com aura de medo: alvos atingidos testam Car DC 14 ou ficam **Abalados** por 1 turno. | – |
| **Tridente Pessoal** | Lança de bronze celestial. **+3 dano contra alvos aquáticos**. Pode ser arremessada e volta à mão. | – |
| **Arco de Apolo (réplica)** | Arco mágico. **+2 dano radiante contra criaturas das trevas/mortos-vivos.** | – |
| **Adaga das Sombras** | Adaga de ferro estígio. **Drena 1d4 PV permanente** de semideuses e monstros a cada golpe (mortais sofrem só o dano normal). | – |
| **Lança da Verdade** | Lança encantada. Alvo atingido testa Car DC 14 ou **confessa uma verdade ao redor**. | – |
| **Machado do Vulcão** | Machado mágico forjado em magma. **+1d6 dano de fogo** por golpe. | For 14 |
| **Chicote Encantado** | Chicote de bronze celestial. **Pode pegar e puxar alvos** (For DC 12 do alvo para resistir). | – |
| **Xifos Gêmeo** | Par de espadas curtas de bronze celestial. Par leve: usa a regra de **duas armas** (Jogador 6.3.1) com só −1 no segundo ataque. | – |
| **Pilum Imperial** | Lança de ouro imperial **arremessável que volta à mão**; **+1d6 dano contra monstros**. | – |

### 5.3. Armaduras mágicas

| Item | Efeito | Requisito |
|---|---|---|
| **Armadura de Bronze Celestial** | Armadura média mágica. **+5 AC.** Funciona contra ataques mitológicos. | mdd máx +2 |
| **Capa de Hermes** | Capa com pequenas asas. **+5 m de velocidade** + **+1 AC**. Permite pequenos saltos planados. | – |
| **Manto de Camuflagem Verde** | Capa de tecido especial. **Vantagem em furtividade em natureza** (floresta, montanha). | – |
| **Túnica de Atena** | Túnica encantada. **Resistência a confusão e charme** (vantagem em testes de resistência). | – |
| **Escudo Aegis (réplica)** | Escudo mítico encantado. **+5 AC** e 1× por turno, um inimigo que olhe para ele testa Car DC 15 ou **fica Abalado** por 1 turno. | For 12 |
| **Manto de Penas de Harpia** | Capa leve de penas. **+1 AC**; permite planar (sem dano de queda) e saltos longos. | – |

### 5.4. Acessórios

| Item | Efeito | Requisito |
|---|---|---|
| **Tênis Voadores** | Sapatos com asas. **Habilidade de voar e +2 AC quando em voo.** | Des 14 |
| **Cinto Hefestiano** | Cinto utilitário mecânico. Fornece **15 utilidades mecânicas pequenas** (chaves, ganchos, lupas, ignidores, ferramentas) antes de precisar recarregar 1h. Também guarda itens pequenos sem limite (bolso espacial). | – |
| **Relógio Escudo** | Relógio que vira escudo. **+1 AC** quando aberto. Ocupa 1 mão. | – |
| **Pulseira de Quartzo Negro** | Pulseira de Hades/Plutão. **Sente mortos a 50 m** (passivo). Brilha leve em presença de mortos-vivos. | – |
| **Anel de Anfitrite** | Anel marinho. **Respira embaixo d'água** e +1 Des em ambiente aquático. | – |
| **Colar de Hécate** | Colar encantado. **Regenera +5 PM por hora de descanso** (cumulativo com descanso curto/longo). | – |
| **Sandália de Hermes** | Sandálias velozes. **Velocidade +50% por 1h.** 1 uso por dia. | – |
| **Anel da Verdade (Atena)** | Anel formal. **Sabe se NPC mente abertamente** ao toque (passivo). | – |
| **Brincos de Afrodite** | Brincos encantados. **+1 Car** enquanto usados. | – |
| **Bússola de Hermes** | Aponta sempre o caminho mais rápido a um destino conhecido; vantagem em testes para não se perder. | – |
| **Amuleto de Tique** | **1× por dia**, refaz uma rolagem sua (fica com o novo resultado). | – |
| **Aljava Inesgotável (de Apolo)** | Nunca fica sem **flechas comuns**. Além disso, **1× por combate**, a próxima flecha disparada se **multiplica em 1d4 cópias** (cada uma ataca um alvo à escolha, dano normal de arco). | Arco como Arma Predileta |
| **Tochas da Névoa (de Hécate)** | Acesa, **dobra o alcance e a potência** das suas manipulações de Névoa (Domínio da Névoa e magias de névoa/ilusão). Para filhos de Hécate, magias de **ilusão e neblina custam metade do PM** enquanto a tocha estiver acesa. | Ocupa 1 mão |

### 5.5. Veículos / Ferramentas míticas

| Item | Efeito |
|---|---|
| **Velocino de Ouro** | Pele encantada de Áries Mítico. **Cura 3d8 PV quando vestido por 5 minutos contínuos.** **+2 AC, −1 Des** enquanto vestido. Item único, raríssimo. |
| **Biga de Apolo (réplica)** | Carruagem solar. **Reduz viagens à metade do tempo.** Cabe magicamente 10 pessoas. Voa em céu aberto. |
| **Espelho Iris** | Espelho encantado. Pode enviar **mensagem iris** de e para qualquer lugar (custa 1 dracma de ouro por mensagem). Sem necessidade do conjurador ter habilidade. |
| **Lyra de Apolo (réplica)** | Lyra mágica. Magias de música conjuradas por usuário ficam **50% mais potentes** (raio, alvos, ou dano). |
| **Mochila Sem Fundo** | Mochila de Hermes. **Carrega itens ilimitados, peso reduzido pela metade.** Itens dentro nunca se perdem. |
| **Boné de Invisibilidade (de Atena)** | Boné abençoado por Atena: torna o usuário invisível por 5 min de uso. Recarga: 1h sem usar. |
| **Tenda Dobrável** | Montada em 1 min; quem dorme dentro faz um descanso longo mesmo em terreno hostil. 1× por dia. |
| **Corno da Abundância (Cornucópia)** | Produz **comida e bebida mortais à vontade** para o grupo (uma refeição completa conta como refeição calma — Jogador 9.1.1). Em combate, **1× por turno**, cospe uma rajada de frutas e objetos: **2d6 de impacto** num alvo a até 6 m, que testa For DC 13 ou fica **Caído**. Não cria néctar nem ambrosia. |
| **Cálice das Vozes (de Dionísio)** | Cheio de vinho, com um objeto de alguém mergulhado nele, abre um canal de **voz e imagem** com essa pessoa (como uma mensagem-íris, mas **sem custo de dracma**). Dura uma conversa. **1× por dia.** |

### 5.6. Artefatos lendários

> Itens divinos únicos. **Não são vendidos, comprados ou encontrados normalmente.** São concedidos por concessão narrativa do Mestre, geralmente em momentos-chave da campanha. Usar um artefato sem ser o deus dono ou seu abençoado direto é arriscado (consome PV/PM ao usar, atrai atenção divina hostil).

| Artefato | Deus dono | Efeito (resumo) | Restrição |
|---|---|---|---|
| **Tridente de Poseidon** | Poseidon | Controle total dos mares; mata monstros marinhos em 1 hit; pode criar terremotos. | Apenas Poseidon ou herói abençoado por ele. |
| **Raio Mestre de Zeus** | Zeus | Lança raio contra qualquer alvo visível: 10d10 dano. Causa tempestade global ao ser brandido. | Apenas Zeus ou herói abençoado. Usar sem permissão = morte por raio reverso. |
| **Capacete da Escuridão** | Hades | **Invisibilidade total e imunidade a detecção** (até magia). Atravessa paredes silenciosamente. | Apenas Hades ou herói abençoado. |
| **Égide de Atena (autêntica)** | Atena | Escudo divino: **+10 AC**, **aterroriza inimigos** (Car DC 18 ou fogem 3 turnos). Contém a cabeça da Medusa. | Apenas Atena ou herói abençoado. |
| **Cinturão de Afrodite (Cestos)** | Afrodite | **Charme absoluto sobre 1 alvo** (sem teste de resistência). Dura até romper a aliança. | Apenas Afrodite ou herói abençoado. |
| **Arco de Ártemis (autêntico)** | Ártemis | Arco prateado mítico: **+5 dano de prata** + nunca erra alvo declarado. | Apenas Ártemis ou Caçadoras. |
| **Caduceu de Hermes** | Hermes | **Viagens instantâneas** para qualquer lugar conhecido; cura por toque (5d8 PV). | Apenas Hermes ou herói abençoado. |
| **Foice de Cronos** *(MUITO perigosa)* | Cronos (Titã) | Pode ferir qualquer ser, incluindo deuses. Drena alma do alvo. **Item maldito** — usá-la corrompe lentamente o portador. | Não tem dono atual. Item de campanha final. |

### 5.7. Itens únicos de herói

> Armas-assinatura de heróis específicos do cânone. **Peças únicas** — existe apenas uma de cada no mundo. Concedidas só por decisão narrativa do Mestre (presente divino, herança, achado lendário), nunca compradas ou reproduzidas.

| Item | Efeito |
|---|---|
| **Anaklusmos (Contracorrente / Riptide)** | Espada de bronze celestial que vira uma **caneta** quando guardada e **sempre retorna ao bolso do dono**. Dano de espada longa. Arma de Percy Jackson. |
| **Moeda Ivlivs (de Jason)** | Moeda de ouro imperial. Girada no ar, transforma-se conforme o lado que cai: **cara → gládio** (1d8); **coroa → pilum** (1d8, arremessável, volta à mão). Vira moeda de novo ao ser guardada. Arma de Jason Grace. |
| **Sicas Gêmeas (lâminas-anel)** | Par de **sicas** (lâminas curtas e curvas) de **ouro imperial** guardadas como **dois anéis** (um em cada mão); ao fechar os punhos, as lâminas surgem. Armas de Meg McCaffrey, filha de Deméter. Concedem o estilo **Dimachaerus — Duas Lâminas** (Jogador 2.7) no patamar Iniciado; se o portador já treina o estilo, **avança um patamar** enquanto as empunha (até Mestre). **+1d6 contra monstros** (ouro imperial). Vistas em *As Provações de Apolo*. |

### 5.8. Relíquias de campanha

> Relíquias não se compram e não caem de monstro: o herói as conquista. São a recompensa de um arco, dadas por um deus agradecido, achadas no fundo de uma missão impossível ou tiradas do corpo de um inimigo lendário. E elas **crescem com o herói**.

**Como funcionam:**
- **Vínculo.** Cada relíquia se sintoniza com **1 herói** (quem a mereceu). Só ele acessa os poderes dos estágios avançados; nas mãos de outro, é só um item bonito.
- **Três estágios.** A relíquia desperta conforme a campanha avança:
  - **Adormecida** — ao receber (poder modesto).
  - **Desperta** — quando o portador cumpre uma **condição temática** (o Mestre define ao conceder; geralmente um marco do arco).
  - **Plena** — no **clímax do arco** ou após um feito maior.
- **Gancho de história.** Toda relíquia carrega uma origem — use-a como fio narrativo (de quem era? por que escolheu este herói?).
- **Ritmo.** Conceda 1 relíquia por herói a cada **arco grande**, no máximo. São momentos, não loot.

#### Relíquias-exemplo

**⚔️ Lâmina do Nome** — *uma espada que lembra quem você derrubou.*
- **Adormecida:** espada de bronze celestial (dano de espada longa).
- **Desperta** (após vencer um inimigo muito mais forte): +1d6 de dano; brilha perto de monstros.
- **Plena** (clímax): 1× por combate, um golpe **ignora resistências** e causa +3d6. Os nomes dos inimigos lendários que ela derrubou ficam gravados na lâmina — e monstros que os temiam fazem teste de medo ao vê-la.

**🛡️ Égide do Guardião** — *o escudo de quem se joga na frente primeiro e pensa depois. Se você protege os outros antes de si, ele te achou.*
- **Adormecida:** +1 AC; uma sensação de calma sob ataque.
- **Desperta** (após salvar um aliado caído a 0 PV): +3 AC; 1× por combate, absorve um ataque inteiro destinado a você ou a um aliado adjacente.
- **Plena:** aliados adjacentes ganham +2 AC; 1× por dia, ergue uma barreira que bloqueia uma magia ou um ataque em área.

**🧭 Bússola das Moiras** — *o fio do destino enrolado num ponteiro. Ela aponta para onde a profecia quer levar você.*
- **Adormecida:** aponta sempre o rumo mais relevante à profecia do arco (ferramenta de Mestre para guiar).
- **Desperta:** 1× por sessão, faz uma pergunta de **sim/não** sobre o futuro próximo — resposta verdadeira, mas enigmática.
- **Plena:** 1× por arco, as Moiras concedem um **fio reservado**: refaça uma cena ou decisão crucial (rebobina narrativa). Usar isso atrai a atenção das Moiras — nada é de graça.

**⚙️ Coração de Bronze** — *um autômato que cresce com você.*
- **Adormecida:** um pequeno autômato companheiro (batedor; stats fracos, não luta).
- **Desperta:** o autômato cresce e combate junto (stats padrão de invocação, permanente, não ocupa o limite de invocação).
- **Plena:** torna-se um aliado de verdade (stats de monstro Tier 2-3 aliado) com personalidade própria — e uma opinião sobre você.

**🍷 Cálice do Sacrifício** — *cura que cobra. Beba com sabedoria.*
- **Adormecida:** 1× por dia, quem bebe cura 3d8 PV.
- **Desperta:** cura 5d8 e remove 1 condição — mas o portador sente um peso crescente (sabor de Mestre).
- **Plena:** 1× por arco, **ressuscita um aliado morto** — mas o Cálice cobra um preço à altura (o Mestre define: uma lembrança, um ano de vida, um vínculo). Relíquia ambígua, no melhor estilo de Hades.

### 5.9. Dádivas divinas

> Quando o grupo conquista o **favor de um deus** — salva um templo, cumpre um pedido, defende a honra da divindade — esse deus pode conceder uma **Dádiva**: uma bênção **temporária**, que dura **até o fim do arco** atual. É diferente da Bênção-origem (Livro do Jogador 2.3.2): não muda a ficha, é um presente de gratidão.

**Regras:** 1 Dádiva ativa por deus de cada vez; some quando o arco fecha (ou se o grupo cair em desgraça com aquele deus).

| Deus | Dádiva (dura até o fim do arco) |
|---|---|
| **Zeus/Júpiter** | Viagens livres de tempestade; **1× por arco**, um raio cai sobre 1 inimigo visível (**10d6**). |
| **Poseidon/Netuno** | Todo o grupo **respira embaixo d'água** e nada como peixe; vantagem em testes em ambiente aquático. |
| **Hades/Plutão** | **Salvo-conduto do Submundo**: o grupo entra e sai uma vez sem ser barrado; mortos-vivos comuns não os atacam. |
| **Atena/Minerva** | **1× por sessão**, o grupo recebe a leitura certa de um plano, enigma ou armadilha. |
| **Apolo** | Cura **dobrada** sob luz solar; **1× por arco**, uma profecia clara (sem enigma). |
| **Ares/Marte** | **1× por combate**, um herói à escolha entra em fúria (+1d6 dano, −5 dano recebido) por 2 turnos. |
| **Afrodite/Vênus** | **Vantagem** em todos os testes sociais do grupo; primeiras impressões sempre favoráveis. |
| **Hefesto/Vulcano** | Reparos e forja sem custo durante o arco; **1 item** do grupo ganha +1 (dano ou AC). |
| **Hermes/Mercúrio** | Viagens pela **metade do tempo**; **1× por sessão**, uma mensagem instantânea a qualquer pessoa. |
| **Dionísio/Baco** | **1× por combate**, inimigos em raio 10 m testam Int DC 15 ou ficam confusos 1 turno. |
| **Demeter/Ceres** | O grupo nunca passa fome ou sede; cura natural em descanso **+50%**. |
| **Ártemis** | À noite, o grupo **não pode ser surpreendido** e tem vantagem em rastreio e caça. |
| **Hécate** | **1× por sessão**, uma magia do grupo é lançada com **metade do PM**; vê-se através de qualquer Névoa. |

> Para deuses fora desta lista, improvise no mesmo nível: um benefício temático, útil por um arco, com no máximo um "gatilho forte" por arco/sessão.

## 6. Tabelas de críticos

### 6.1. Erros críticos (1d100)

> Quando o atacante tira **1 natural no d20** em um ataque, ele rola **1d100** nesta tabela e sofre o efeito correspondente.
>
> Estilo: humor + temática Percy Jackson. Mestre pode adaptar narrativamente.

| Rolagem | Nome | Efeito |
|---|---|---|
| 01–04 | **Piso Molhado** | Fica caído por 1 rodada. |
| 05–08 | **Meus Olhos! Meus Olhos!** | Cego por 1 rodada. |
| 09–12 | **Na Cara Não, Tio** | **Atordoado** por 1 turno (perde o próximo Feito). |
| 13–16 | **Pulmão de Fumante** | Ganha 1 nível de exaustão (cumulativo; 5 níveis = inconsciência). |
| 17–20 | **Mão de Cheetos** | Arma escapole, cai a 10 m de distância. |
| 21–24 | **Ataque de Pânico** | Testa Int DC 10. Falhando, fica **Abalado** em relação ao alvo (desvantagem contra ele). Refaz teste no fim de cada turno. |
| 25–28 | **Cisco no Olho** | −3 em todas jogadas de ataque pelo resto da luta. |
| 29–32 | **Calma, Preciso Me Deitar** | Cai no chão, não pode se levantar até o próximo turno seu. |
| 33–36 | **Alvo Chamativo** | −2 AC por 1 rodada. |
| 37–40 | **Alvo Muito Chamativo** | Todos os ataques contra você são com vantagem por 1 rodada. |
| 41–44 | **Dor de Barriga** | Algo que comeu no dia anterior te faz mal. Testa Int DC 15: falha = 1d8 + 2 dano; sucesso = metade. |
| 45–48 | **Sempre Faça a Revisão Anual** | Sua arma perde efetividade: −3 dano com ela até ser consertada (1h + ferramentas). |
| 49–52 | **E Sempre Leve um Estepe** | Se a arma **não for mágica**, ela quebra e fica ineficaz até ser consertada. Se for **mágica**, ela explode: todos a 10 m sofrem 3d6 dano de trovão. A arma fica intacta. |
| 53–56 | **Distraído** | Testa Int DC 15. Falhando, tem desvantagem em todos os testes de resistência pelo resto da luta. |
| 57–60 | **Eu Sou do Seu Time!!** | Acerta 1 aliado aleatório a 1,5 m de você (se corpo a corpo) ou o aliado mais próximo do seu alvo (se à distância). |
| 61–64 | **No Calcanhar de Aquiles** | 1d4 dano + ferido na perna: perde 5 m de movimento até descanso curto/longo ou cura mágica. |
| 65–68 | **Confiança? Deixei na Barraca** | Testa Int DC 15. Falhando, desvantagem em todos os golpes contra o alvo pelo resto da luta. |
| 69–72 | **Traumas de Infância** | Algo que a criatura fez ou disse te lembrou de um trauma. Desvantagem em testes de interação social (Carisma) por 1d6 dias + dorme mal (só recupera metade dos PV em descanso longo durante esse período). |
| 73–76 | **Não Falte aos Treinos** | Você abre brecha: oponentes a 1,5 m podem desferir 1 Bote contra você sem gastar Reflexo. |
| 77–80 | **Feridas Profundas** | Seus cortes infeccionam: 1d4 + 1 dano por hora e **não recupera PV em descansos** até receber tratamento de kit médico ou cura mágica. |
| 81–84 | **Sabe Quando a Porta Fecha nos Dedos?** | 1d4 dano + machuca a mão. Não pode usar essa mão até descanso curto ou cura mágica (magias com componente somático demoram o dobro do tempo). |
| 85–88 | **Você Não Tem Timing** | Alguma distração te coloca no último lugar da fila de iniciativa. Se já era o último, perde o próximo turno inteiro (Feito e Deslocamento). |
| 89–92 | **Você Precisa de um Banho** | Aliados a 1,5 m têm desvantagem em ataques (distração pelo seu cheiro). Inimigos sentem fúria e ganham +1 dano contra você. Dura até você se banhar. |
| **93–94** | **Atenção das Fúrias** *(temática PJ)* | Seu erro chamou atenção do submundo. No próximo turno, 1 Fúria menor aparece e se mantém presente até o fim do combate (mestre arbitra). |
| **95** | **Ira de Ares** *(temática PJ)* | Você gritou um palavrão que ofendeu Ares. Pelo resto da luta, todos os seus inimigos têm **+1d6 dano** em ataques contra você. |
| **96** | **Maldição das Moiras** *(temática PJ)* | As Moiras notaram você. Sua próxima rolagem importante (de combate, de teste, qualquer uma) é com **desvantagem cumulativa de 1d4**. |
| **97** | **Profecia Ruim** *(temática PJ)* | Você ouve sussurro do Oráculo prevendo seu próximo erro. Pelo resto da sessão, qualquer 1 natural rolado por você é tratado como rolagem 95–96 (efeito grave) em vez de menor. |
| **98** | **777 Caça-Níqueis** | Role mais 3 vezes nesta tabela (1d100 cada) e sofra os 3 efeitos. Se algum cair em 93 ou mais, ignore-o e role de novo. |
| **99** | **Seu Irmão Mais Velho** | Você se acerta com o ataque normal. Aplica dano normal a si mesmo. |
| **100** | **Pare de Se Bater** | Você se acerta com **acerto crítico máximo**: subtrai do seu PV o dano máximo possível desse ataque (rola dado de dano no máximo, dobra). Pode ser fatal. |

---

### 6.2. Acertos críticos (1d20)

> Quando o atacante tira **20 natural no d20**, o dano é **dobrado** (regra padrão da seção 6.4 do Livro do Jogador). **Adicionalmente**, ele pode rolar 1d20 nesta tabela para um efeito tático extra.
>
> Opção: o jogador pode renunciar ao efeito extra e simplesmente aplicar o dano dobrado. A escolha é livre antes da rolagem.

| Rolagem | Nome | Efeito |
|---|---|---|
| 1–2 | **Desarme** | Alvo testa For DC 14. Falhando, perde a arma (cai a 5 m). |
| 3–4 | **Derrubada** | Alvo testa For DC 14. Falhando, cai no chão. |
| 5–6 | **Atordoamento** | Alvo testa For DC 14. Falhando, fica **Atordoado** (perde o próximo Feito). |
| 7–8 | **Ferida na Perna** | Alvo perde **50% da velocidade** até descanso curto/longo ou cura mágica. |
| 9–10 | **Quebra de Armadura** | A armadura do alvo sofre **1 avaria** (−1 no bônus de AC; Jogador 8.5.7) até ser consertada. |
| 11–12 | **Empurrão** | Alvo é lançado **5 m para trás**. Se bater em parede/obstáculo, sofre +1d6 dano. |
| 13–14 | **Sangramento** | Alvo perde **1d6 PV por turno por 3 turnos** (hemorragia). Pode ser estancado com Int DC 12 + 1 Feito. |
| 15–16 | **Cegueira Temporária** | Alvo cego por 1 turno (testes de ataque com desvantagem). |
| 17–18 | **Provocação** | Você ganha vantagem em ataques contra esse alvo no próximo turno. |
| 19 | **Combo** | Você ganha **1 ataque extra imediato** contra qualquer alvo válido. Sem ação adicional. |
| 20 | **Golpe Divino** | Dano dobra **de novo** (4× do dano original total). Se já causava dano máximo, adiciona 2d8 elementais (mestre escolhe o tipo: fogo, raio, frio, etc). |

## 7. NPCs recorrentes

> Esta seção é mantida pelo Mestre conforme NPCs importantes aparecem nas campanhas. Comece com os clássicos do cânone e adicione conforme necessário.

### 7.1. NPCs clássicos do cânone (sempre disponíveis)

- **Quíron** — Centauro, diretor de atividades em Acampamento Meio-Sangue. Treinador de heróis há milênios.
- **Senhor D (Dionísio)** — Diretor de Acampamento Meio-Sangue (em desgosto após uma punição de Zeus). Cínico mas relativamente benigno.
- **Oráculo de Delfos** — Origem das profecias. Atualmente uma múmia ressecada (no cânone) ou pessoa viva (depois de *O Último Olimpiano*).
- **Argos** — Segurança coberto de olhos por todo o corpo (vê em todas as direções), em Acampamento Meio-Sangue.
- **Reyna** — Pretora romana, filha de Belona, presente em Acampamento Júpiter (até *A Tumba do Tirano*, quando deixa o cargo e vira Caçadora de Ártemis).

### 7.2. Sátiros e ninfas
Geralmente neutros ou aliados. Sátiros buscam semideuses; ninfas aparecem em fontes, árvores, riachos.

### 7.3. NPCs da campanha
*(adicione aqui conforme aparecerem em sessão)*

## 8. Profecia e escala narrativa

> Profecia é o motor narrativo do cânone Percy Jackson. Toda campanha grande tem uma.

### 8.1. Como escrever uma profecia (formato do cânone)

Uma profecia soa como **destino sendo declarado**, não como instrução ao grupo. Siga esta fórmula e ela vai soar como as do Rick:

- **5 a 6 versos curtos**, cada um um *beat* do arco: o rumo ou a tarefa, uma perda, um sinal/guia, a condição de vitória, um fardo — e, no fim, **uma desgraça pessoal** (o soco no estômago).
- **Tom declarativo, no futuro do destino:** em **2ª pessoa** nas profecias de missão ("irás para o oeste", "falharás em salvar", como as do Percy) ou em **3ª** nas Grandes Profecias ("hão de ir", "um perecerá"). A profecia afirma o que *vai* acontecer, não manda o grupo fazer. Números são bem-vindos ("Cinco devem ir…").
- **Enigmática por epítetos:** pessoas e lugares aparecem por descrição, **nunca por nome** — "a deusa acorrentada", "a desgraça do Olimpo", "pelas mãos de um parente". O grupo tem que decifrar (e vai errar pelo menos uma linha).
- **Termina no agourento e pessoal:** a última linha é ambígua e dói.
- **Rime, em português.** No original do Rick os versos **rimam**, em **dísticos** (AABB) ou num só som (AAAA), e é a rima que dá o peso de sentença (no cânone: *turned/returned, friend/end*; *bone/own/stone/alone*; *chains/rain, trail/prevail, withstand/hand*). As traduções costumam perder isso. Como o sistema é em português, faça a rima **em português**, com versos curtos e tom grave.

**Exemplo — a profecia do *Ladrão de Raios*, com a rima vertida para o português:**
> *Irás para o oeste, ao deus que se voltou,*
> *e acharás e devolverás o que se roubou;*
> *por quem te chama de amigo serás traído,*
> *e no fim falharás em salvar o mais querido.*

(No original: *turned/returned*, *friend/end* — dísticos AABB. A sentença é a mesma; a rima, nossa.)

> **Cuidado com o número.** Se a profecia fixa "Cinco", o grupo tem de ter cinco. Para grupos de tamanho variável, prefira o indefinido ("Os que descerem…", "Um deve…").

### 8.1.1. Profecia grande (de campanha)

As **Grandes Profecias** do cânone (a do Olimpo, a dos Sete) usam a mesma craft de dísticos rimados — mas o **escopo** é outro. Use este molde quando a campanha inteira gira em torno de uma batalha épica:

- **Aposta cósmica, não missão:** o que está em jogo é o mundo ou o Olimpo, não um objeto roubado ("o mundo em sono sem fim", "as Portas da Morte", "o mundo há de cair").
- **Um escolhido — ou um grupo — ainda sem rosto:** "um filho dos deuses maiores", "sete mestiços". A profecia paira **anos** sobre a mesa; ninguém sabe de quem ela fala (é o mistério de fundo da campanha).
- **Um relógio:** um prazo ou maioridade que se aproxima ("aos dezesseis") — a contagem que dá urgência de longo prazo.
- **Uma escolha binária no fim:** o dilema que decide tudo ("preservar ou arrasar").
- **Nomes próprios míticos e imagética grandiosa** (Portas da Morte, aço amaldiçoado, tempestade ou fogo).

Ela serve de **esqueleto para a campanha inteira**, não para uma sessão só (ver 8.4 e 8.5).

**Exemplos do cânone, com a rima vertida para o português:**

*A Grande Profecia (do Olimpo):*
> *Um meio-sangue dos deuses mais antigos*
> *chegará aos dezesseis, apesar dos perigos;*
> *verá o mundo num sono sem fim,*
> *e a lâmina maldita ceifará sua alma, enfim.*
> *Uma só escolha seus dias vai findar:*
> *o Olimpo preservar ou arrasar.*

*A Profecia dos Sete:*
> *Sete meios-sangues ao chamado hão de vir,*
> *por tempestade ou fogo, o mundo há de cair.*
> *Um juramento a cumprir com o alento final,*
> *e inimigos em armas às Portas da Morte, afinal.*

### 8.2. Como usar profecia em jogo
- **Apresente cedo:** dê a profecia em sessão 1 ou 2 da campanha grande. Deixe os jogadores discutirem.
- **Interpretem mal:** os jogadores devem interpretar errado pelo menos 1 linha. Isso cria reviravolta.
- **Pague no final:** a profecia DEVE se realizar (geralmente de forma surpreendente). Não enrole.

### 8.3. Quem pode pedir profecia
- Filhos de Apolo via **Profecia Pessoal** (escolha nv 15) — 1× por descanso longo, sobre algo próximo.
- Filhos de Atena via **Conselho de Atena** (escolha nv 15) — pergunta direta, resposta sincera.
- **Oráculo de Delfos** — pergunta direta. Mestre arbitra acesso narrativo (geralmente difícil chegar).
- Profecia Auxiliar (Apolo, magia nv 13) — visão dos próximos 5 turnos.

### 8.4. Escala narrativa por arco
- **Arco curto (1-3 sessões):** missão específica. Vilão local, conflito menor.
- **Arco médio (5-10 sessões):** profecia simples. 1 deus contra outro, criatura grande, recuperar artefato.
- **Arco grande (10-20+ sessões):** profecia épica, geralmente envolvendo um Titã ou Gigante. Múltiplos deuses. Fim do mundo se falhar.

### 8.5. Arco em etapas (e como ele vira XP)

Uma profecia central (8.1) já é o **esqueleto de um arco**: cada linha vira uma ou duas etapas jogáveis. Transformar o verso em etapas dá ao grupo uma bússola e a você os ganchos para soltar o **XP de Jornada** (Livro do Jogador, 5.1.1).

**Como montar:**
1. Pegue as linhas da profecia.
2. Para cada linha, defina **1 etapa concreta** — um lugar a alcançar, um inimigo a enfrentar, uma verdade a descobrir.
3. Conforme o grupo cumpre cada etapa, conceda o XP de Jornada e revele a próxima.

**Quanto cada etapa rende (referência):**
- **Etapa intermediária** cumprida → 30% do salto de nível.
- Decifrar a **linha obscura** (aquela que todos interpretaram errado) → bônus de 10%.
- **Última etapa / clímax** → 50-100%.

**Exemplo — profecia do *Ladrão de Raios*, transformada em arco:**

| Linha da profecia | Etapa jogável | XP de Jornada |
|---|---|---|
| "Irás para o oeste, ao deus que se voltou" | Atravessar o país até a entrada do submundo (Los Angeles) | 30% |
| "e acharás e devolverás o que se roubou" | Recuperar o raio-mestre e escapar de Hades | 30% |
| "por quem te chama de amigo serás traído" | Desmascarar o verdadeiro ladrão | +10% (reviravolta) |
| "e no fim falharás em salvar o mais querido" | Clímax: a escolha final do arco | 50-100% |

> **Dica:** anuncie as etapas como objetivos vagos ("o oeste"), não como lista de tarefas. A graça é o grupo **descobrir** o que cada linha queria dizer — e errar pelo menos uma (8.2).

## 9. Economia, moedas e loja

> Semideuses raramente são ricos — mas precisam de néctar, lâminas de bronze e, às vezes, de uma passagem de ônibus. O dinheiro circula em **três moedas**, cada uma para o seu mundo.

### 9.1. As três moedas

| Moeda | Mundo | Para que serve |
|---|---|---|
| **Dracma de ouro** | Semideuses gregos | Serviços místicos (mensagem íris, travessia com Caronte), mercados de acampamento, subornar criaturas gregas |
| **Denário de prata** | Semideuses romanos (Nova Roma) | A mesma função do lado romano; todo o comércio de Nova Roma |
| **Dinheiro mortal** (a moeda local — dólar, real, etc.) | Mundo mortal | Comida, hotel, transporte, roupas, qualquer coisa comprada de mortais comuns |

**Paridade (mantida simples de propósito):**
- **1 dracma de ouro = 1 denário de prata.** Gregos cunham em ouro, romanos em prata, mas no mundo místico o **valor é o mesmo** — um grupo greco-romano misto não precisa fazer câmbio no comércio comum. *(A diferença de metal é só sabor cultural.)*
- **1 dracma ≈ 10 de dinheiro mortal.** Uma dracma é ouro de verdade: vale uma "nota grande". Trocar entre moeda mística e mortal só rola com NPCs certos (filhos de Hermes/Mercúrio, alguns sátiros, Nova Roma).

> **Ritos ligados a um deus específico exigem a moeda da cultura dele — a paridade não vale aqui.** A **mensagem-íris** é um rito **grego**: Íris só atende uma **dracma de ouro** lançada no arco-íris; **denário não funciona**. O mesmo princípio vale para outras oferendas a divindades gregas vs. romanas. Já o comércio comum (armas, néctar, suprimentos) aceita qualquer das duas moedas pela paridade acima.

### 9.2. Preços místicos (em dracmas = denários)

| Item ou serviço | Preço |
|---|---|
| Mensagem íris · travessia com Caronte | 1 dracma *(ritos gregos — só dracma, não denário)* |
| Néctar ou Ambrosia (1 dose) | 5 dracmas |
| Poção Curativa | 8 dracmas |
| Poção Curativa Maior · Antídoto de Pã | 25 dracmas |
| Munição de bronze celestial | **5×** o preço da munição mortal |
| Arma simples de bronze celestial (adaga, lança…) | 40 dracmas |
| Arma marcial de bronze celestial (espada, machado…) | 80 dracmas |
| Armadura leve de bronze celestial | 60 dracmas |
| Armadura média ou pesada de bronze celestial | 120–200 dracmas |
| Qualquer item de **ouro imperial** | **~3×** o equivalente em bronze (e raro: praticamente só em Nova Roma) |
| Reparo de equipamento danificado | ~10% do valor do item |

> Itens **mágicos** propriamente ditos (seção 5) raramente estão à venda — são recompensa de missão, presente divino ou achado lendário. Quando um NPC vende um, o preço é o que a trama pedir.

### 9.3. Dinheiro mortal

No mundo mortal, **use os preços da vida real** (uma refeição, uma diária de motel barato, uma passagem de ônibus). Não precisa de tabela: o ponto dramático é que **heróis quase nunca têm dinheiro sobrando**. Ficar sem grana numa cidade estranha, com monstros no encalço, é parte da aventura.

- Armas e munição **mortais** (aço comum) compram-se normalmente no mundo mortal — mas **atravessam monstros** sem feri-los (regra de materiais, Livro do Jogador 8.4.2).
- Suvenires-**troféu** (seção 3.3) podem ser vendidos a colecionadores mortais por dinheiro mortal.

### 9.4. Com quanto se começa e como se ganha

- **Início:** cada herói começa com **3d6 dracmas** e um troco mortal (o que um adolescente teria no bolso). O acampamento (Meio-Sangue ou Júpiter) fornece **arma de bronze celestial / ouro imperial e armadura de treino** sem custo — ninguém é mandado à morte desarmado.
- **Ganhos:** os deuses pagam mal em moeda (preferem recompensar com itens, bênçãos e glória). Dinheiro vem de **inimigos humanos** (cultistas, mercenários carregam dinheiro mortal e, às vezes, dracmas), de **vender troféus**, e de **pagamentos de missão** dados por NPCs como Quíron, Reyna ou patronos divinos.

### 9.5. Onde se compra

- **Acampamento Meio-Sangue:** loja da Casa Grande — néctar, ambrosia, suprimentos, bronze celestial. Paga-se em dracmas.
- **Nova Roma:** uma cidade de verdade, com mercado completo (armas, armaduras, serviços, ouro imperial). Denários.
- **Mundo mortal:** lojas comuns, para tudo que é mundano. Dinheiro mortal.
- **Mercadores itinerantes** (sátiros, filhos de Hermes/Mercúrio, ninfas): aparecem na estrada com estoque imprevisível — e sempre um preço peculiar.

## 10. O Acampamento e o entre-aventuras

> Nos livros, o acampamento é onde tudo começa e para onde os heróis voltam — o lar entre as missões. No sistema, é onde os personagens **crescem fora do combate**: treinam, curam, forjam e estreitam laços.

### 10.1. Os dois lares

- **Acampamento Meio-Sangue (grego):** em Long Island. Organizado em **chalés**, um por divindade. Fronteira mágica que os monstros não cruzam.
- **Acampamento Júpiter (romano):** perto de Nova Roma (Califórnia). Organizado como uma **legião** em cinco coortes, com disciplina militar — e a cidade de **Nova Roma** anexa, onde veteranos vivem e envelhecem em paz.
- Um herói pertence a **um** dos dois. Visitar o outro é um evento tenso (gregos e romanos têm história) — e uma ótima semente de campanha.

### 10.2. Entre-aventuras (downtime)

Ao fechar um arco, o grupo costuma voltar ao acampamento e passar um tempo lá — de dias a semanas. O Mestre define a janela de downtime disponível; cada atividade custa **tempo**.

### 10.3. Atividades de downtime

| Atividade | Tempo | Resultado |
|---|---|---|
| **Treinar um Estilo** | 2 semanas + um treinador | Aprende um Estilo de Combate no patamar Iniciado (Jogador 2.7). Treinador = conselheiro de chalé, Quíron/Lupa, ou um aliado que já domine o estilo. |
| **Recuperar-se por completo** | 1 semana | PV/PM/Ímpeto cheios, **todos os níveis de exaustão** removidos e **ferimentos graves** tratados. |
| **Forjar / reparar** | varia | Filho de Hefesto/Vulcano (ou o ferreiro do acampamento) cria ou conserta equipamento; bronze celestial / ouro imperial disponível (seção 9). |
| **Fortalecer um vínculo** | 1 cena | Escolha um aliado (PJ ou NPC) e invista numa cena de convívio. Enquanto ele estiver consciente e por perto, o **+2 do Teste das Moiras** (Jogador 8.6) vira **+3** para você. |
| **Buscar orientação** | 1 dia | Oráculo, quadro de missões ou mentor: ganha a próxima pista/missão (gancho de Mestre). |
| **Pesquisar** | 1 dia | Na biblioteca/arquivos do acampamento, aprende **de antemão** a fraqueza de um monstro ou vilão do próximo arco (como Saber dos Monstros, sem teste). |

> **Ritmo:** ofereça uma janela de downtime a cada arco fechado. É ali que os personagens ganham profundidade entre uma profecia e outra.

### 10.4. Estrutura e figuras

**Meio-Sangue (grego):**
- **Chalés:** um por divindade; você mora no do seu ancestral (ou no lotado chalé de Hermes, se ainda não reconhecido). Define grupo social e rivalidades.
- **Quíron:** centauro milenar, diretor de atividades e **o mentor por excelência** (treinador de heróis).
- **Sr. D (Dionísio):** diretor entediado e cínico (cumprindo punição de Zeus). Poderoso, raramente ajuda.
- **Argos** (segurança coberto de olhos) e os **sátiros** (buscadores e conselheiros).

**Júpiter (romano):**
- **Coortes / Legião:** você serve numa das cinco coortes; hierarquia militar, mérito, disciplina.
- **Pretores (ex.: Reyna):** liderança eleita da legião. **Lupa:** a loba que treina e testa os recém-chegados antes de aceitá-los.
- **Nova Roma:** cidade anexa — o sonho de aposentadoria de um semideus (estudar, casar, envelhecer longe da guerra).
