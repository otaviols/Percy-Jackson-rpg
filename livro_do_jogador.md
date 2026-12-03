# Livro do Jogador — RPG Mitos v1.0.0

> Sistema de RPG inspirado em Percy Jackson & Os Heróis do Olimpo.
> Versão 1.0.0 — primeira edição completa e jogável do sistema.

---

*Então você descobriu que é meio-sangue. Primeiro: respira. Segundo: aquela professora que criou asas e tentou arrancar sua cabeça no meio da prova? Não foi alucinação, e a culpa não é sua. Bem-vindo ao clube — o crachá vem com monstros.*

*Vou te dar a real, sem enrolação. Seu pai ou sua mãe é um deus grego (ou romano — a gente chega lá). Isso te dá poderes, um cheiro irresistível pra tudo que quer te comer, e uma expectativa de vida que daria dó num hamster. A boa notícia: você não está sozinho, e dá pra ficar **muito** bom em continuar respirando.*

*Este livro é seu manual de campo: quem você é, o que sabe fazer e como não morrer no primeiro fim de semana. Leia — de preferência antes da próxima Fúria aparecer no shopping.*

---

## Sumário

- [Glossário do sistema](#glossário-do-sistema)
- [1. O que é este jogo](#1-o-que-é-este-jogo)
- [2. Criação de personagem](#2-criação-de-personagem)
  - 2.1 Conceito e história
  - 2.2 Atributos
  - 2.3 Origem divina
  - 2.4 Vida e PM
  - 2.5 Armadura
  - 2.6 Habilidades · Arma Predileta
  - 2.7 Estilos de Combate
- [3. Os deuses](#3-os-deuses)
  - 3.1 Olimpianos gregos
  - 3.2 Bênção
  - 3.3 Caçadoras de Ártemis
  - 3.4 Romanos
- [4. Origens raras](#4-origens-raras)
  - 4.1 Filhos dos Três Grandes
  - 4.2 Filho do Fogo
  - 4.3 Sangue Plural (como surge, segundo ancestral, benefícios, Fardo, em jogo)
- [5. Progressão (subida de nível)](#5-progressão-subida-de-nível)
  - 5.1 XP
  - 5.2 Tabela mestre
  - 5.3 Escolhas livres (Aprimoramento e flex)
- [6. Sistema de testes](#6-sistema-de-testes)
  - 6.1 Resolução padrão
  - 6.2 DC nomeadas
  - 6.2.1 Vantagem/Desvantagem
  - 6.3 Ataques
  - 6.4 Críticos
  - 6.5 Condições
- [7. Magia — regras gerais](#7-magia--regras-gerais)
  - 7.1 Tempo
  - 7.2 Concentração
  - 7.3 Tipos
  - 7.4 Sobreposição
  - 7.5 Falhas
  - 7.6 Invocações
  - 7.7 DC das magias
  - 7.8 Ataque mágico e resistência
  - 7.9 Rituais
- [8. Combate](#8-combate)
  - 8.1 Iniciativa
  - 8.2 Estrutura do turno
  - 8.3 Movimento
  - 8.4 Armas
  - 8.5 Armaduras
  - 8.6 Caído, Teste das Moiras e Morte
  - 8.7 Efeitos comuns (tipos de dano, resistência, PV temporários, terreno, empurrão, queda, voo, escuridão, fôlego)
- [9. Recuperação](#9-recuperação)
  - 9.1 Descanso
  - 9.2 Néctar/Ambrosia
  - 9.3 Temática
  - 9.4 Ferimentos graves

---

## Glossário do sistema

Termos e siglas usados ao longo do livro. Sempre que tiver dúvida, consulte aqui.

| Sigla | Significado | Como calcula |
|---|---|---|
| **BDP** | Bônus de Proficiência | +2 (nv 1-4), +3 (5-8), +4 (9-12), +5 (13-16), +6 (17-20) — ver seção 5.2 |
| **AC** | Classe de Armadura | 10 + mdd (limitado pela armadura) + armadura + escudo — ver 8.5 |
| **DC** | Dificuldade da Categoria | 10/14/18/22 (fácil/médio/difícil/lendário) |
| **PV** | Pontos de Vida | 10 + dado do ancestral + ½ dado por nível |
| **PM** | Pontos de Magia | atributo principal × nível |
| **Ímpeto** | Recurso de guerra (filhos de Ares/Marte/Belona) | (mod For + 1) × nível |
| **DC de magia** | Dificuldade que os seus poderes impõem | 10 + mod do atributo de PM + ½ BDP (guerreiros: mod For) — ver 7.7 |
| **Ataque mágico** | Rolagem dos poderes que precisam acertar | d20 + mod do atributo de PM + BDP vs. AC — ver 7.8 |
| **DC marcial** | Dificuldade dos efeitos de armas e estilos | 10 + mod do atributo da arma + ½ BDP — ver 8.4.2-b |
| **mdc** | Modificador de Carisma | `(Car − 10) ÷ 2`, arredondado para baixo |
| **mdd** | Modificador de Destreza | `(Des − 10) ÷ 2`, arredondado para baixo |
| **mdi** | Modificador de Inteligência | `(Int − 10) ÷ 2`, arredondado para baixo |
| **mdf** | Modificador de Força | `(For − 10) ÷ 2`, arredondado para baixo |

Quando uma habilidade ou magia disser "+mdc no dano" ou "soma mdd no acerto", use o modificador correspondente do personagem.

**Arredondamento:** quando uma regra usar fração ou porcentagem de PV/PM (ex.: 25%, 50%, "metade"), arredonde **para baixo**, salvo indicação contrária. Ex.: 25% de 29 PV = 7,25 → **7 PV**.

---

## 1. O que é este jogo

**RPG Mitos** é um sistema de RPG de mesa inspirado em *Percy Jackson e os Olimpianos* e *Heróis do Olimpo* (Rick Riordan). Os jogadores interpretam **semideuses** — filhos de divindades gregas ou romanas — que enfrentam monstros mitológicos em um mundo moderno onde os deuses ainda existem e influenciam tudo.

**O que esperar:**
- **Mistura de mitologia e cotidiano:** seu personagem vai à escola, mora com um pai ou mãe mortal, mas no fim de semana enfrenta uma Fúria no shopping ou faz uma missão ao submundo.
- **Linhagem divina importa:** seu pai ou mãe divino define quem você é, suas forças e suas fraquezas.
- **Combate tático com elementos sobrenaturais:** d20 + atributo + perícia, igual sistemas familiares. Mas você também tem magias, fúria divina ou bênção de deusa.
- **Profecia e destino:** uma campanha típica gira em torno de uma profecia central que o grupo precisa cumprir.

**Tom recomendado:** humor e perigo lado a lado. Tradições gregas/romanas levadas a sério, mas com leveza dos livros do Rick. Adolescentes e jovens adultos enfrentando coisas grandes demais para sua idade.

## 2. Criação de personagem

### 2.1. Conceito e história

Antes de rolar dados, pense em **quem é o seu personagem antes de saber que é semideus**:

- **Idade:** semideuses tipicamente entram em campanhas dos 12 aos 20 anos.
- **Vida mortal:** com quem vive (mãe? pai? padrastos? avós?), onde estuda ou trabalha, o que gosta.
- **Ligação com o ancestral divino:** geralmente é o pai ou mãe ausente. Quando descobriu? Como sente sobre isso?
- **Conflitos pessoais:** TDAH e dislexia são comuns em semideuses (cânone — viram regra na seção 2.6, "Mente de Semideus"). Família difícil, dinheiro curto, ambiente escolar hostil — tudo dá sabor.

Essas escolhas guiam interpretação e ajudam o Mestre a integrar o personagem na campanha.

### 2.2. Atributos

O sistema usa **quatro atributos**:

| Sigla | Atributo | Para que serve |
|---|---|---|
| Car | Carisma | persuasão, intimidação, presença, charme |
| Des | Destreza | mira, esquiva, furtividade, agilidade, AC |
| Int | Inteligência | conhecimento, percepção, vontade, sabedoria, magia |
| For | Força | corpo a corpo, atletismo, carga, resistência física |

**Rolagem inicial:**
1. Role 4d6 e descarte o menor dado. Anote o resultado.
2. Repita o passo 1 mais três vezes (total de 4 resultados).
3. Se algum resultado for menor que 9, role novamente esse valor.
4. Distribua os 4 resultados livremente entre Car, Des, Int e For.

**Modificador de atributo:** `(atributo − 10) ÷ 2`, arredondado para baixo.

| Atributo | Modificador |
|---|---|
| 1 | −5 |
| 2–3 | −4 |
| 4–5 | −3 |
| 6–7 | −2 |
| 8–9 | −1 |
| 10–11 | 0 |
| 12–13 | +1 |
| 14–15 | +2 |
| 16–17 | +3 |
| 18–19 | +4 |
| 20–21 | +5 |
| 22–23 | +6 |
| 24+ | +7 |

**Soma da herança:** Depois de distribuir, some os bônus do seu ancestral divino (ver tabela dos deuses na seção 3).

**Limites de atributo:**

- **Teto base na criação:** 20. Nenhum atributo do personagem pode começar acima de 20, mesmo com bônus de ancestral.
- **Teto absoluto:** 26. Habilidades de nível alto (Big Three nv 20, Caçadoras, subida de nível, Sangue Plural) podem elevar atributos até 26. Bônus permanentes acima de 26 são truncados nesse valor.
- **Exceção:** bônus **condicionais** (ativos em situação — ex.: "Coberto por sombras: +5 For") e **temporários** (ativos por turnos — ex.: Fúria de Ares, Instinto de Guerra) somam por cima do valor permanente e podem passar do teto. O limite é o que o efeito indicar (ex.: "+5 Des, até 24"); sem limite indicado, o teto é **30**. Ao perder a condição/duração, o atributo volta ao valor permanente.

### 2.3. Origem divina

Todo personagem do sistema tem uma **origem divina** que define seus dados, bônus e poderes. Existem três formas possíveis:

#### 2.3.1. Linhagem (caso comum)
O personagem é **filho biológico de uma divindade.** Mãe ou pai imortal, outro genitor mortal. Recebe:
- O dado de PV do deus.
- Os bônus de atributo do deus.
- O atributo principal de PM ditado pelo deus.
- A lista de heranças e escolhas do deus.
- O **Traço de Sangue** do deus, se ele tiver um (Livro dos Poderes).

A maioria dos jogadores cairá aqui.

#### 2.3.2. Bênção Divina
O personagem é **patrocinado por uma divindade** — não filho dela. A Bênção pode ser concedida a:
- **Um semideus** (linhagem + bênção): camada extra sobre a ancestralidade biológica. Exemplo canônico: Jason, filho de Júpiter, abençoado por Juno.
- **Um mortal** (bênção como única origem divina): raríssimo, caso narrativo, não é uma construção padrão de personagem.

A Bênção sempre tem **propósito narrativo** (a deusa marca o herói para cumprir um desígnio dela). É concedida exclusivamente por decisão do Mestre — **jogadores não escolhem ter Bênção na criação**.

> **Resistência Forte, Dom do deus e Arma Predileta seguem a linhagem.** Um semideus abençoado usa os do seu pai/mãe divino. Um **mortal puro abençoado** (sem linhagem) não tem Resistência Forte nem Dom do deus — define com o Mestre, se a campanha pedir — mas ainda escolhe Habilidades de background e uma Arma Predileta.

Se o personagem **quebra os termos** da Bênção (voto rompido, traição, escolha contrária ao desígnio), perde a Bênção imediatamente e volta a ser exatamente o que era antes: semideus volta a ser semideus normal (mantém linhagem e nível); mortal volta a ser mortal comum (perde tudo).

As deusas que tradicionalmente não dão linhagem, mas concedem Bênção: **Hera, Hestia e Ártemis** (gregas). Entre as romanas, além das contrapartes **Juno, Vesta e Diana**, há **Minerva** — Atena dá linhagem (filhos do pensamento), mas sua face romana Minerva, virgem na tradição, só concede Bênção. Detalhes na seção 3 e na Parte III do Livro dos Poderes.

#### 2.3.3. Origens raras
Algumas linhagens existem, mas quase nunca aparecem: **filhos dos Três Grandes**, o **Filho do Fogo** (Hefesto) e o **Sangue Plural** (mais de um ancestral divino, sempre com um Fardo). Todas estão reunidas na **seção 4**.

### 2.4. Vida e Pontos de Magia

**Pontos de Vida (PV):**
- PV inicial = **10 + dado do ancestral divino** (ver tabela dos deuses).
- **Exemplo.** A Mia, filha de Apolo (2d8 de vida), tirou 5 e 7 no dado: 10 + 12 = **22 PV**. Pouco para quem vive na linha de frente — mas ela prefere acertar de longe, com o arco, a apanhar de perto.
- A cada nível, ganha **metade dos dados do ancestral** — arredonde o **número de dados** para cima: Apolo 2d8 → **1d8**; Zeus/Hades 3d8 → **2d8**; Afrodite/Hefesto/Demeter 3d6 → **2d6**; Atena 4d6 → **2d6**; Ares 4d8 → **2d8**; Hécate/Hipnos/Terminus 2d6 → **1d6 + 1** (o +1 compensa o salto de 2d6 para 1d6, que deixava esses três com bem menos vida que todos os outros). A cada nível, você escolhe **rolar** esses dados ou pegar a **média deles, arredondada para cima** (valor fixo garantido).
- **Mortal abençoado (sem linhagem):** PV inicial = **10 + 1d6** (dado mortal). A cada nível, ganha 1d6 adicional (ou 4 fixo, à escolha).

**Pontos de Magia (PM):**
- PM total = **atributo principal do deus × nível**.
- O atributo principal de cada deus está na tabela dos deuses (geralmente Car ou Int).
- **Exemplo.** O Téo, filho de Hécate (PM por Int), tem Int 16 e está no nível 5: PM = 16 × 5 = **80**. Bastante combustível mágico — ele gasta sem dó, sabendo que um descanso curto devolve metade.
- **PM é fixado ao acordar / início do dia** ou ao subir de nível. Bônus temporários ou condicionais ao atributo principal (ex.: buff de magia, Fúria de Ares) **não recalculam o PM disponível** — apenas afetam dano, AC e outros efeitos derivados.
- Ganhos permanentes de atributo (subida de nível, Caçadora, Sangue Plural) **sim** recalculam o PM total para o dia seguinte.

**Ímpeto (recurso alternativo dos guerreiros):**
Filhos de **Ares, Marte e Belona** não têm PM. Eles têm **Ímpeto** — uma reserva de fúria e aura divina que alimenta suas manifestações sobrenaturais (Coroa Vermelha, Olhar Aterrorizante, Grito de Guerra, etc).

- **Ímpeto máximo = (modificador de Força + 1) × nível.**
- **Exemplo.** A Cláudia, filha de Ares, nível 5, com For 18 (+4): Ímpeto = (4 + 1) × 5 = **25**. E cada golpe que ela leva rende mais um pouco de Ímpeto.

Como ganha e recupera:
- **Início de combate:** a guerra acende o guerreiro — ninguém entra numa briga com preguiça. Ao rolar iniciativa, se o seu Ímpeto estiver abaixo de **nível + mod For**, ele sobe até esse valor (sem passar do máximo).
- **Descanso longo (dormir 8h):** recupera todo o Ímpeto.
- **Em combate:** ganha **+1 Ímpeto cada vez que recebe dano** (a dor alimenta a fúria). Limitado ao máximo.
- **Néctar e Ambrosia não recuperam Ímpeto.**

Habilidades passivas dos guerreiros (Fúria, Fortitude, Instinto de Batalha) **não custam Ímpeto** — são parte de quem o personagem é. Só as manifestações ativas/poderosas gastam o recurso.

### 2.5. Armadura

- **AC base = 10 + modificador de Destreza + bônus de armadura equipada.**
- A tabela completa de armaduras está na seção 8.5 deste livro; itens mágicos individuais aparecem nas fichas e no Livro do Mestre.

### 2.6. Habilidades

Habilidades são os **treinos** de um semideus — o que você aprende na vida mortal, com seu sangue divino, no acampamento e sobrevivendo a missões. Em um teste de uma Habilidade na qual você é **treinado**, soma o **BDP** (como num ataque). Sem treino, qualquer um pode tentar, mas só com o modificador de atributo. Não há "níveis" de Habilidade: ou você é treinado, ou não.

**Mente de Semideus (todo personagem, de graça):**
- **Idioma Divino (dislexia):** sua mente é fiada para o idioma do seu progenitor. Filho de deus **grego** lê e entende **grego antigo**; filho de deus **romano**, **latim** — naturalmente, sem gastar Habilidade. Em troca, texto mortal moderno te dá trabalho. Um semideus com vínculo real com a outra cultura (visitou o outro acampamento, linhagem mista, treino) pode aprender o outro idioma (decisão do Mestre).
- **TDAH:** reflexos aguçados em combate e perigo — o sabor por trás da Habilidade **Instinto**.
- **Faro de monstro e Névoa:** todo semideus sente vagamente a presença de monstros e enxerga a Névoa embaçada. A **vantagem mecânica** (identificar fraquezas, ver através, manipular) vem das Habilidades **Saber dos Monstros** e **Domínio da Névoa**.

**Lista de Habilidades:**

| Habilidade | Atributo usual | O que cobre |
|---|---|---|
| **Proeza** | For/Des | escalar, correr, saltar, nadar, a parede de lava, fugir de monstro |
| **Reflexos** | Des | equilíbrio, esquiva, manobras ágeis |
| **Espreita** | Des | esconder-se e mover-se sem ser notado (de monstros e mortais) |
| **Instinto** | Int | perceber perigo, emboscada e mentira; alerta de batalha |
| **Lábia** | Car | enrolar, mentir, persuadir mortais |
| **Imposição** | Car/For | impor medo e respeito |
| **Palco** | Car | música, atuação, performar, distrair |
| **Estrada** | Int/For | rastrear, achar abrigo/comida, orientar-se em terreno selvagem |
| **Ofício** | Int | forjar, consertar, construir, criar |
| **Condução** | Des | pilotar e cavalgar (carro, biga, pégaso, barco) |
| **Primeiros Socorros** | Int | estabilizar feridos, aplicar néctar/ambrosia e ervas com perícia |
| **Saber dos Monstros** ⭐ | Int | identificar criaturas mitológicas e suas fraquezas |
| **Domínio da Névoa** ⭐ | Car/Int | ver através da Névoa e manipulá-la de leve |

**As duas Habilidades exclusivas de semideus:**
- **Saber dos Monstros:** gaste 1 Feito e teste **Int + BDP** (DC pela raridade da criatura). No sucesso, o Mestre revela **uma fraqueza, resistência ou tática** dela. Conhecendo a fraqueza, você (e os aliados que avisar) ganham **vantagem ou +1d6 de dano** contra aquele tipo de criatura naquele combate.
- **Domínio da Névoa:** você **vê através da Névoa** automaticamente (enxerga a forma real de monstros disfarçados, lê o mundo místico). Com um teste de **Car (ou Int) + BDP**, **manipula a Névoa de leve**: disfarçar uma arma à vista, fazer um mortal "ver" uma explicação mundana, esconder um detalhe pequeno. Manipulação grande continua sendo poder de filho de Hécate.

**Como você adquire Habilidades:**
- **Background (vida mortal):** ao definir o conceito (2.1), escolha **2 Habilidades** que reflitam quem o personagem era antes (o ladrãozinho: Espreita + Lábia; o rato de biblioteca: Instinto + Saber dos Monstros; o atleta: Proeza + Reflexos).
- **Dom do deus:** escolha **1 Habilidade** ligada ao domínio do seu ancestral (filho de Atena → Saber dos Monstros; de Apolo → Primeiros Socorros ou Palco; de Hermes → Espreita; de Hécate → Domínio da Névoa). O Mestre valida.
- **Por nível:** ganhe **+1 Habilidade nova** ao atingir os níveis **5, 10, 15 e 20** — você aprende sobrevivendo às missões.

Um herói típico começa treinado em **3 Habilidades** e chega a **7** no nível 20.

**Dom do deus — escolha 1 Habilidade do seu ancestral:**

| Deus | Escolhe 1 entre | Deus | Escolhe 1 entre |
|---|---|---|---|
| **Zeus** | Imposição · Condução | **Demeter** | Estrada · Primeiros Socorros |
| **Poseidon** | Condução · Estrada | **Hécate** | Domínio da Névoa · Saber dos Monstros |
| **Hades** | Espreita · Saber dos Monstros | **Hipnos** | Domínio da Névoa · Instinto |
| **Atena** | Saber dos Monstros · Ofício | **Íris** | Lábia · Palco |
| **Apolo** | Primeiros Socorros · Palco | **Tique** | Lábia · Reflexos |
| **Ares** | Imposição · Proeza | **Eros** | Lábia · Palco |
| **Afrodite** | Lábia · Palco | **Terminus** | Imposição · Ofício |
| **Hefesto** | Ofício · Proeza | **Belona** | Imposição · Estrada |
| **Hermes** | Espreita · Lábia | | |
| **Dionísio** | Palco · Lábia | | |

Os **romanos** usam o do par grego; **Fortuna** = Tique; **Cupido** = Eros.

#### 2.6.1. Arma Predileta

Semideuses não são proficientes em "tudo" — cada um tem uma **arma-assinatura** (Percy e a espada, Clarisse e a lança, Annabeth e a adaga).

- Na criação, escolha **1 Arma Predileta**. Em ataques com ela, você **soma o BDP no acerto**.
- Com armas que **não domina**, você ataca **sem o BDP** — desajeitado.
- **Deuses marciais expandem isso:** as habilidades **"Perícia com [arma]"** e **"Arma Treinada"** (Zeus/lanças, Apolo/arcos, Hades/espadas, Hefesto/martelos e machados, Poseidon/tridentes e lanças, Ares/arma à escolha, etc.) tornam aquelas armas **proficientes** (BDP no acerto) — além do bônus no dano que já concedem.

### 2.7. Estilos de Combate

A **Arma Predileta** diz *qual arma* você domina; o **Estilo de Combate** diz *como você luta* — a escola marcial que move o seu corpo. Qualquer herói pode treinar um (até o mago sabe se virar com uma adaga numa emergência).

Ter um estilo é **opcional**. Muitos heróis lutam só com a Arma Predileta e as perícias de arma do deus. Um estilo se conquista treinando.

**Como se ganha um estilo:**
- **De origem (background):** se o conceito do personagem já inclui treino marcial (ex-soldado, arqueiro de competição, esgrimista, lutador de rua), ele começa com **1 estilo** no Iniciado — com aval do Mestre.
- **No sangue (afinidade):** o **estilo afim** do seu deus (tabela abaixo) pode ser tomado na criação **sem** background especial — o filho de Apolo já nasce puxando um arco.
- **Treinando:** qualquer outro estilo se aprende com **tempo de treino** no Acampamento ou com um mentor (Livro do Mestre, seção 10). É assim que se ganha um estilo no meio da campanha, ou um segundo.
- **Guerreiros natos:** filhos de **Ares, Marte e Belona** começam com **2 estilos** à escolha — a guerra é o berço deles. Na criação, escolha **um dos dois como o estilo afim** (o que corre no sangue, e acelera a trilha); o outro segue a trilha normal.
- **Não quer? Sem problema.** Dá para atravessar a campanha inteira sem estilo nenhum, lutando com o que o sangue divino deu.

**Regras do estilo:**
- **Não é limitado por deus.** Qualquer herói pode aprender qualquer estilo. A afinidade do seu ancestral **não restringe** — só permite tomá-lo de graça na criação e **acelera** a trilha.
- **Trilha:** o estilo cresce em 3 patamares conforme você sobe de nível (sem gastar slots): **Iniciado** (ao aprender) → **Adepto (nv 7)** → **Mestre (nv 15)**. Sendo o **estilo afim** do seu deus, acelera: Adepto no **nv 5**, Mestre no **nv 13**.
- **Arma coerente.** Cada estilo tem suas **armas** (listadas abaixo). O estilo só funciona quando você empunha uma delas — e sua **Arma Predileta** deve estar entre elas para os dois se reforçarem.
- **Complementar, nunca substituto.** O deus dá o sobrenatural; o estilo, a técnica; a Arma Predileta/Perícia, qual arma soma BDP. Três eixos que se somam.

**Estilo afim por ancestral:**

| Deus | Estilo afim | Deus | Estilo afim |
|---|---|---|---|
| **Zeus/Júpiter** | Hoplita | **Demeter/Ceres** | Dimachaerus |
| **Poseidon/Netuno** | Retiarius | **Hécate** | Veles |
| **Hades/Plutão** | Veles | **Hipnos** | Veles |
| **Atena/Minerva** | Murmillo | **Íris** | Sagittarius |
| **Apolo** | Sagittarius | **Tique/Fortuna** | Veles |
| **Ares/Marte** | *(2 livres; 1 deles é o afim)* | **Eros/Cupido** | Sagittarius |
| **Afrodite/Vênus** | *(sem afinidade)* | **Terminus** | Hoplita |
| **Hefesto/Vulcano** | Secutor | **Belona** | *(2 livres; 1 deles é o afim)* |
| **Hermes/Mercúrio** | Veles | **Dionísio/Baco** | Pancrácio |

> **Afrodite/Vênus não tem estilo afim:** os filhos da deusa do amor costumam resolver as coisas com charme e com a voz (charmspeak). Podem aprender qualquer estilo por background ou treino; só não ganham um de graça na criação.

#### Dimachaerus — Duas Lâminas
*Uma lâmina leve em cada mão, atacando sem parar. As sicas gêmeas de ouro imperial da Meg McCaffrey, guardadas como anéis, são o exemplo mais conhecido.*
**Armas:** duas armas leves (adaga, gládio, espada curta).
- **Iniciado:** atacando com duas armas leves no turno, a penalidade do segundo ataque cai de −2 para **−1**.
- **Adepto:** o segundo ataque não tem penalidade. Se ambos acertam o **mesmo alvo**, +1d6 de dano.
- **Mestre:** 1× por rodada, quando um de seus ataques acerta, desfira um **terceiro corte imediato** contra o mesmo alvo (dano normal).

#### Murmillo — Arma e Escudo
*Escudo numa mão, arma na outra. Você segura a posição e usa o escudo tanto para se proteger quanto para abrir a guarda do inimigo.*
**Armas:** uma arma de uma mão + escudo.
- **Iniciado:** com escudo equipado, ganha **+1 AC adicional** (além do bônus do escudo).
- **Adepto:** **Aparar** (Reflexo): +3 AC contra um ataque; se ele errar por causa disso, contra-ataque imediato (1 ataque).
- **Mestre:** imune a derrubada e empurrão; ataques contra você **nunca têm vantagem** — sua guarda não baixa.

#### Retiarius — Rede e Tridente
*O gladiador da rede e do tridente: primeiro prende o inimigo, depois ataca com calma.*
**Armas:** rede, tridente, lança, chicote, corrente.
- **Iniciado:** rede, chicote e corrente com peso ganham a propriedade **prender** (se ainda não tiverem) e o alvo faz o teste com desvantagem; tridente e lança ganham **+1,5 m de alcance** além do normal.
- **Adepto:** contra alvo **Restrito ou Caído**, seus ataques têm **vantagem** e +1d6.
- **Mestre:** 1× por combate, prende um alvo Grande ou menor **sem teste** por 1 turno — a rede não falha.

#### Hoplita — Lança e Escudo
*A falange grega: segure a linha e ninguém passa.*
**Armas:** lança, lança longa ou tridente + escudo.
- **Iniciado:** com lança ou arma de haste, o seu **Bote** também dispara quando um inimigo **entra** no seu alcance (não só quando sai). Continua sendo 1 Bote por rodada (gasta o Reflexo).
- **Adepto:** se você **não se mover** no turno, +2 AC e seus Botes causam **+1d8**.
- **Mestre:** você pode desferir até **2 Botes por rodada** — o segundo **não gasta Reflexo**; cada um ainda precisa de um gatilho (um inimigo que entra ou sai do seu alcance).

#### Sagittarius — Arco e Pontaria
*Arco ou besta, distância e paciência. Você prefere resolver a luta antes que o inimigo chegue perto.*
**Armas:** arcos (curto, longo, composto) e bestas.
- **Iniciado:** atirar adjacente a um inimigo **não dá desvantagem**; +2 no acerto à queima-roupa (até 3 m).
- **Adepto:** 1× por turno, se você ficou parado, um **tiro mirado** ignora cobertura e causa +1d8.
- **Mestre:** 1× por rodada, ao reduzir um inimigo a 0 PV com um tiro, **recarregue e atire de novo** imediatamente (ataque extra).

#### Veles — Escaramuçador
*Bate e corre. Quando o inimigo vira, você já está em outro lugar.*
**Armas:** armas leves e de arremesso (adaga, machadinha, lança de arremesso, funda).
- **Iniciado:** após atacar, pode **mover-se sem provocar Bote**; armas de arremesso ganham +3 m de alcance.
- **Adepto:** **bate-e-corre** — se você se moveu ao menos 4 m antes de atacar, +1d6.
- **Mestre:** 1× por rodada, ao ser alvo de um ataque corpo a corpo, use o Reflexo para **recuar 3 m e anular o ataque** (esquiva).

#### Pancrácio — Luta Desarmada
*A luta grega sem armas, com socos, chutes e agarrões. Nos Jogos Olímpicos antigos, quase tudo era permitido nela.*
**Armas:** nenhuma — golpes desarmados (punhos, cotovelos, joelhos, agarrões).
- **Iniciado:** seus **golpes desarmados** causam 1d6 (For) e contam como arma; **agarrar** vem com vantagem.
- **Adepto:** ao agarrar, causa 1d6 e o alvo fica **Restrito**; pode arremessar um alvo agarrado 3 m (1d6 + queda).
- **Mestre:** seus golpes desarmados **ferem monstros mitológicos** como uma arma de bronze celestial (o sangue divino faz o papel do metal). 1× por rodada, ao acertar, o alvo testa For (sua **DC marcial**, ver 8.4.2-b) ou fica **Atordoado** por 1 turno (perde o próximo Feito).

#### Secutor — Perseguidor
*Arma pesada e avanço constante, como o gladiador que perseguia o adversário pela arena até encurralá-lo.*
**Armas:** espada de duas mãos, machado de batalha, martelo de guerra, clava, morning star e maça.
- **Iniciado:** com uma arma pesada, **re-role resultados de 1 e 2** no dado de dano (fica com o novo).
- **Adepto:** ao acertar, +1d6 e **empurra 1,5 m**; se o alvo bater em obstáculo, fica **Caído**.
- **Mestre:** 1× por combate, um **golpe devastador** causa dano **máximo automático** (sem rolar). Além disso, sempre que você reduz um inimigo a 0 PV, pode avançar até 3 m e atacar outro (cleave).

#### Pistoleiro — Fogo e Pólvora
*Armas de fogo usadas de perto e em movimento. **Nenhum deus ensina isso**: é coisa do mundo mortal. Por isso o estilo **não tem ancestral afim** e só se ganha por background (ex-policial, atirador esportivo, alguém criado no meio do crime) ou treinando com um mentor mortal.*
**Armas:** armas de fogo (pistola, rifle, espingarda, submetralhadora, fuzil).
- **Iniciado:** recarregar ou sacar uma arma de fogo é **Gesto 1× por turno**; disparar contra um inimigo adjacente **não dá desvantagem**.
- **Adepto:** **saque rápido** — se você se moveu ao menos 3 m no turno, **+1d6** no primeiro tiro; pode empunhar **duas pistolas** e disparar as duas no mesmo turno (a segunda a −2 no acerto).
- **Mestre:** 1× por rodada, gaste o Feito para **descarregar** — dispare até **3 tiros** distribuídos entre alvos à sua escolha dentro do alcance (role o acerto de cada um separadamente; conta como "atacar mais de uma vez", 8.2).

## 3. Os deuses

Esta seção lista os deuses gregos. Os romanos (Júpiter, Netuno, Plutão, Marte, Vênus, Vulcano, Mercúrio, Baco, Ceres, Belona, Juno, Vesta, Diana, Minerva) são tratados em seção separada, pois — embora pareçam versões do mesmo deus — têm características e estilos de filhos distintos no cânone.

Cada ancestral tem:
- **Dado de PV** — qual dado o jogador rola para PV inicial e para subir de nível.
- **Bônus de atributos** — somados aos atributos rolados na criação.
- **Atributo principal de PM** — qual atributo multiplica o nível para gerar PM.
- **Conceito** — domínio temático do deus.

A lista completa de habilidades, magias e truques por deus está no **Livro dos Poderes**.

### 3.1. Olimpianos gregos — Linhagem

| Deus | Dado PV | Bônus de atributos | PM | Conceito |
|---|---|---|---|---|
| **Zeus** | 3d8 | +1 Car, +1 Des, +1 Int, +1 For | Car × nível | Rei dos deuses, céus, raios, tempestade |
| **Poseidon** | 3d8 | +2 For, +1 Des | For × nível | Mares, terremotos, cavalos |
| **Hades** | 3d8 | +2 Des, +1 Int, −1 Car | Int × nível | Mundo inferior, mortos, sombras |
| **Atena** | 4d6 | +3 Int, +1 Des | Int × nível | Sabedoria, estratégia, tecelagem — filhos do pensamento |
| **Apolo** | 2d8 | +2 Des, +1 Int, +1 Car | Car × nível | Sol, música, cura, profecia, arco |
| **Ares** | 4d8 | +3 For, +1 Des, −2 Car | Ímpeto (For) | Guerra bruta, fúria, violência. **Não usa PM.** |
| **Afrodite** | 3d6 | +3 Car | Car × nível | Amor, beleza, charme, sedução |
| **Hefesto** | 3d6 | +2 Int, +1 For | Int × nível | Forja, fogo controlado, invenção, máquinas |
| **Hermes** | 2d8 | +3 Des, +1 Int | Des × nível | Mensageiro, viagem, comércio, ladroagem |
| **Dionísio** | 3d6 | +2 Car, +1 Int | Car × nível | Vinho, festa, loucura, teatro |
| **Demeter** | 3d6 | +2 Int, +1 Des | Int × nível | Colheita, plantas, fertilidade, ciclos |

> **Zeus, Poseidon e Hades** (os Três Grandes) são **origens raras** — ver 4.1.

### 3.2. Olimpianas gregas — Bênção (não dão linhagem)

| Deusa | Bênção | Pacote (resumo) | Termo |
|---|---|---|---|
| **Hera** | Marca da Rainha | +5 em testes de Carisma contra outros semideuses; vantagem em testes de liderança e diplomacia; Zeus nutre antipatia automática contra o abençoado | Servir um desígnio de Hera (revelado pela deusa aos poucos) |
| **Hestia** | Chama do Lar | Cura passiva 1d4 PV/turno perto de fogo controlado; resistência a fogo (metade do dano); pode invocar uma chama-guia que mostra caminho seguro | Nunca iniciar combate — só defender, contra-atacar ou proteger |
| **Ártemis** | Caçadora — ver seção 3.3 | Pacote especial de filiação | Voto de celibato eterno e serviço a Ártemis |

#### 3.2.1. Formato da ficha de Bênção

Cada Bênção (no Livro dos Poderes) segue o mesmo formato de 5 seções:

1. **Pré-requisitos** — quem pode receber (gênero, ancestralidade prévia, etc.)
2. **Termo** — o que o abençoado deve cumprir para manter a Bênção
3. **Pacote** — as habilidades concedidas (passivas, ativas, magias)
4. **Custos permanentes** — restrições mecânicas (ex.: Caçadora não ganha atributo por nível)
5. **Quebra** — o que acontece se o Termo for violado

**Tipos de progressão da Bênção:**
- **Pacote fixo** (Hera, Hestia, Minerva): toda a Bênção vem de uma vez ao ser concedida. Não escala com o nível.
- **Pacote híbrido** (Caçadoras de Ártemis): pacote básico inicial + 1-2 evoluções desbloqueadas em níveis-chave (ex.: nv 10, nv 15).

### 3.3. Caçadoras de Ártemis (caso especial de Bênção)

A Bênção de Ártemis funciona diferente das outras: é uma **filiação a um grupo** (as Caçadoras), não uma marca individual. Por isso recebe regras próprias.

**Quem pode ser Caçadora:**
- Personagens femininas, incluindo mulheres trans.
- Pode ser **mortal** ou **semideus de qualquer ancestralidade** (exemplo canônico: Tália, filha de Zeus que vira Caçadora).
- A entrada acontece **durante a campanha**, por decisão narrativa (encontro com Ártemis ou outra Caçadora). Não é escolha na criação de ficha.

**Voto:**
- Celibato eterno (romance ou sexo quebra o voto).
- Serviço a Ártemis (não pode contrariar a deusa em escolhas grandes).

**Pacote (recebido ao virar Caçadora):**
- **Não envelhece.** Em campanhas longas, isso pesa. Ainda morre por combate, veneno ou magia direta.
- **Arco prateado:** arma mítica, +1d8 de dano contra criaturas das trevas e mortos-vivos.
- **+3 Des, +2 Int** (acima do limite normal de criação).
- **Três magias específicas** de Ártemis (rastreio infalível em luar, flecha guiada, comunhão com fauna selvagem). Detalhes no Livro dos Poderes.

**Custo permanente da Caçadora:**
- Não ganha mais **bônus de atributo por subir de nível** (o pacote da deusa congela a progressão de atributos).
- Não progride mais nas magias do ancestral original — mantém as que já tinha, mas para de adquirir novas dessa linhagem.

**Quebra do voto:**
- No instante em que o voto é quebrado, todo o pacote some.
- Semideus volta a ser semideus normal (mantém ancestralidade, nível, PV, habilidades de linhagem).
- Mortal volta a ser mortal comum (perde tudo o que era da Bênção).

### 3.4. Romanos
Os romanos seguem a mesma estrutura dos gregos, com variações narrativas leves em cada par. Para a tabela completa de ancestrais romanos com linhagem e suas Bênçãos (Júpiter, Netuno, Plutão, Marte, Vênus, Vulcano, Mercúrio, Baco, Ceres, Belona + Juno, Vesta, Minerva, Diana=Caçadoras), consulte a **Parte III** do Livro dos Poderes.

## 4. Origens raras

Algumas linhagens existem, mas **quase nunca** aparecem — e jogar com uma delas pesa. Nenhuma é escolha comum de criação: todas passam pelo Mestre.

### 4.1. Filhos dos Três Grandes

**Zeus/Júpiter, Poseidon/Netuno e Hades/Plutão.** São os três filhos de Cronos que derrubaram o pai e dividiram o mundo entre si: Zeus ficou com o céu, Poseidon com o mar e Hades com o Mundo Inferior. Por isso são chamados de Três Grandes, e os filhos deles nascem mais fortes que os outros semideuses, com mais vida, mais atributos e poderes sobre o próprio ambiente. Depois da Segunda Guerra Mundial, os três juraram no Estige não ter mais filhos semideuses. O juramento já foi quebrado, e cada filho que nasce chama atenção, inclusive de quem o quer morto.
- **Como surge:** com aval do Mestre, ou pela **rolagem dos Três Grandes** (abaixo). No máximo **1 por grupo**, salvo campanha construída em torno disso.
- **Rolagem dos Três Grandes:** antes de escolher o ancestral, o jogador pode rolar **1d100**. Com **01 a 03**, o herói é filho de um dos Três Grandes; role **1d6**: 1–2 Zeus/Júpiter, 3–4 Poseidon/Netuno, 5–6 Hades/Plutão (grego ou romano conforme o acampamento). Só se rola **1 vez por personagem**, e não se rola se o grupo já tiver um filho dos Três Grandes. É separada das rolagens de Filho do Fogo e de Sangue Plural. Quem rola aceita o resultado: se tirar, não pode recusar; se não tirar, não pede ao Mestre depois. O Mestre pode proibir a rolagem na campanha dele.
- **Faro de Poder:** monstros sentem o herói de longe. Em encontros aleatórios e emboscadas, o Mestre pode somar **1 monstro do Tier** ao grupo inimigo.
- **Olhos do Olimpo:** deuses, Titãs e Gigantes sabem que o herói existe. O Mestre deve usar isso na trama (profecias, convites, ameaças).

### 4.2. Filho do Fogo (Hefesto/Vulcano)

Um filho de Hefesto que **nasce com o fogo no corpo** surge uma vez em séculos — e o último costuma ter causado uma tragédia que o chalé não esqueceu (no cânone, Leo Valdez).
- **Só por concessão do Mestre**, ou tirando **1 no 1d100** ao criar um filho de Hefesto/Vulcano (rolagem separada da de Sangue Plural).
- **Benefício:** **imune a fogo** (inclusive mágico e fogo grego) desde o nível 1, e ganha de graça a Escolha **Pirocinese** (Livro dos Poderes, Hefesto).
- **Peso:** desvantagem em testes de Carisma com outros filhos de Hefesto/Vulcano até provar que é de confiança (o medo do chalé), e o fogo escapa sob emoção forte: em cenas de pânico, o Mestre pode pedir Int DC 14 — na falha, algo perto pega fogo.

### 4.3. Sangue Plural

> Um semideus com **mais de um ancestral divino**.
>
> Acontece uma vez em séculos (referência: Frank Zhang, filho de Marte e descendente distante de Poseidon pela linhagem de Periclímeno, *O Filho de Netuno*). Ninguém escolhe ter Sangue Plural: costuma ser um sinal das Moiras, e quase sempre vem acompanhado de uma morte anunciada.

#### 4.3.1. Como surge

Existem duas formas (e **só** duas) de um personagem ter Sangue Plural:

1. **Rolagem na criação:** Role **1d100**. Se o resultado for **1**, o personagem tem Sangue Plural.
   - Probabilidade real: 1%. Em uma mesa de 4 jogadores, há ~4% de chance de qualquer um tirar.
   - O jogador rola **antes** de definir o ancestral divino principal.
2. **Concessão narrativa do Mestre:** O Mestre pode declarar que um personagem específico tem Sangue Plural se a campanha pede (profecia, escolha das Moiras, plot principal). Nesse caso, não há rolagem.

> **Nenhum jogador pode pedir para "ter" Sangue Plural na criação fora dessas duas vias.**

#### 4.3.2. Escolha do segundo ancestral

Quando o Sangue Plural é confirmado:

- **O jogador escolhe livremente o segundo ancestral divino**, dentro da lista de deuses disponíveis.
- Não há restrição de panteão — pode ser uma mistura grega/romana, ou dois deuses que se odeiam (o que cria drama natural).
- O Mestre tem direito de veto narrativo (por exemplo, Hera não dá filhos, então não pode ser escolhida como segundo ancestral também — só faria sentido como exceção da exceção).

#### 4.3.3. Benefícios do Sangue Plural

> O personagem com Sangue Plural **recebe a herança completa dos dois ancestrais**.

- **Pontos de Vida:** iniciais = 10 + dado do ancestral A + dado do ancestral B; a cada nível, ganha a metade dos dados **de cada** ancestral (2.4).
- **Bônus de atributos:** Soma os bônus dos dois ancestrais (se o mesmo atributo aparecer em ambos, soma).
- **Pontos de Magia e Ímpeto:** PM = (atributo principal de A + atributo principal de B) × nível. Se um dos ancestrais é guerreiro (Ares/Marte/Belona), o herói tem **PM pelo outro lado e Ímpeto pelo lado guerreiro**, em reservas separadas; cada poder gasta o recurso do seu deus.
  - **Exemplo.** Pega o Rafa: filho de Poseidon (For) com For 14 e neto de Marte, no nível 5. Ele tem **PM = 14 × 5 = 70** pelo lado do mar e **Ímpeto = (2 + 1) × 5 = 15** pelo lado da guerra — duas reservas, cada uma para os poderes do seu deus. Agora a Bia, raríssima, filha de Hécate (Int) e Apolo (Car): com Int 16 e Car 14, no nível 5, o PM dela é (16 + 14) × 5 = **150**. Quando os dois lados são mágicos, o Sangue Plural vira um motor de PM — e um alvo gigante nas costas.
- **Heranças e escolhas:** Recebe normalmente as do deus A **E** as do deus B nos níveis indicados pela tabela de progressão. Em cada nível com herança/escolha marcada na tabela, ganha **uma de cada ancestral**.
- **Magias e truques:** Mesma regra — escolhe entre as opções de ambos os ancestrais nos níveis previstos.
- **Resistência Forte e Dom do deus:** recebe os **dois** — a resistência forte de cada ancestral (se forem o mesmo atributo, não acumula; é só treino) e **1 Dom de Habilidade de cada deus** (um de cada lista). A **Arma Predileta** continua sendo uma só (é do herói, não do deus).

> **Em compensação ao poder dobrado, o Fardo abaixo é obrigatório e permanente.**

#### 4.3.4. O Fardo

Todo personagem de Sangue Plural carrega um **Fardo** — uma fraqueza concreta, atrelada ao corpo, à alma ou ao destino. Sem o Fardo, os dois sangues consumiriam o corpo do herói (ele simplesmente não suportaria).

**O Fardo é rolado, não escolhido.** Logo após confirmar o Sangue Plural, role **1d10** na tabela abaixo:

| 1d10 | Fardo |
|---|---|
| 1 | **Vela de Vida.** Sua vida está atada a um pequeno objeto frágil — uma tora, uma pena, uma flor, uma corda. O objeto é escolhido em conjunto pelo Mestre e jogador no momento. Se ele for destruído (queimar, partir, dissolver), o herói **morre imediatamente**. Pode ser carregado, escondido, protegido — mas nunca está totalmente seguro. (Referência: Frank Zhang.) |
| 2 | **Sangue Vazante.** O corpo do herói não suporta plenamente os dois sangues. Se não dormir **8 horas seguidas** numa noite, ganha **1 nível de exaustão** (6.5.1) que só sai com uma noite completa de sono — o descanso longo comum não o remove. |
| 3 | **Olhos do Mundo.** Os monstros sentem o sangue duplo. **Monstros sentem o herói de longe** (o Mestre pode somar 1 monstro do Tier a encontros aleatórios), e qualquer teste para se esconder de criaturas mitológicas tem desvantagem. |
| 4 | **Cisma Divino.** Os dois ancestrais não gostam um do outro. Sempre que o herói usa uma magia ou habilidade ligada a um lado, **perde 1d4 PM extra** como "tributo" ao outro lado, mesmo que o tributo o deixe abaixo de zero (nesse caso vira PV). |
| 5 | **Profecia Pesada.** Uma profecia específica nomeia o herói. Ele **não pode recusar o chamado dela** sem perder **50% do salto** do nível atual para o próximo (5.1) (a profecia é definida pelo Mestre na hora ou em sessão zero). |
| 6 | **Tabu.** Algo trivial — água salgada, ferro frio, luz solar direta, um tipo de comida, uma cor — causa **1d6 de dano por turno de exposição** e desvantagem em todos os testes enquanto exposto. Mestre e jogador escolhem juntos. O tabu é conhecido pelo herói desde criança. |
| 7 | **Atenção dos Maiores.** Um deus rival, titã ou gigante marca o herói como ameaça pessoal. **Encontros aleatórios sobem 1 faixa de dificuldade** (fácil → padrão → difícil → mortal; Livro do Mestre 2.4), e em momentos-chave da campanha esse antagonista intervém diretamente. |
| 8 | **Quebra Mental.** Em estresse alto (combate, prisão, perda de aliado), role 1d20 + mod de Int contra DC 14. Se falhar, fica **Atordoado** por 1 turno (perde o próximo Feito), confuso entre os dois sangues. |
| 9 | **Vínculo Mortal.** O herói está espiritualmente atado a outro semideus (NPC ou outro PJ, definido na criação). **Se um morre, o outro perde permanentemente metade de seus atributos** (arredondado para baixo). |
| 10 | **Fardo Personalizado.** Mestre e jogador criam um Fardo único, à altura do personagem. Deve ser mecanicamente comparável aos fardos 1–9 acima (uma fraqueza permanente com consequência clara). |

#### 4.3.5. Sangue Plural em jogo — observações

- **O Fardo é permanente.** Ele não pode ser curado, removido por magia ou ignorado pelo Mestre. Faz parte do personagem como atributos fazem.
- **A morte por Fardo é uma morte real.** Se a Vela de Vida queimar, não há ressuscitar — o herói morreu.
- **Os bônus duplos são contínuos.** O personagem mantém todas as vantagens de Sangue Plural mesmo se o Fardo já estiver "ativo" em jogo (a Vela de Vida não impede o uso de habilidades, só vira a espada de Dâmocles).

## 5. Progressão (subida de nível)

### 5.1. XP

XP necessário acumulado para atingir o nível:

| Nível | XP acumulado |
|---|---|
| 1 | 0 |
| 2 | 180 |
| 3 | 540 |
| 4 | 1.080 |
| 5 | 1.800 |
| 6 | 2.700 |
| 7 | 3.780 |
| 8 | 5.040 |
| 9 | 6.480 |
| 10 | 8.100 |
| 11 | 9.900 |
| 12 | 11.880 |
| 13 | 14.040 |
| 14 | 16.380 |
| 15 | 18.900 |
| 16 | 21.600 |
| 17 | 24.480 |
| 18 | 27.540 |
| 19 | 30.780 |
| 20 | 36.000 |

Fórmula: XP acumulado para nível N = **180 × N × (N − 1) ÷ 2** (com bônus no nível 20).

#### 5.1.1. As duas fontes de XP

O personagem ganha XP de dois lados, que **somam no mesmo total**:

**XP de Batalha — o tempero das missões.** Cada monstro **superado** rende o XP da ficha dele (Livro do Mestre, Bestiário) **a cada herói** que participou do encontro — o XP não é dividido. Não precisa matar: enganar a Esfinge, fugir com astúcia de um drakon ou domar um inimigo contam igual. Como esses números são pequenos e fixos, o XP de Batalha **domina a progressão nos primeiros níveis** e vira complemento mais tarde — é o que faz o herói subir "apanhando e sobrevivendo".

**Solução à sua imagem.** Contornar uma ameaça sem derrubá-la rende, por padrão, **metade** do XP de Batalha. **Mas** se a saída veio de uma solução **alinhada ao domínio de um dos heróis**, o grupo ganha o **XP total**: a Esfinge enganada por um filho de Atena, o guarda seduzido por um de Afrodite, o monstro adormecido por um de Hipnos, a fera enrolada na Névoa por um de Hécate. Resolver "à moda do seu deus" vale tanto quanto vencer na porrada — assim **cada linhagem tem seu caminho para o XP cheio**: os guerreiros lutando, os astutos usando a cabeça. (O Mestre valida que a solução realmente usou o domínio, e não foi só sair correndo.)

**XP de Jornada — o peso da profecia.** Concedido em **marcos da história**, calculado como **porcentagem do salto** do seu nível atual para o próximo (a diferença de XP entre eles — assim nunca fica defasado conforme você sobe):

| Marco | XP de Jornada |
|---|---|
| Pista da profecia decifrada · perigo não-combate vencido · cena-chave de interpretação | **10%** do salto p/ o próximo nível |
| Etapa da profecia cumprida · missão concluída · aliado importante conquistado | **30%** |
| Clímax de arco · profecia central cumprida | **50% a 100%** (o avanço dramático do fim do arco) |

> **Exemplo.** A Mia está no nível 4 (o salto para o 5 é de **720 XP**). O grupo cumpre uma etapa da profecia (**30% = 216 XP**) e, no caminho, derruba três dracaenae (**~90 XP de Batalha**). Só nessa sessão somou 306 — quase metade de um nível. Entre uma etapa e outra, é a batalha que mantém a barra subindo.

**Ritmo alvo:** cerca de **1 nível a cada 2-3 sessões**. O Mestre pode acelerar (XP de Jornada × ~1,5, "rápido como os livros") ou desacelerar (metade, campanha épica longa) sem mexer na tabela. O XP é distribuído **ao grupo todo por igual** — heróis sobem juntos, como no cânone.

### 5.2. Tabela mestre de progressão

| Nível | BDP | Herança | Escolha | Magia | Truque | Outros ganhos |
|---|---|---|---|---|---|---|
| 1 | +2 | 1 | 1 | – | os 3 de nv 1 | – |
| 2 | +2 | – | – | 1 | – | – |
| 3 | +2 | 1 | 1 | – | – | – |
| 4 | +2 | – | – | 1 | – | – |
| 5 | +3 | 1 | – | – | – | +1 em 1 atributo · +1 Habilidade |
| 6 | +3 | – | – | 1 | – | – |
| 7 | +3 | 1 | 1 | – | – | – |
| 8 | +3 | – | – | – | – | **Aprimoramento** |
| 9 | +4 | – | – | – | – | – |
| 10 | +4 | 1 | 1 | – | – | +1 em 1 atributo · +1 Habilidade |
| 11 | +4 | – | – | 1 | – | – |
| 12 | +4 | – | – | – | – | **Aprimoramento** |
| 13 | +5 | 1 | – | – | – | – |
| 14 | +5 | – | – | **flex** | – | – |
| 15 | +5 | – | 1 | – | – | +1 em 1 atributo · +1 Habilidade |
| 16 | +5 | – | – | 1 | – | – |
| 17 | +6 | – | – | – | – | – |
| 18 | +6 | – | – | **flex** | – | – |
| 19 | +6 | – | – | – | – | **Aprimoramento** |
| 20 | +6 | 1 | 1 | 1 | o de nv 20 | +1 em todos · +1 Habilidade |

**Observações:**
- **Herança automática:** as heranças são fixas — recebidas na ordem definida pelo deus. O jogador não escolhe quais pegar.
- **Escolha:** o jogador escolhe entre as escolhas do seu deus, respeitando o nível mínimo de cada uma.
- **Magia:** mesma regra de escolha entre as opções do deus, com nível mínimo do catálogo. **Rituais** não entram nessa conta — você os conhece de graça (7.9).
- **Truque:** no nível 1 você ganha **os três truques de nível 1** do seu deus; no nível 20, o truque de nível 20. Truques são sabor e não custam escolha.
- **BDP** sobe a cada 4 níveis: +2 (nv 1-4), +3 (5-8), +4 (9-12), +5 (13-16), +6 (17-20).
- **Habilidade:** +1 Habilidade treinada nos níveis 5, 10, 15 e 20 (2.6).
- **Estilo de Combate:** quem tem um estilo chega a **Adepto no nv 7** e **Mestre no nv 15** (estilo afim do seu deus: nv 5 e nv 13) — 2.7.
- **Aprimoramento** e **flex:** ver 5.3.
- **A cada nível**, o personagem também ganha metade dos dados de PV do ancestral (ver regra detalhada em 2.4).

### 5.3. Escolhas livres: Aprimoramento e flex

Alguns níveis não dão um ganho fixo, e sim uma escolha sua, sempre do mesmo cardápio:

- **Aprimoramento (níveis 8, 12 e 19):** escolha 1 opção do cardápio.
- **Flex (níveis 14 e 18):** pegue uma **magia nova** como de costume **ou** troque-a por 1 opção do cardápio.

**Cardápio:**
- **+1 Escolha extra** (do menu do seu deus, respeitando o nível mínimo)
- **+1 Habilidade treinada** (2.6)
- **+1 ponto permanente em 1 atributo** (respeitando o teto absoluto de 26)
- **Um Estilo de Combate novo** no patamar Iniciado (2.7), sem precisar de treinador — ou, se ainda não tem nenhum, o estilo afim do seu deus
- **O Vínculo do seu deus**, se a ficha dele tiver um (Livro dos Poderes — ex.: o Karpos Leal de Deméter/Ceres). Só pode ser pego uma vez; o Mestre ajuda a trazer o vínculo para a história.

Pode repetir a mesma opção em níveis diferentes. Decida na hora em que atinge o nível.

**Quantas magias o herói acaba tendo:** de **6** (trocando nos dois flex) a **8** (pegando magia nos dois) — mais todos os **rituais** do deus (7.9), que não contam no limite.

## 6. Sistema de testes

### 6.1. Resolução padrão

Todo teste segue o mesmo modelo:

> **d20 + modificador de atributo + BDP (se aplicável)** vs. **DC** (Dificuldade da Categoria)

O **BDP só entra em três situações:**
1. **Ataques com uma arma que você domina** — sua Arma Predileta ou armas tornadas proficientes pelo deus (ver 2.6.1). Com armas que não domina, ataca **sem BDP**.
2. **Testes de uma Habilidade em que você é treinado** (ver 2.6).
3. **Resistência forte:** cada ancestral divino tem **um atributo de resistência forte** (indicado na ficha do deus, no Livro dos Poderes). Testes de resistência feitos com esse atributo somam o BDP.

Em qualquer outro teste (inclusive resistências com os outros atributos), soma apenas o modificador de atributo.

### 6.2. Dificuldades nomeadas (DC)

| DC | Categoria | Exemplo |
|---|---|---|
| 10 | Fácil | escalar uma cerca |
| 14 | Médio | persuadir um sátiro a ajudar |
| 18 | Difícil | decifrar uma profecia de Delfos |
| 22 | Lendário | resistir ao charme direto de Afrodite |

### 6.2.1. Vantagem e Desvantagem

Algumas habilidades, magias e condições concedem **vantagem** ou impõem **desvantagem** em testes.

- **Vantagem:** rola 2d20 e fica com o maior resultado.
- **Desvantagem:** rola 2d20 e fica com o menor resultado.
- **Múltiplas fontes não somam.** Basta 1 fonte para ter vantagem (ou desvantagem) — fontes adicionais são ignoradas.
- **Se você tem vantagem E desvantagem simultaneamente, elas se cancelam.** Rola 1d20 normal, sem mudança.

### 6.3. Ataques

> **d20 + modificador do atributo da arma + BDP** vs. **AC do alvo**

- O atributo vem da tabela da arma (8.4): corpo a corpo usa **Força**; armas **finesse** usam For ou Des; arcos, bestas e armas de fogo usam **Destreza**; armas de **arremesso** usam **Força** (ou Des, se forem finesse).
- O **BDP só entra se você domina a arma** (Arma Predileta ou proficiência concedida pelo deus — ver 2.6.1). Com armas que não domina, ataque **sem BDP**.
- **Dano** = dado da arma + modificador do atributo da arma (mais bônus específicos).

#### 6.3.1. Situações de ataque

- **Monstros** não somam BDP nem mod: usam o **bônus de ataque e de resistência do Tier** (Livro do Mestre 2.2).
- **Tiro adjacente:** atacar à distância estando adjacente a um inimigo consciente dá **desvantagem**.
- **Alcance longo:** dá para atirar até o **dobro** do alcance da arma, com **desvantagem**.
- **Cobertura:** alvo com metade do corpo atrás de um obstáculo tem **+2 AC**; com três quartos, **+5 AC**; com cobertura total, não pode ser alvo direto.
- **Flanquear:** se você e um aliado estão **em lados opostos** de um inimigo, ambos adjacentes a ele, cada um ganha **+2 no acerto corpo a corpo** contra ele.
- **Duas armas:** com uma **arma leve em cada mão**, quando você ataca com uma delas no seu Feito, pode fazer **1 ataque com a outra**, a **−2 no acerto** e sem somar o modificador de atributo no dano. Conta como "atacar mais de uma vez por turno" (8.2). O estilo Dimachaerus melhora isso.
- **Desarmado:** soco, chute ou cotovelada causa **1 + mdf** de dano (o Pancrácio melhora isso).
- **Agarrar:** gaste o Feito e teste **For** (+BDP se treinado em Proeza) contra **For ou Des do alvo** (o alvo escolhe; +BDP se treinado em Proeza ou Reflexos; monstros somam o bônus de resistência do Tier). No sucesso, o alvo fica **Restrito** enquanto você o segurar, e uma das suas mãos fica ocupada. Para escapar, o alvo gasta um Feito e repete a disputa. Só dá para agarrar criaturas de até uma categoria de tamanho acima da sua.
- **Requisito de Força:** atacar com uma arma sem ter a For exigida dá **desvantagem**; vestir armadura sem a For exigida custa **−3 m** de movimento.

### 6.4. Acerto e erro crítico

- **20 natural no d20 (acerto crítico):** o dano da rolagem é **dobrado** (rola todos os dados de dano duas vezes e soma os dois resultados). **Além disso**, o atacante pode rolar na Tabela de Acertos Críticos (1d20) para um efeito tático extra (Livro do Mestre, seção 6.2) — ou o Mestre pode trocar o dano dobrado por uma consequência narrativa equivalente (ex.: uma avaria de armadura, 8.5.7).
- **1 natural no d20 (erro crítico):** o atacante rola **1d100** na Tabela de Erros Críticos (Livro do Mestre, seção 6) e sofre a consequência.

### 6.5. Condições

Várias habilidades, magias, monstros e resultados de crítico aplicam **condições** — estados temporários que mudam o que o personagem pode fazer. Esta é a referência central: quando um efeito disser apenas "fica **abalado**" ou "fica **restrito**", use a definição daqui.

> **Regra de ouro:** se o efeito que aplica a condição trouxer um **número próprio** (ex.: "−3 no acerto", "1d6 dano/turno"), esse número **prevalece** sobre o padrão abaixo. A duração também vem sempre do efeito que aplicou a condição.

| Condição | Efeito | Observação |
|---|---|---|
| **Abalado** | Desvantagem em jogadas de ataque. | A forma "branda" de medo. |
| **Amedrontado** | Desvantagem em ataques **e** testes enquanto puder ver/sentir a fonte; não pode se aproximar voluntariamente dela. | — |
| **Atordoado** | Perde o próximo **Feito** (mantém Deslocamento e Reflexo, salvo indicação). | — |
| **Caído (no chão)** | Ataques corpo a corpo **contra** ele têm vantagem; ataques à distância contra ele, desvantagem. Os **próprios** ataques têm desvantagem. Levantar custa metade do Deslocamento do turno. | "Prostrado". |
| **Cego** | Desvantagem nos próprios ataques; ataques contra ele com vantagem. Falha automática em testes que dependam de visão. | — |
| **Surdo** | Falha automática em testes que dependam de audição. | — |
| **Encantado** | Não pode atacar nem prejudicar a fonte. A fonte tem vantagem em testes sociais contra ele. | Charme, beleza. |
| **Fascinado** | Como Encantado, e além disso perde o Feito, o Deslocamento e o Reflexo, olhando para a fonte. Acaba se ele sofrer dano ou se um aliado adjacente gastar 1 Feito para sacudi-lo. | Sereias, êxtase, transe. |
| **Confuso** | No início de cada turno dele, role 1d6: **1–2**, usa o Feito para atacar a criatura mais próxima (aliada ou inimiga); **3–4**, gasta o Deslocamento andando numa direção aleatória e não usa o Feito; **5–6**, age normalmente. Não pode usar Reflexo. | Loucura báquica, ilusões. |
| **Restrito (preso)** | Não pode se mover; desvantagem em ataques e em testes de Destreza; ataques contra ele têm vantagem. Escapa gastando **1 Feito** (com o teste que o efeito indicar; se não indicar, For ou Des contra a DC de quem prendeu). | Vinhas, teias, redes, correntes. |
| **Paralisado** | Não age nem se move; não tem Reflexo. Ataques contra ele têm vantagem e são **crítico automático** se o atacante estiver a 1,5 m. Falha automática em testes de Força e Destreza. | — |
| **Inconsciente** | Como **Paralisado** + Caído no chão + não percebe nada ao redor. | Sono, nocaute, 0 PV estabilizado. |
| **Envenenado** | Desvantagem em ataques e testes; sofre o dano por turno indicado pela fonte. | — |
| **Sangrando** | Perde PV por turno conforme o efeito. Estanca com **1 Feito + Primeiros Socorros (Int) DC 12**, ou com qualquer cura. | Hemorragia, penas de Estinfália. |
| **Invisível** | Não pode ser visto a olho nu. Seus ataques têm vantagem; ataques contra você têm desvantagem (e o atacante precisa adivinhar onde você está). Efeitos que exigem ver o alvo não o atingem. | Boné de Atena, sombras de Hades. |
| **Vulnerável** | O próximo ataque que o acertar é **crítico automático**; depois a condição some. | Voltagem Amorosa, Reino dos Sonhos. |
| **Imobilizado** | Não pode se mover (Deslocamento 0), mas age e ataca normalmente. | Decretos de Terminus. |
| **Petrificado** | Vira pedra: como **Paralisado**, mas sofre só metade de qualquer dano e não respira nem envelhece. | Olhar da Medusa. |

#### 6.5.1. Exaustão

A **Exaustão** é cumulativa, em **5 níveis**. Os efeitos se somam: quem está no nível 3 sofre também o do 1 e do 2.

| Nível | Efeito (acumula com os anteriores) |
|---|---|
| 1 | Desvantagem em testes de Habilidade |
| 2 | Movimento reduzido à metade |
| 3 | Desvantagem em jogadas de ataque e testes de resistência |
| 4 | PV máximo reduzido à metade |
| 5 | Inconsciente (cai) |

- **Um descanso longo remove 1 nível de exaustão** (mais, se houver comida, água e cura adequadas — Mestre arbitra).
- **Néctar e ambrosia** removem exaustão leve: até o **nível 2** (ver 9.2). Do nível 3 em diante, só descanso.

---

## 7. Magia — regras gerais

### 7.1. Tempo de jogo

- **1 rodada** = todos os participantes agem 1× = **6 segundos** de jogo. O **turno** é a vez de cada um dentro da rodada.
- **Durações "por N turnos" contam rodadas:** o efeito começa no turno de quem o criou e termina **no início do turno dessa pessoa, N rodadas depois**. "Por 1 turno" = até o início do próximo turno de quem criou o efeito. Assim, **5 turnos** = 30 s e **10 turnos** = 1 minuto.
- Magias com duração "1h" valem 1 hora de jogo (600 rodadas).
- **"1× por encontro" e "1× por combate" significam o mesmo:** uma vez por cena de combate, até ela acabar.

### 7.2. Concentração

Algumas magias requerem **concentração** para manter o efeito ativo. Essas magias são marcadas com `[C]` na tabela de magias do deus.

- Um personagem pode manter **apenas 1 magia de concentração ativa por vez**.
- Lançar uma nova magia `[C]` enquanto outra está ativa **dispensa a anterior** automaticamente.
- Sofrer dano enquanto concentra: testa Int (apenas mdi, sem BDP — ver regra geral 6.1) contra DC igual a 10 ou metade do dano recebido (o maior). Falhar perde a concentração.
- Ficar inconsciente, dormir ou morrer **quebra concentração imediatamente**.

### 7.3. Magias instantâneas, passivas e ativadas

- **Instantâneas:** efeito acontece e termina (cura, dano direto, golpe encantado). **Não ocupam slot de concentração.**
- **Passivas:** efeito permanente ou semi-permanente sem ação necessária (item criado, marca, item encantado). **Não ocupam slot de concentração** a não ser que digam o contrário.
- **De concentração `[C]`:** marcadas explicitamente. Ocupam o único slot disponível.

> Toque Ardente, Manto Perolado, Égide Maior e Charme são exemplos típicos de magias `[C]`.
> Cura Crítica, Imposição de Mãos e Beijo que Cura são instantâneas — não conflitam.

### 7.4. Sobreposição e empilhamento

- **Bônus do mesmo tipo não empilham** — vale o maior. Os tipos são: **armadura**, **escudo**, **magia** (inclui heranças, escolhas, manifestações e Bênçãos), **item mágico**, **estilo**, **Rompante** e **circunstância** (cobertura, flanquear, formação).
- **Bônus de tipos diferentes empilham.** "+5 AC de armadura" + "+3 AC de magia" + "+1 AC de estilo" somam. Ex.: Manto Perolado e Égide Menor são ambos de magia — vale só o maior.
- **Dano adicional empilha** (1d6 fogo + 2d4 cortante somam normalmente).

### 7.5. Falhas de magia

Vale só para o **d20 do próprio conjurador**: quando um **ataque mágico** (7.8) sai **1 natural**, a magia falha, o PM é gasto **e** o conjurador sofre metade do dano (ou o efeito, por metade da duração) que mandaria no alvo.
- O 1 natural de um **alvo** num teste de resistência é só uma falha comum dele — a magia não volta para o conjurador.
- Magias sem rolagem do conjurador (curas, buffs, magias de resistência) nunca falham assim.

### 7.6. Invocações e criaturas convocadas

Várias magias invocam criaturas (zumbi, hipocampo, Karpoi, espírito da tempestade, autômato, etc.). Regras gerais:

**Stats da criatura invocada:**
- Se a criatura é **nomeada no bestiário** (Cão Infernal, Karpoi, Leviatã, Hipocampo, etc.), usa os stats do bestiário (Livro do Mestre).
- Se é uma criatura **genérica** (zumbi guerreiro, fantasma menor, espírito), usa os **stats padrão de invocação**:
  - **PV:** nível do invocador × 5
  - **AC:** 12
  - **Ataque:** d20 + mod do atributo de PM do invocador + BDP do invocador
  - **Dano por ataque:** 1d8 + mod do atributo de PM do invocador
  - **Deslocamento:** 9 m (voa ou nada se a criatura fizer sentido)
  - **Atributos:** todos 10 (+0), exceto o ligado ao deus, que é 16 (+3); resiste com d20 + mod
  - **Invocação maior** (espíritos, avatares e feras de magias de nível 13+, quando a ficha disser): PV = nível × 10 e **2 ataques por turno**
- A magia específica pode subir ou baixar esses números (Ex.: o Leviatã Menor é invocação maior com 4d8 de dano por ataque — isso sobrescreve o padrão).

**Iniciativa e turno:**
- A criatura **age imediatamente após o turno do invocador** (na mesma rodada).
- Não rola iniciativa separada.
- A criatura tem **o próprio Feito e o próprio Deslocamento**; o invocador não ganha um Feito a mais por isso.

**Inteligência:**
- O invocador dá **ordens simples** ("ataque aquele inimigo", "defenda fulano", "explore aquela área"). A criatura cumpre o melhor que pode.
- Não há controle direto/microgerenciamento. A criatura age conforme sua natureza dentro da ordem.
- Mudar de ordem **custa 1 Feito** do invocador no turno dele.

**Duração:**
- **Padrão:** duração fixa, conforme a magia.
- **Criaturas poderosas marcadas com `[C]`** exigem concentração — enquanto o invocador concentra, a criatura existe. Perder concentração dispensa a criatura.
- Quando duração acaba ou criatura cai a 0 PV: ela se desfaz em poeira/névoa/sombra e volta à origem.

**Limite:**
- Apenas **uma invocação ativa por vez** por personagem (mesmo princípio da concentração).
- Lançar uma nova invocação dispensa a anterior.
- Exceção: magias que explicitamente invocam grupos (Exército de Zumbis, Karpoi Maior, Profundezas Despertas) — esses grupos contam como 1 invocação.

### 7.7. DC das suas magias

Quando uma magia, manifestação ou efeito **seu** obriga um alvo a fazer um teste de resistência, a dificuldade **não é fixa** — ela cresce com o seu poder:

> **DC de magia = 10 + modificador do seu atributo de PM + metade do seu BDP** (arredonde para baixo).

- O **atributo de PM** é o do seu deus (o mesmo que gera seus Pontos de Magia — Car, Int, Des ou For, conforme a ficha). **Guerreiros** (Ares/Marte/Belona), que não têm PM, usam o **modificador de Força**.
- As fichas dos poderes **não trazem número fixo**: dizem só o atributo do teste e "(DC de magia)". Quando um poder for mais difícil de resistir que o normal, ele dirá "**DC de magia +2**".
- **Exemplo.** Uma filha de Hécate nv 13 (Int 18 → +4, BDP +5) tem DC de magia = 10 + 4 + 2 = **16**. Toque do Cão diz "Int (DC de magia)": o alvo testa Int contra **16**. No nível 4 (Int 14 → +2, BDP +2), seria 10 + 2 + 1 = **13** — a mesma magia, resistida mais fácil. A magia cresce junto com a conjuradora.
- **Monstros** resistem com d20 + mod do atributo + **bônus de resistência do Tier** (Livro do Mestre 2.2).

### 7.8. Ataque mágico e magia de resistência

Todo poder que causa dano ou impõe condição se resolve de um destes jeitos — a ficha diz qual:

- **Ataque mágico** — raios, projéteis, toques: role **d20 + mod do atributo de PM + BDP** contra a **AC** do alvo (guerreiros usam For). Todo herói é proficiente nos próprios poderes. **20 natural** é crítico (dobra os dados de dano); **1 natural** é falha de magia (7.5). Tiro adjacente, alcance e cobertura (6.3.1) valem normalmente.
- **Resistência** — áreas, ondas, controle: o alvo testa o atributo indicado contra a sua **DC de magia** (7.7). Em **dano**, "Resist. Des (metade)" quer dizer que quem passa sofre metade; em **condição**, quem passa a evita.
- **Os dois passos** — alguns poderes pedem ataque e, se acertar, um teste contra o efeito extra (ex.: Toque Chocante: ataque mágico para o dano; no acerto, For contra o Atordoado).
- **Armas conjuradas** (Lança de Coral, Espada de Sombra, Chicote de Espinhos…) contam como **arma dominada**: ataque com **mod do atributo de PM + BDP** e o dano que a magia indicar.
- **Auras** sem ataque nem teste ("inimigos na zona perdem 1d6 PV/turno") atingem automaticamente quem estiver na área — por isso causam pouco.

Efeitos de **armas e estilos** não usam a DC de magia, e sim a **DC marcial** (8.4.2-b).


### 7.9. Rituais

Magias marcadas ***(ritual)*** só têm efeito **fora de combate**: comunicação, viagem, ofício, informação, preparo de poções e encantamentos.

- Você **conhece de graça** todos os rituais do seu deus cujo nível mínimo já atingiu — eles **não ocupam slot de magia** (5.2).
- Conjurar um ritual leva **pelo menos 1 minuto** (ou o tempo que a ficha indicar, se for maior) e custa o PM normal. Por isso não dá para usá-los no meio de uma luta.
- Variantes romanas que trocam um ritual por outro seguem a mesma regra.

---

## 8. Combate

### 8.1. Iniciativa

No início de cada combate, todos os participantes (jogadores e monstros) rolam **iniciativa**:

> **d20 + modificador de Destreza (mdd)**

Quem tem o maior valor age primeiro, depois o segundo maior, e assim por diante.

**Alerta de batalha (Instinto).** Quem é **treinado na Habilidade Instinto** pode rolar iniciativa com **modificador de Inteligência (mdi)** no lugar da Destreza, à escolha. É a leitura da briga que está para começar (o TDAH de semideus e o faro para emboscada). Dá aos estrategistas e conjuradores de Int um caminho para agir cedo, sem tirar nada de quem aposta em Destreza.

**Empates:** desempate pelo valor bruto de Destreza (atributo, não modificador). Persistindo o empate, rola d20 sem modificadores entre os empatados.

#### 8.1.1. Surpresa
Se um lado **ataca o outro de emboscada** (com furtividade bem-sucedida ou sem aviso prévio), o lado surpreso **perde o primeiro turno** completo (não age, mas pode reagir a partir da segunda rodada normalmente).

**Como saber se houve surpresa:**
- Se o atacante passou num teste de **Espreita** (Des, + BDP se treinado) contra **10 + mdi do alvo** (+ BDP se o alvo for treinado em Instinto; monstros somam o bônus de resistência do Tier).
- Se a situação narrativa dá emboscada clara (cair em armadilha, traição, etc).

### 8.2. Estrutura do turno

No seu turno, em qualquer ordem, você tem:

- **Feito** — o seu ato principal do turno: um ataque, conjurar uma magia, ativar uma habilidade de Escolha, usar um item complexo. **1 por turno.**
- **Deslocamento** — mover-se até a sua velocidade base. **1 por turno.**
- **Rompante** — o lampejo instintivo do semideus (ver 8.2.1). **1 por turno, grátis.**
- **Gestos** — coisas triviais que não custam nada: falar uma frase, soltar um item na mão, gritar, apontar, olhar para um lado.

E **fora** do seu turno você tem o:

- **Reflexo** — a resposta instintiva a algo que acontece longe da sua vez (aparar, um **Bote**, uma magia de reação como o Escudo de Reflexo). **1 por rodada.**

> **Equivalência de termos.** Onde qualquer ficha, magia ou estilo deste sistema disser **"1 ação"**, leia **Feito**; **"reação"**, leia **Reflexo**; **"ataque de oportunidade"**, leia **Bote**; **"ação livre"** ou **"ação grátis"**, leia **Gesto**. São o mesmo elemento, com o nome do universo. (Uma **rodada** — todos agindo uma vez — também pode ser chamada de **assalto**.)

**Feitos extras:** algumas habilidades concedem Feitos adicionais no turno (Vontade da Coruja, Velocidade dos Deuses, Velocidade Mercurial). Cada um conta como um Feito separado. O Rompante **não** é um Feito — é sempre um só, e nunca vira "ataque a mais".

**Ataques extras não se multiplicam.** Se mais de um efeito faz você **atacar mais de uma vez por turno** (ex.: a Dança da Lâmina e o estilo Dimachaerus), vale **o que dá mais ataques** — nunca a soma nem o produto (não vira 4 golpes; você faz 2). Gatilhos **pontuais** — um corte extra "1× por rodada" ou "ao derrubar um inimigo" (patamares Mestre dos estilos) — não contam como "atacar 2× por turno" e valem por cima normalmente. Efeitos que concedem um **Feito inteiro a mais** (Velocidade dos Deuses/Mercurial, Vontade da Coruja) são a exceção deliberada — a fantasia do deus da velocidade —, mas os ataques *dentro* de cada Feito seguem esta mesma regra. Poderes que disparam vários ataques num só Feito (Flecha Veloz, Flechas em Sequência, a descarga do Pistoleiro) contam como fonte de "ataques extras" do mesmo jeito.

#### 8.2.1. Rompante — o instinto de semideus

O mesmo TDAH que atrapalha na escola faz o corpo de um semideus reagir antes da cabeça numa luta. Uma vez **por turno, de graça**, você pode soltar um **Rompante**: um gesto rápido de instinto. Ele **nunca é um ataque a mais**. Escolha um (os efeitos duram **até o início do seu próximo turno**, salvo indicação):

- **Improvisar** — mexer no cenário ou num objeto: destampar a caneta-espada, chutar areia nos olhos, virar uma mesa, sacar ou guardar uma arma, agarrar algo ao alcance.
- **Provocar** — uma alfinetada (banter): um inimigo que possa **ouvir e entender** você fica irritado/distraído — **−1 no próximo ataque** dele contra você. Criaturas sem mente ou que não te entendem ignoram.
- **Firmar-se** — um passo de instinto: desloque-se **1,5 m sem provocar Bote**, *ou* ganhe **+1 no seu próximo Reflexo** ou teste de resistência.
- **Rompante de Domínio** — o floreio do seu sangue divino. **Cada deus tem o seu** (tabela abaixo) — é ele que ocupa esta opção do menu. Sempre grátis, 1 por turno, e nunca um segundo ataque.

**Rompante de Domínio por ancestral** — os **romanos** herdam o do par grego:

| Deus | Rompante de Domínio (grátis, 1/turno) |
|---|---|
| **Zeus** | **Rajada** — um sopro de vento empurra um alvo a até 3 m por 1,5 m, ou dispersa fumaça/névoa leve num raio de 3 m. |
| **Poseidon** | **Respingo** — água encharca um alvo a 3 m; contra alvo molhado, seu próximo ataque tem +1. Se molhar a si mesmo, fica em **Maré 1** (Livro dos Poderes) até o fim do seu próximo turno. |
| **Hades** | **Sombra Fria** — as sombras se adensam: +1 em Espreita até o início do seu próximo turno, ou o próximo ataque à distância contra você tem −1. |
| **Atena** | **Brecha** — você aponta um ponto fraco: um aliado que ouça soma +1 no próximo ataque contra o inimigo que você indicar. |
| **Apolo** | **Verso** — uma nota certeira: um aliado a até 6 m soma +1 no próximo teste; ou um lampejo de luz revela o oculto num raio de 3 m. |
| **Ares** | **Rosnado** — você encara um inimigo adjacente e chama a briga para si: se ele atacar alguém que **não seja você** antes do início do seu próximo turno, tem −1 nesse ataque. |
| **Afrodite** | **Piscadela** — um olhar que desarma: seu próximo efeito de charme/social contra um alvo que te viu tem +1 na DC. |
| **Hefesto** | **Fagulha** — acende algo pequeno, solda uma folga, ou seu próximo ataque contra alvo em armadura de metal ignora 1 de AC (o calor). |
| **Hermes** | **Finta** — um gesto veloz: saque ou guarde um item e dê um passo de 1,5 m de graça, sem provocar Bote. |
| **Dionísio** | **Delírio** — um sussurro que embaralha: um inimigo a até 6 m tem −1 no próximo teste. |
| **Demeter** | **Broto** — vinhas rasteiras sobem num ponto a 3 m: atravessá-lo custa +1,5 m de Deslocamento até o fim do próximo turno. |

**Deuses menores e romanos exclusivos:**

| Deus | Rompante de Domínio (grátis, 1/turno) |
|---|---|
| **Hécate** | **Fiapo de Névoa** — a Névoa se enrola em você: o próximo ataque à distância contra você tem −1, ou você disfarça um detalhe pequeno à vista. |
| **Hipnos** | **Peso nas Pálpebras** — um bocejo contagiante: um inimigo a até 6 m tem −1 no próximo teste de resistência. |
| **Íris** | **Lampejo de Cor** — um flash de arco-íris ofusca um inimigo a até 6 m (−1 no próximo ataque dele), ou manda um sinal de cor silencioso a um aliado à vista. |
| **Tique / Fortuna** | **Lance da Sorte** — o acaso pende: no próximo d20, você ou um aliado a 3 m soma +1, ou um inimigo a 3 m soma −1 (escolha ao usar). |
| **Eros / Cupido** | **Fisgada** — uma pontada de desejo distrai: um inimigo a até 6 m tem −1 no próximo ataque contra um alvo à sua escolha. |
| **Terminus** | **Fronteira** — você finca os pés: se terminar o turno sem se mover, +1 AC até o início do seu próximo turno (o marco não cede). |
| **Belona** | **Estandarte** — um brado de comando: um aliado a até 6 m soma +1 no próximo ataque. |

> **Sangue Plural, Bênção e mortais abençoados** definem o seu Rompante de Domínio com o Mestre, no mesmo tom: grátis, 1/turno, um efeito pequeno e temático — nunca um ataque a mais.

#### 8.2.2. Bote (ataque de oportunidade)

Quando um inimigo **se afasta de você** (sai do seu alcance corpo a corpo estando adjacente), você pode gastar seu **Reflexo** para desferir **1 ataque corpo a corpo** contra ele — o **Bote**.

- Custa o seu **Reflexo** (você só tem 1 por rodada).
- Dispara só ao **sair** do alcance. Aproximar-se, atacar e ficar, ou mover-se *dentro* do alcance **não** provoca — salvo efeitos que digam o contrário (ex.: o estilo **Hoplita** provoca também quando o inimigo se aproxima).
- Algumas opções evitam provocar: recuar com cuidado (gasta o Deslocamento inteiro para se afastar só 1,5 m), o estilo **Veles**, teleporte e efeitos similares.

### 8.3. Movimento

| Tipo | Distância por turno |
|---|---|
| **Movimento padrão** | 9 metros |
| **Correr** | 18 metros (dobra o Deslocamento; no turno em que corre, você **não pode atacar nem conjurar** — exceto com armas **Ágil**) |
| Pés Rápidos (Hermes herança nv 3) | 13,5 m / 27 m correndo |
| Armadura pesada (panóplia / lorica) | −1,5 m no movimento padrão |
| Sapatos Alados (Hermes magia) | 60 m por turno, voo |

### 8.4. Armas e dano

#### 8.4.1. Cálculo de dano

> **Dano = dado da arma + modificador do atributo da arma + bônus especiais**

O **atributo da arma** depende da categoria (ver tabelas abaixo). Algumas armas são **finesse** — podem usar For ou Des (jogador escolhe ao empunhar).

#### 8.4.2. Materiais mitológicos

Toda arma e armadura do sistema tem um **material**. Cada material afeta o que o item pode ferir e proteger.

| Material | Vs mortais | Vs semideuses | Vs monstros mitológicos |
|---|---|---|---|
| **Aço mortal** (comum) | dano normal | dano normal | **ATRAVESSA** (não causa dano) |
| **Bronze celestial** (grego) | **ATRAVESSA** (não fere mortais) | dano normal | dano normal |
| **Ouro imperial** (romano) | dano normal | dano normal | dano normal **+1d6 contra monstros** |
| **Ferro estígio** | dano normal (**sem dreno**) | dano normal + **drena 1d4 PV permanente** | dano normal + **drena 1d4 PV permanente** |
| **Prata** | dano normal | dano normal | **ATRAVESSA**, exceto os **lobisomens de Lycaon**, que só a prata fere |

**Sobre ouro imperial (introduzido em *Heróis do Olimpo*):**
- É o material mais poderoso do sistema. Forjado pelos romanos antigos sob comando de Vulcano, ainda produzido em Nova Roma.
- Mais raro que bronze celestial — geralmente só encontrado em campos militares romanos, ruínas imperiais, ou criado pelos próprios filhos de Vulcano em Nova Roma.
- Causa dano normal contra qualquer ser **e** ferimentos extras contra monstros mitológicos.
- **Restrição cultural:** romanos preferem ouro imperial; gregos preferem bronze celestial. Não há restrição mecânica — apenas costume cultural.

**Sobre bronze celestial:**
- Material padrão grego, forjado pelo culto de Hefesto. Mais comum que ouro imperial.
- **Não fere mortais:** a lâmina atravessa um mortal como se ele fosse sombra (por isso a Contracorrente é inútil contra gente comum). Contra mortais, o semideus precisa de aço comum — ou de ouro imperial, que fere a todos.
- Forjado em forjas mitológicas (incluindo a do Etna, no cânone).

**Sobre ferro estígio:**
- Raríssimo, forjado nos rios do submundo (Estígio). Ligado a Hades/Plutão.
- Drena a essência divina — cada acerto num **semideus ou monstro** causa **1d4 PV de dano permanente**. Num mortal, não há essência a drenar: fere como aço comum. O dano permanente só se recupera com bênção divina específica ou banho em água doce abençoada.

**Onde se obtém cada material:**
- **Aço mortal:** loja normal, qualquer ferraria mortal, mercados modernos.
- **Bronze celestial:** filhos de Hefesto/Vulcano forjam; encontrado em ruínas gregas; herança de aliados gregos.
- **Ouro imperial:** filhos de Vulcano em Nova Roma forjam (raramente); encontrado em ruínas romanas/imperiais; presente de pretor ou divindade romana.
- **Ferro estígio:** raríssimo, só de Hades/Plutão diretamente, ou em uma viagem ao submundo.

#### 8.4.2-b. Propriedades de arma

Cada arma tem uma **assinatura** — a razão para empunhá-la. Efeitos de "no acerto" usam o quadro de Condições (seção 6.5). Quando pedem um teste do alvo, a dificuldade é a **DC marcial = 10 + mod do atributo da arma + ½ BDP** — a mesma usada pelos estilos de combate (2.7).

- **Finesse:** use For **ou** Des ao atacar (sua escolha).
- **Leve:** pode ser usada em par (duas armas leves) — ver estilo Dimachaerus (2.7).
- **Versátil (dado):** dano maior se empunhada com as duas mãos.
- **Alcance (+X m):** atinge inimigos mais distantes no corpo a corpo.
- **Arremessável (X m):** pode ser lançada até aquela distância.
- **Perfura X AC:** o ataque ignora X pontos da AC do alvo.
- **Atordoar:** no acerto, o alvo testa For (DC marcial) ou fica **Atordoado** por 1 turno.
- **Prender:** no acerto, o alvo testa For (DC marcial) ou fica **Restrito** (escapa gastando 1 Feito e repetindo o teste).
- **Desarmar:** no acerto, o alvo testa For (DC marcial) ou solta a arma (cai a 3 m).
- **Derrubar:** no acerto, o alvo testa For (DC marcial) ou fica **Caído**.
- **Enganchar:** no acerto, o alvo testa Des (DC marcial) ou é puxado 1,5 m para perto (ou fica **Caído**).
- **Sangrar:** um **acerto crítico** deixa o alvo **Sangrando** (1d6/turno por 2 turnos).
- **Brutal:** re-role o dado de dano se cair **1** (fica com o novo resultado).
- **Decapitar:** um acerto crítico causa **+2d6** de dano.
- **Defensiva:** +1 AC enquanto empunhada.
- **Oculta:** vantagem para esconder a arma e sacá-la de surpresa.
- **Formação:** +1 no acerto enquanto você está adjacente a um aliado.
- **Ágil:** não impede atacar mesmo depois de correr.
- **Não-letal:** pode reduzir um alvo a 0 PV sem matá-lo (nocaute).

#### 8.4.3. Tabela de armas corpo a corpo — leves (atributo: Des, todas finesse)

| Arma | Dano | Mãos | Propriedades |
|---|---|---|---|
| Adaga | 1d4 | 1 | Leve · arremessável (9 m) · **oculta** — a lâmina sorrateira |
| Espada curta (xifos) | 1d6 | 1 | Leve · **ágil** (ataca mesmo após Correr) — a lâmina móvel do herói |
| Gládio | 1d6 | 1 | Leve · **formação** — a espada do legionário em fileira |

#### 8.4.4. Tabela de armas corpo a corpo — de Força (atributo: For)

| Arma | Dano | Mãos | Propriedades |
|---|---|---|---|
| Espada longa | 1d8 | 1 | Versátil (1d10 em 2 mãos) — a lâmina equilibrada |
| Espada de duas mãos | 2d6 | 2 | For 14 · **golpe amplo**: +1 dano por inimigo adjacente ao alvo |
| Machado de batalha | 1d10 | 2 | For 14 · **decapitar** |
| Machadinha | 1d6 | 1 | Arremessável (12 m) · **brutal** |
| Martelo de guerra | 1d8 | 1 | For 12 · **atordoar** |
| Maça | 1d6 | 1 | **perfura 1 AC** — esmaga a guarda |
| Clava | 1d8 | 1 | For 12 · **derrubar** — bruta e comum |
| Morning star | 1d8 | 1 | For 14 · **perfura 3 AC** — anti-armadura pesada |
| Lança | 1d6 | 1 ou 2 | Versátil (1d8) · **alcance** (+1,5 m) · arremessável (12 m) |
| Lança longa | 1d8 | 2 | For 12 · **alcance** (+3 m) · não atinge alvos adjacentes |
| Tridente | 1d6 | 1 ou 2 | Versátil (1d8) · **alcance** (+1,5 m) · arremessável (12 m) · **desarmar** — os dentes prendem a lâmina inimiga |

#### 8.4.5. Tabela de armas à distância — arco e arremesso (atributo: Des nos arcos e na funda; For no arremesso, ou Des se finesse)

| Arma | Dano | Alcance | Propriedades |
|---|---|---|---|
| Arco curto | 1d6 | 80 m | **ágil** — dispara mesmo em movimento |
| Arco longo | 1d10 | 150 m | For 12 · alcance extremo |
| Arco composto | 1d8 | 100 m | **perfura 1 AC** — potência mecânica |
| Funda | 1d4 | 30 m | munição improvisada sempre à mão (pedras); aceita balas de bronze |
| Lança de arremesso | 1d6 | 20 m | finesse (For ou Des) |
| Adaga arremessada | 1d4 | 9 m | a própria Adaga (propriedade arremessável) |

#### 8.4.6. Tabela de armas à distância — mecânicas e fogo (atributo: Des)

| Arma | Dano | Alcance | Munição | Recarga |
|---|---|---|---|---|
| Besta leve | 1d8 | 60 m | virote | recarrega com Gesto (1 tiro por turno) · **perfura 2 AC** |
| Besta pesada | 1d12 | 100 m | virote | recarregar gasta o Deslocamento · For 12 · **perfura 2 AC** |
| Besta de mão | 1d6 | 30 m | virote | – (uma mão livre) |
| Pistola | 1d8 | 30 m | 6 balas | 1 turno para recarregar · uma mão, **oculta** |
| Rifle | 1d12 | 100 m | 5 balas | 1 turno para recarregar |
| Submetralhadora | 1d8 | 30 m | 30 balas | 2 turnos para recarregar (**rajada**: no lugar de 1 tiro, 1 ataque contra cada um de até 3 alvos a até 3 m uns dos outros, cada um a −2; gasta 10 balas) |
| Espingarda | 2d6 | 15 m (cone) | 2 cartuchos | 1 turno para recarregar — **alvo principal 2d6; até 2 vizinhos no cone levam metade (1d6)** |
| Fuzil de assalto | 1d10 | 100 m | 30 balas | 2 turnos para recarregar (**rajada**: no lugar de 1 tiro, 1 ataque contra cada um de até 3 alvos a até 3 m uns dos outros, cada um a −2; gasta 10 balas) |

**Munição mortífera vs celestial:**
- Balas comuns são **aço mortal** — atravessam monstros sem dano.
- **Balas de bronze celestial** (ferem monstros e semideuses, nunca mortais) podem ser forjadas (por filhos de Hefesto/Vulcano) ou compradas em fornecedores especiais. **Custo:** 5× o preço normal de munição.
- **Nota de cânone:** nos livros, nenhum semideus de destaque luta com arma de fogo — elas ficam nas mãos de mortais e mercenários. O estilo **Pistoleiro** é uma licença do sistema, não algo tirado das histórias.

#### 8.4.7. Tabela de armas especiais

| Arma | Dano | Mãos | Propriedades |
|---|---|---|---|
| Chicote | 1d4 | 1 | Alcance 5 m · finesse · **prender** |
| Rede | – | 1 | Alcance 5 m · **prender** · descartável |
| Corrente com peso | 1d6 | 1 | Alcance 3 m · **desarmar** |
| Bastão | 1d6 | 1 | **não-letal** · **defensiva** (+1 AC) |
| Bordão | 1d8 | 2 | Versátil (1d6 em 1 mão) · **atordoar** · não-letal — bastão longo de duas mãos |
| Foice de batalha (kopis) | 1d8 | 1 | For 12 · **enganchar** — a curva que puxa e derruba |

### 8.5. Armaduras

#### 8.5.1. Cálculo de AC

> **AC = 10 + modificador de Destreza + bônus de armadura + bônus de escudo (se houver)**

Cada categoria tem um **teto de Destreza** — quanto do seu mdd chega a contar no AC. Quanto mais pesada a armadura, menos a sua agilidade ajuda, mas maior o bônus base. É o que faz cada faixa servir um herói diferente: o ágil furtivo, o equilibrado e o tanque.

#### 8.5.2. Categorias e regras gerais

| Categoria | Bônus AC | Teto de Des no AC | Preço |
|---|---|---|---|
| **Sem armadura** | – | integral | sem proteção de material nem encantamento |
| **Leve** | +1 a +3 | conta até **+3** | nenhum — furtividade e movimento plenos |
| **Média** | +4 a +5 | conta até **+2** | **desvantagem em Espreita** (é barulhenta) |
| **Pesada** | +7 a +8 | **não conta** | desvantagem em Espreita · **−1,5 m de movimento** · For alta |
| **Escudo** | +1 a +5 | – | depende do escudo (ver 8.5.5) |

> **Por que existe cada faixa.** A **pesada** dá o maior AC do jogo *independente de Destreza* — é a única rota de proteção alta para quem tem Des baixa (o tanque de Força). A **leve** dá menos AC, mas não faz barulho nem te atrasa: é a armadura do ágil que vive de furtividade e mobilidade. A **média** fica no meio. Ninguém acumula tudo: o tanque cega-se para a furtividade e anda mais devagar; o ágil abre mão da AC máxima.

#### 8.5.3. Armaduras leves (Des conta até +3 · sem penalidade)

| Armadura | Bônus AC | Material padrão | Notas |
|---|---|---|---|
| Túnica acolchoada | +1 | tecido | Quase sem proteção real |
| Colete de couro | +2 | couro | Padrão básico |
| Couro tacheado | +3 | couro com tachas | Padrão de aventureiros |
| Casaco de escamas de bronze | +3 | bronze celestial / ouro imperial | Item especial; material mítico |

#### 8.5.4. Armaduras médias (Des conta até +2 · desvantagem em Espreita)

| Armadura | Bônus AC | Material padrão | Notas |
|---|---|---|---|
| **Pele de fera** | +4 | couro de monstro | Requer For 12; o couro do bicho que você derrubou |
| Couraça de couro batido | +4 | couro reforçado | — |
| **Linotórax** (grego) | +4 | linho reforçado com bronze celestial | **Des conta até +3** (a média mais leve) |
| **Lorica hamata** (malha, romana) | +5 | aço/bronze | Cota de malha do legionário |
| Couraça de escamas de bronze celestial | +5 | bronze celestial / ouro imperial | Escamas sobrepostas de bronze |

#### 8.5.4-b. Armaduras pesadas (Des não conta · desvantagem em Espreita · −1,5 m de movimento)

| Armadura | Bônus AC | Material padrão | Notas |
|---|---|---|---|
| **Peitoral de bronze** (couraça hoplita) | +7 | bronze celestial | For mín 14 |
| **Lorica segmentata** (romana) | +7 | ouro imperial | For mín 14; a armadura clássica da legião |
| **Panóplia completa** (hoplita) | +8 | bronze celestial / ouro imperial | For mín 16; couraça + grevas + elmo; **+2 ao dano de fogo recebido** (o metal aquece) |

#### 8.5.5. Escudos

| Escudo | Bônus AC | Requisitos | Notas |
|---|---|---|---|
| Escudo pequeno (rodela) | +1 | – | – |
| Escudo médio | +2 | – | Padrão grego e medieval |
| Escudo grande (clipeu / scutum romano) | +3 | For 14 | Romano clássico; **reduz em 1d8 o dano do primeiro ataque que te acerta em cada rodada**; mdd −1 enquanto equipado |
| Hoplon (escudo grego pesado) | +3 | For 12 | Grego clássico; **vantagem em testes de Resistência a empurrão/derrubada** |
| **Égide** (mitológica) | +5 | Só por bênção/magia | Item mítico de Atena/Zeus; **1× por turno, um inimigo que olhe para o escudo testa Car DC 15 ou fica Abalado por 1 turno** |

#### 8.5.6. Armaduras de materiais mitológicos

Aplicando a mesma regra dos materiais (8.4.2):

| Material da armadura | Vs ataques de aço mortal | Vs ataques mitológicos (bronze/ouro/garras) |
|---|---|---|
| Aço comum | proteção total | **metade do bônus AC** (ataques atravessam parcialmente) |
| Bronze celestial | proteção total | proteção total |
| Ouro imperial | proteção total | proteção total **+1 AC** contra ataques de monstros |
| Ferro estígio (raro) | proteção total | proteção total + **drena 1 PM do atacante por golpe absorvido** |

**Por isso semideuses em combate sério preferem armadura de bronze celestial ou ouro imperial.** Armadura comum só é boa contra mortais.

#### 8.5.7. Avaria de armadura

Armadura não é indestrutível. Certos golpes e efeitos a **avariam** — amassam, racham ou derretem o metal —, reduzindo a proteção até o conserto.

- **O que avaria:** efeitos que digam explicitamente que danificam ou derretem armadura (ex.: **Aquecer Metal**, de Hefesto), ataques de cerco, garras/mandíbulas de monstros Enormes que o Mestre julgue esmagadoras, ou um **acerto crítico** que o Mestre opte por transformar em avaria em vez de dano dobrado (a opção narrativa da 6.4).
- **Efeito:** cada avaria reduz o **bônus de AC da armadura em −1** (acumula). Uma armadura reduzida a **0 de bônus** está inutilizada até ser reforjada.
- **Conserto:** **Soldar Brecha** (filho de Hefesto) restaura até **1d8** de AC avariada em pleno combate; um ferreiro competente conserta fora de combate (tempo e custo a critério do Mestre). Materiais míticos (bronze celestial, ouro imperial) só são reparados por quem sabe trabalhá-los. **Néctar e ambrosia não consertam metal.**

> Bônus de **escudo** e de **magia** (ex.: Armadura de Bronze) não sofrem avaria gradual por esta regra — só a armadura física vestida. Um escudo destruído é perda total.

### 8.6. Caído, Teste das Moiras e Morte

Quando um personagem chega a **0 PV**, ele cai **inconsciente e morrendo** — não age, não se move, não fala. O fio da sua vida passa às mãos das **Moiras** (Cloto, que fia; Láquesis, que mede; Átropos, que corta).

#### 8.6.1. Teste das Moiras
No início de cada um dos seus turnos enquanto estiver a 0 PV, role **1d20 puro** — **sem** modificador de atributo, **sem** BDP. Diante da tesoura de Átropos, o filho de Zeus e o mortal valem o mesmo.

- **10 ou mais:** sucesso (o fio resiste).
- **9 ou menos:** falha (o fio se desgasta).
- **1 natural** conta como **2 falhas**. **20 natural:** você desperta com **1 PV**.

Os resultados se acumulam (não precisam ser seguidos):
- **3 sucessos** → você **estabiliza**: continua inconsciente a 0 PV, mas fora de perigo. Átropos baixa a tesoura.
- **3 falhas** → o fio é cortado. **Você morre.**

**Laços (o motor dos heróis).** Some **+2** ao Teste das Moiras se houver pelo menos **um aliado consciente a até 9 m**. Nos livros do Rick, quem tem amigos por perto quase sempre volta.

**Dano enquanto Caído.** Cada vez que sofre dano nesse estado conta como **1 falha** automática no Teste das Moiras (**2 falhas** se for acerto crítico).

#### 8.6.2. Voltar à luta e estabilizar
- **Qualquer cura acima de 0 PV** zera a contagem e o personagem **desperta de pé** com aquele PV. É exatamente o que as magias "alvo a 0 PV" (Beijo que Cura, Acolher, Sangue do Campo…) representam.
- **Estabilizar um aliado:** um personagem adjacente gasta **1 Feito** e testa **Primeiros Socorros (Int + BDP) DC 14** — no sucesso, interrompe os testes (sem cura). Uma dose de **néctar ou ambrosia** estabiliza **e** cura.
- **Depois de estabilizado:** continua inconsciente a 0 PV. Recupera **1 PV após 1 hora**, ou acorda na hora com qualquer cura; um descanso curto/longo também o traz de volta.

#### 8.6.3. Morte instantânea (golpe massivo)
Se um único ataque reduzir o PV a **−(PV máximo) ou abaixo** — o excedente abaixo de zero iguala ou supera o PV total do personagem — não há Teste das Moiras: a morte é **imediata**. Isso acontece com golpes enormes, como a pancada de um Gigante ou a mordida de um drakon.

> **Nota do Mestre.** Néctar e ambrosia salvam quem está **morrendo** (estabilizam e curam), mas não trazem de volta quem já morreu — isso só por intervenção divina, e sempre a um custo (sequela, dívida, ferimento grave). Em campanhas longas, considere a **queda no Tártaro** como alternativa dramática à morte definitiva (Livro do Mestre, seção 1).

### 8.7. Efeitos comuns

Termos que poderes, monstros e itens usam sem explicar de novo. Quando um efeito trouxer número próprio, vale o número dele.

**Tipos de dano.**
- **Físicos:** cortante, perfurante e contundente. É o dano das armas, garras, mordidas, quedas e pancadas.
- **Os outros:** fogo, frio, elétrico, ácido, veneno, radiante (luz e sol), necrótico (morte e podridão), psíquico (mente) e energia (magia pura).
- Dano sem tipo escrito é do tipo da arma ou do golpe que o causou.

**Resistência, imunidade e fraqueza.**
- **Resistência a um tipo:** sofre **metade** desse dano (arredonde para baixo).
- **Imunidade:** não sofre esse dano, ou não pode receber aquela condição.
- **Fraqueza a um tipo:** sofre **+50%** desse dano.
- **Resistência a dano físico não mágico** não vale contra armas de bronze celestial, ouro imperial ou ferro estígio, nem contra poderes.
- Não confunda **fraqueza** com a condição **Vulnerável** (6.5), que torna o próximo acerto um crítico.

**PV temporários.**
- São uma camada por cima do PV: o dano sai deles primeiro.
- **Não somam entre si.** Se você ganhar PV temporários de novo, fica com o maior valor.
- Cura não os recupera, e eles não contam para "PV cheio" nem para "PV ≤ 50%".
- Somem no fim do combate ou depois de 1 hora, o que vier primeiro, salvo indicação.

**Terreno difícil.** Cada metro dentro dele custa **2 m** de Deslocamento. Exemplos: entulho, mato fechado, lama, escada estreita, água até a cintura.

**Empurrar e puxar.**
- O alvo se move a distância indicada **em linha reta**, para longe da fonte (empurrar) ou na direção dela (puxar).
- Esse movimento **não provoca Bote**.
- Se bater numa parede ou numa criatura, para ali; o efeito só causa dano extra se disser.
- Efeitos de herói não empurram nem puxam criaturas **Enormes ou maiores**, a menos que digam o contrário.

**Queda.** Quem cai sofre **1d6 contundente a cada 3 m** (máximo 20d6) e fica **Caído**.

**Voo e nado.**
- **Voar:** uma criatura que voa e fica Caída, Paralisada, Inconsciente ou com Deslocamento 0 despenca e sofre o dano de queda, a menos que a ficha diga que ela **paira**.
- **Nadar:** quem não tem nado escrito na ficha se move na água como em terreno difícil.

**Luz e escuridão.**
- **Penumbra:** desvantagem em testes que dependam de visão (Instinto para perceber, Estrada para rastrear).
- **Escuridão total:** para quem não enxerga no escuro, tudo ali está fora de vista. Ele fica **Cego** em relação ao que está no escuro.
- **Visão no escuro:** enxerga na escuridão até 18 m como se fosse penumbra.

**Fôlego e afogamento.**
- Você prende a respiração por **1 + mdf minutos**, no mínimo 30 segundos (5 rodadas).
- Sem ar depois disso, cai a **0 PV** no fim do seu próximo turno e começa o Teste das Moiras (8.6.1).

**Teleporte.** Teleportar-se não provoca Bote. Você precisa ver o destino ou conhecê-lo bem, e leva só o que veste e carrega, salvo indicação.

**Carregar alguém pelo ar.** Quando um monstro voador agarra um alvo e o leva para o alto, o alvo fica **Restrito** (6.5). Se escapar, ou se o monstro o soltar, ele cai da altura em que estiver.

## 9. Recuperação

### 9.1. Descanso e cura natural

| Tipo | Tempo | Recupera | Restrição |
|---|---|---|---|
| **Descanso curto** | 1 hora ininterrupta | **50% PV/PM** | Até **2 por dia** (entre um descanso longo e outro) |
| **Descanso longo** | 8 horas dormindo | **100% PV/PM** | Apenas 1× por dia |
| **Descanso interrompido** | menos de 1 hora | **25% PV/PM** | Mestre arbitra a duração mínima (geralmente 30 min); conta como um dos 2 descansos curtos |

**Detalhes:**
- **Ímpeto** (recurso dos filhos de Ares/Marte/Belona) só recupera com **descanso longo**. Descanso curto não recupera Ímpeto.
- **Descanso longo** exige local seguro (não em meio de batalha, não em câmara hostil). Em local inseguro, vira descanso curto.
- **Cura mágica** é à parte dos descansos — pode ser aplicada a qualquer momento (limite varia por habilidade).

#### 9.1.1. Comer e beber (alimentos mortais)
Em uma refeição calma (mínimo 30 min) com comida e bebida normal, recupera **2d8 + 4 PV/PM**. Se a refeição é interrompida, rola apenas 1d6. Só **1 refeição por descanso longo** cura — as outras matam a fome, não fecham feridas.

### 9.2. Néctar e Ambrosia

A "comida e bebida dos deuses". Cura semideuses e divindades. **Para mortais, é mortal** (literalmente — eles viram cinzas).

| Item | Dose padrão | Efeito | Intervalo |
|---|---|---|---|
| **Néctar** | 1 copo (~250 ml) | Cura **2d10 + 2 × nível** PV E PM | doses com menos de 1h entre si contam como "seguidas" |
| **Ambrosia** | 1 tablete (~tamanho de chiclete) | Cura **2d10 + 2 × nível** PV E PM | doses com menos de 1h entre si contam como "seguidas" |

**Exaustão:** o gosto da comida dos deuses — sempre o da comida favorita de quem prova — devolve o ânimo. Uma dose de néctar ou ambrosia também remove **1 nível de exaustão** (6.5.1), mas só se o herói estiver no **nível 1 ou 2**. Do nível 3 para cima, o cansaço é fundo demais: só descanso tira.

> **Por que cresce com o nível.** Uma dose cura **2d10 + 2 × nível** (o nível de quem bebe): cerca de metade do PV de um herói iniciante e um quarto do de um veterano. Com valor fixo, uma dose curava o herói de nível 1 inteiro duas vezes e quase nada no nível 20.

#### 9.2.1. Excesso de néctar/ambrosia (PERIGO)
- **Limite seguro:** até **3 doses seguidas** (sem esperar 1h entre cada).
- A **4ª dose seguida** sem esperar: o corpo do semideus começa a **queimar internamente**. Ele entra em **estado crítico** e morre em 1d4 turnos sem intervenção divina direta.
- Se um **mortal** consumir néctar ou ambrosia, vira cinzas imediatamente.

#### 9.2.2. Néctar/Ambrosia em ferimentos graves
Néctar e ambrosia **podem curar ferimentos graves** (ver 9.4), mas exigem dose dobrada (2 doses consecutivas) e ainda assim só restauram o PV — não removem efeitos colaterais permanentes (cicatrizes, fraquezas) sem ajuda mágica adicional.

### 9.3. Recuperações temáticas por ancestral

Muitos deuses oferecem uma forma própria de recuperar PV/PM ligada à sua natureza — **mas nem todos**. Domínios sem um ambiente físico que restaure (guerra, sorte, fronteiras) não têm recuperação temática; em particular, os **guerreiros** (Ares/Marte/Belona) renovam o Ímpeto na própria luta, não no descanso. A ficha de cada deus (Livro dos Poderes) diz se há e qual é.

> **Regra geral:** **30 minutos** no ambiente temático do seu ancestral equivalem a um **descanso curto** (recupera 50% PV/PM). *(Exceção: o filho de Hipnos faz isso em **15 min** — o sono rende em dobro para ele.)*

**Exemplos:**
- **Poseidon/Netuno:** em qualquer ambiente aquático
- **Apolo:** banho de sol direto
- **Demeter/Ceres:** em meio à natureza (mesmo um bosque ou parque)
- **Hefesto/Vulcano:** em forja ou oficina mecânica
- **Hermes/Mercúrio:** **enquanto viaja** (o movimento já recupera; conta 30 min cumulativos de deslocamento ativo)
- **Dionísio/Baco:** entre as videiras ou em ritual báquico
- **Atena:** em biblioteca ou contemplação silenciosa
- **Afrodite/Vênus · Eros/Cupido:** entre flores e jardins
- **Hécate:** à noite, em encruzilhadas ou sob a lua
- **Zeus/Júpiter:** a céu aberto, em altitude ou sob tempestade
- **Hades/Plutão:** na escuridão, sob a terra, em cripta ou cemitério

**Detalhes:**
- Conta **à parte** dos descansos curto/longo normais — você pode usá-la **além** deles —, mas só **1× por descanso longo**.
- O ambiente deve ser **real** (natural ou ritual), não improvisado.
- O Mestre arbitra se o ambiente conta como temático para o ancestral.

### 9.4. Tratamento de ferimentos graves

#### 9.4.1. Quando se aplica
Um personagem entra em **ferimento grave** quando:
- Termina um combate com **PV abaixo de 25% do máximo**, OU
- Sofre uma consequência específica (descrita em monstros, magias ou efeitos especiais — ex.: hemorragia, ossos quebrados, paralisia residual).

#### 9.4.2. Efeitos do ferimento grave
Enquanto está com ferimento grave:
- **PV não recupera totalmente com descanso normal.** Descanso curto/longo só restauram até **75% do PV máximo** (75% é o teto temporário).
- O personagem mantém o ferimento até receber **tratamento adequado**.

#### 9.4.3. Como curar ferimento grave
Qualquer um dos abaixo restaura o personagem totalmente (remove o ferimento grave):

- **Cura mágica direta** de magias específicas:
  - Imposição de Mãos / Cura Crítica / Cura Sagrada (Apolo)
  - Beijo que Cura / Acolher (Afrodite)
  - Cura Profunda / Cura de Trigo (Demeter)
  - Cura por Beijo (Eros)
  - Poção Curativa Maior (Hécate)
- **Néctar/Ambrosia em dose dobrada** (2 doses consecutivas, respeitando os limites de segurança de 9.2.1).
- **Tratamento prolongado com curandeiro semideus** (Curandeiro escolha do Apolo, ou bênção temática da Hestia): 1 dia de cuidados + 1 noite de descanso longo em local protegido.
- **Visita a Acampamento Meio-Sangue ou Acampamento Júpiter** (recuperação narrativa, dura 1 sessão de descanso).

#### 9.4.4. Múltiplos ferimentos graves
Se o personagem acumula 2 ferimentos graves antes de tratar o primeiro, sofre **−2 em todos os testes** até tratar pelo menos um. A 3 ferimentos graves, fica **incapacitado** (vivo, mas não pode lutar nem viajar sem ajuda).
