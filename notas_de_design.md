# Notas de Design — RPG Mitos v1.0.0

> Arquivo **interno** (não faz parte do livro do jogador). Aqui ficam o racional por trás de decisões de regra e as diferenciações entre habilidades parecidas — informação útil para quem mantém o sistema, mas que polui o produto final.

## Racional de regras

### Espaçamento dos níveis de magia
Os slots de magia são adquiridos nos níveis **2, 4, 6, 11, 16, 20** (mais os flex de **14** e **18**), enquanto as Escolhas vêm em **1, 3, 7, 10, 15, 20**. Esse descompasso é proposital: evita que o jogador tenha que tomar várias decisões pesadas (escolher magia *e* habilidade) no mesmo nível.

> No catálogo de cada deus, o número à esquerda de cada magia é o **nível mínimo** dela, não o nível em que se ganha o slot.

## Diferenciação entre habilidades parecidas

Notas que existiam dentro do livro e foram movidas para cá (o livro mantém só o efeito de cada habilidade):

- **Hades — Visão do Sepulcro (magia 5)** vs **Comando dos Mortos (herança 13):** a magia mostra as 24h *antes* da morte (investigação histórica); a herança foca no *momento* da morte.
- **Atena — Manto de Atena (magia 3)** vs **Tecelagem Mística (herança 5):** o Manto dá vantagem em teste de Inteligência; a Tecelagem dá proteção elemental.
- **Atena — Companheira Coruja (magia 13)** vs **Conselho de Atena (escolha 15):** a Companheira é uma coruja invocada que luta/espia; o Conselho é uma pergunta direta à deusa.
- **Apolo — Canção de Inspiração (magia 3)** vs **Inspiração Solar (escolha 1):** a Canção é buff de Carisma em grupo; a Inspiração Solar é buff individual de rolagem.
- **Hefesto — Lâmina Ardente (escolha 3)** vs **Explosão Direcionada (magia 3):** a Lâmina encanta a arma corpo a corpo; a Explosão é projétil em área.
- **Dionísio — Banquete Báquico Menor (magia 1)** vs **Conjurar Vinho (escolha 1):** o Banquete cria comida sem álcool; Conjurar Vinho cria bebida com cura.
- **Dionísio — Loucura Sagrada (magia 13)** vs **Loucura em Massa (herança 20):** a Sagrada causa paralisia (visões); a em Massa causa confusão.
- **Demeter — Invocar Karpoi de Tempestade (escolha 7)** vs **Karpos Leal (Vínculo, pego como Aprimoramento)** vs **Invocação de Karpoi Maior (magia 13):** a de Tempestade é dano em área (3 turnos); o Karpos Leal é **um** espírito fiel, que o jogador escolhe ter (o Mestre só ajuda a encaixá-lo na história), invocado por 10 min — não é companheiro permanente; a Maior é o enxame de combate.

## Decisões de projeto

- **Caçadoras de Ártemis — gênero:** abertas a personagens femininas, **incluindo mulheres trans** (leitura contemporânea inclusiva).
- **Belona — 9 Escolhas:** uma a mais que os pares guerreiros (Ares/Marte), por causa da inclusão de "Doação da Pretora". Intencional.
- **Hipnos — magias de sono:** têm recarga + restrições temáticas (sono não funciona em barulho/sol) deliberadamente, para conter o poder de "desligar" inimigos.

## Balanceamento (auditoria de 2026-06)

- **PM de Poseidon = For e Hermes = Des** (não mais Char). Motivo: o atributo de PM tem que ser o que a herança fortalece, senão o caster fica com pool fraco e "dump-stat". Para Poseidon isso também corrige o cânone — Percy é um manipulador de água S-tier, então a magia dele escala com a força/natureza divina (For), não com um atributo mental que ele não usa. Convenção "PM = Char/Int" deixa de ser universal: agora cada deus usa o atributo coerente com seu kit.
- **PM de Hades (Int) e Apolo (Car) — revisados e MANTIDOS.** Ambos sobem mais Destreza, mas o PM segue Int (morte/sombra/necromancia) e Car (cura/música). Diferente do Poseidon antigo, aqui não há atributo-lixo: Int e Car são usados pelo kit e pela Resistência Forte, e a tensão furtivo/arqueiro × caster é uma escolha de build legítima. Não é dump-stat.
- **Atena com 4d6 PV (2º maior do jogo) — revisado e MANTIDO.** Atena é o caster tático/buff/defesa com pouco dano bruto; a Hécate é o canhão de vidro (2d6) de dano alto. A diferença de resistência é o trade-off entre os dois arquétipos, não um desbalanço.
- **Paridade Ímpeto (guerreiro) × PM (caster) — mantida de propósito.** Guerreiros regeneram Ímpeto em combate (sustain); casters têm pool grande mas recarregam em descanso (burst). O descanso curto já devolve 50% do PM entre lutas, então a assimetria não starva o caster. É a fantasia de cada arquétipo (gladiador que não cansa × mago que explode e raciona) — não unificar.
- **Coroa Vermelha (Ares/Marte):** mantida a invulnerabilidade total (momento épico), mas movida para 1×/dia e custo 40 Ímpeto, para não ofuscar os avatares dos Big Three (que não dão invuln total).
- **Onda de Morte (Hades):** ganhou piso — só mata alvos com PV ≤ 50%. Evita deletar um boss cheio num único teste de área; continua sendo a foice do deus da morte contra os já feridos.

## Balanceamento (auditoria de 2026-07 — passe "fora do eixo Destreza")

Primeira leva de ajustes de uma revisão geral de armas/armaduras/atributos. Foco: coerência e "cada opção interessante de usar", **sem** ainda mexer no eixo Des×For (que fica para um passe dedicado seguinte).

- **Alcances de arremesso — escada coerente.** Antes eram incoerentes (adaga, lança e tridente todos a 6 m; lança de arremesso a 20 m). Nova lógica por *quão dedicada ao arremesso* é a arma: adaga **9 m**; lança/tridente/machadinha **12 m** (haste ou arma de mão jogada, não dedicada); lança de arremesso **20 m** (dedicada, segue rainha); funda 30 m. Veles ainda soma +3 m.
- **Xifos ganhou identidade.** Espada curta e gládio eram idênticos (1d6/leve), mas só o gládio tinha propriedade ("formação"), deixando o xifos estritamente dominado. Xifos agora tem **ágil** (ataca mesmo após Correr) = a lâmina móvel do escaramuçador, contraste com o gládio de linha.
- **Armas de fogo trazidas ao patamar dos arcos.** Eram dado duplo (2d6–2d10), ofuscando o arco. Agora single-die faixa-arco: pistola **1d8** (oculta, 1 mão), rifle **1d12**, espingarda **2d6** cone, SMG **1d8**/tiro, fuzil **1d10**/tiro. Identidade passa a ser cadência/capacidade/ocultação + freio da munição (balas de bronze 5×), não dano bruto.
- **Estilo novo: Pistoleiro — Fogo e Pólvora.** Preenche o vazio de estilo para armas de fogo (Sagittarius cobre arco/besta). Arquétipo oposto ao Sagittarius: móvel e de perto (recarga livre, saque rápido +1d6 em movimento, akimbo, descarga em 3 alvos no Mestre) vs. o arqueiro parado que mira longe. **Único estilo sem ancestral afim** — pólvora não corre no sangue, só se aprende no mundo mortal (background/treino). Reforço temático deliberado.
- **Demeter/Ceres: +2 Int, +1 Des** (era +1/+1). Corrige o único chassi fraco dos dois lados (só +2 de atributo *e* 3d6 de PV). Sobe ao nível das pares 3d6 (Hefesto/Dionísio/Afrodite = +3 total) reforçando o que ela é: conjuradora/suporte de Int, sem inflar PV.

## Balanceamento (auditoria de 2026-07 — eixo Destreza × Força)

Segundo passe. Diagnóstico refinado: a ofensa **já** estava razoável (arremesso = Força pelo braço; tiro = Destreza pela mira — divisão que já existia de fato, só não estava dita). O que inflava a Destreza estava **fora da ofensa**: AC e iniciativa. Consertando esses dois, o eixo se equilibra sem reescrever armas nem magias.

- **Escada de armadura desinvertida.** Antes, um Des alto de armadura leve chegava a AC 18, ≥ placa (17), sem penalidade — a armadura mais pesada dava *menos* retorno. Correção em três eixos combinados (só o teto ou só o bônus não resolvia):
  1. **Teto de Destreza por categoria:** Leve conta até +3, Média até +2, Pesada não conta.
  2. **Bônus retrabalhados por faixa** (sem sobreposição): Leve +1..+3, Média +4..+5, Pesada +7..+8 (placa/panóplia completa subiu a +8).
  3. **Preço por categoria:** Média e Pesada dão **desvantagem em Espreita** (barulhentas); Pesada ainda −1,5 m. A Leve não custa nada — é o que a salva de virar lixo (o furtivo veste leve de propósito).
  - Resultado (item topo de cada faixa): teto de AC **Leve 16 / Média 17 / Pesada 18**. A maior AC volta a ser do tanque, e é a **única** rota de AC alta para quem tem Des baixa (a Média com Des baixa dá 13–15). Cada faixa serve um build distinto por *nível de Destreza*, não só pelo teto.
  - **Nomes retematizados** (fora do registro D&D): panóplia hoplita, peitoral de bronze, lorica hamata/segmentata, linotórax, pele de fera, couro tacheado — bronze celestial/ouro imperial reservados ao topo de cada faixa.
- **Iniciativa deixa de ser monopólio da Destreza — via Instinto.** Quem é **treinado na Habilidade Instinto** pode usar Int no lugar de Des na iniciativa. Gate por investimento (custa um slot de Habilidade) e temático (ler a briga chegando, não reflexo puro). Não cai no colo de todo caster; o Des-build segue rápido como sempre. Descartado o "Des ou Int sempre" (o autor achou que não fazia sentido dar de graça).
- **Panteão mantido temático.** O viés de Des (Hermes +3, Hades/Apolo +2...) reflete identidade, não desbalanço — com AC e iniciativa consertadas, o build de Força já fica atraente para Ares/Poseidon/Hefesto. Não se reabriu a Parte I/III dos Poderes.

> **Ainda fora do escopo, por escolha do autor:** retoques em armas pesadas (machado/maça) e a revisão da Coroa Vermelha (invulnerabilidade do Ares).

## Limpeza de armas exóticas (2026-07)

Corte das armas que destoavam do cenário greco-romano:

- **Removidas:** **Sai** e **Taitai** (leves, de origem okinawana/incerta); **Tonfa** (especial, okinawana); **Cimitarra** (pesada, persa/oriental — além de **redundante** com o kopis, a espada curva grega que o sistema já tem).
- **Renomeada:** "Bastão de combate (bo)" → **Bordão** (o objeto é universal; só o nome "bo" era japonês). O "Bastão" curto de 1 mão foi mantido — são armas distintas (baton × bordão de duas mãos).
- **Ripples ajustados:** o estilo **Dimachaerus** deixou de listar sai/taitai (usa adaga/gládio/xifos); no Bestiário, as "cimitarras" da **Campe** viraram **kopis** (lâminas curvas gêmeas), incluindo o drop.
- **Mantidas por opção do autor:** as medievais-europeias (espada longa, espada de duas mãos, martelo de guerra, morning star, machado de batalha) — anacrônicas, mas staples de fantasia aceitos. Se um dia quiser purismo total, é o próximo alvo natural.

## Estrutura do turno — reskin temático + Rompante (2026-07)

Objetivo do autor: o turno não podia **ler** como D&D (ação/reação/movimento), mas **sem** perder a rigidez cíclica (que é gramática tática universal, não marca de D&D — tirar viraria "festa"). Solução em duas camadas:

- **Reskin de vocabulário** (mesma mecânica, nome do universo): ação principal → **Feito**; movimento → **Deslocamento**; reação → **Reflexo**; ataque de oportunidade → **Bote**; ações livres → **Gestos**; rodada → **assalto**. Para não reescrever todas as magias/estilos/monstros (que dizem "1 ação", "reação"), o Livro do Jogador 8.2 traz uma **nota de equivalência** ("onde disser 'ação', leia Feito", etc.). Propagar os termos por todo o corpo do texto fica como tarefa futura opcional.
- **Rompante** (elemento estrutural novo, a "cara de PJ"): 1 por turno, grátis, o instinto de batalha do semideus (TDAH-como-superpoder, canônico no Rick). Menu: Improvisar / Provocar / Firmar-se / Rompante de Domínio. **Nunca é um segundo ataque** — é textura heroica, contida, sem recurso acumulável, para não desestabilizar o balanço de dano nem os estilos. O autor notou que estruturalmente ele "rima" com a ação-bônus do 5e (shape inevitável de um beat grátis por turno); aceito como solução provisória — **fica aberto para trocar** se surgir algo mais autoral.

## Rompante de Domínio por deus + Afrodite + espingarda (2026-07)

- **Rompante de Domínio por ancestral.** Evolução do Rompante genérico: cada deus tem um Rompante-assinatura que ocupa a vaga da antiga "Faísca do Domínio". Tabela dos 11 gregos **+ os menores/romanos exclusivos** (Hécate, Hipnos, Íris, Tique/Fortuna, Eros/Cupido, Terminus, Belona) no Livro do Jogador 8.2.1; romanos herdam o par grego; Sangue Plural/Bênção/mortais definem com o Mestre. **Guardrail deliberado:** todos são efeitos pequenos (±1, nudge, utilidade), grátis, 1/turno, nunca um ataque a mais. É o que dá "cara de PJ" ao turno sem inflar dano nem economia de ação.

## Revisão geral (2026-07)

Passe de conferência de tudo que a auditoria de 2026-07 mexeu. Achados e o que foi feito:

- **[CORRIGIDO] Provocar eclipsava os Rompantes de Domínio.** O Provocar genérico dava Abalado (desvantagem) — muito acima dos ±1 por deus, então ninguém usaria o do próprio deus — e ainda estava com "teste de Carisma" sem DC. Rebaixado para **−1 no próximo ataque do alvo contra você** (sem rolagem, mesmo patamar dos de Domínio). Agora Provocar é a opção "banter" universal e os de Domínio são as versões temáticas — todos no mesmo nível.
- **[CORRIGIDO] Nota de equivalência ampliada** para cobrir "ação livre/grátis → Gesto" (usada pelo estilo Pistoleiro e por fichas de monstro).
- **[CORRIGIDO] Ficha de personagem** atualizada: iniciativa "(ou Int, se treinado em Instinto)" e um lembrete de **Turno** (Feito/Deslocamento/Rompante/Reflexo) nos Lembretes de mesa.
- **[CORRIGIDO] Empilhamento de "2× por turno".** Havia várias fontes de ataque dobrado (Ares Frenesi, Hermes Velocidade dos Deuses, Afrodite Dança da Lâmina, estilo Dimachaerus) sem regra de acúmulo — pela leitura crua, dois multiplicadores passivos viravam 4 golpes/turno de graça (Dança + Dimachaerus a partir de ~nv15). Diagnóstico: **não escala com o nível** (ataque extra só vem de features destravadas, não de progressão embutida); o problema era só a **multiplicação** de multiplicadores. Regra adicionada em 8.2 ("Ataques extras não se multiplicam"): **vale o maior** — nunca soma nem produto. Gatilhos pontuais dos estilos (1×/rodada, ao derrubar) valem por cima; Feitos-inteiros-a-mais do Hermes (Velocidade dos Deuses/Mercurial) são a exceção proposital, mas os ataques dentro de cada Feito seguem a mesma regra. Optou-se por "vale o maior" (e não "+1 por fonte") para evitar builds absurdas.
- **[CIENTE — intencional] Rompante é buff só dos heróis.** Monstros não têm Rompante; um grupo de 4 ganha um ±1 coletivo por rodada. É de propósito (heróis são especiais), e o efeito é minúsculo — o Mestre aperta a dificuldade um tico se sentir. Sem mudança.
- **Verificado OK:** README sem referências velhas; teto de AC da pesada (placa +8 + escudo) sobe só +1 vs. o que já existia; Vênus herda as Escolhas novas de Afrodite; nenhuma referência órfã às armas removidas nem à antiga "Faísca do Domínio".
- **Afrodite — fim do eixo-chicote, charmspeak como identidade.** O kit marcial afunilava no chicote (3 de 7 Escolhas) e era fora do cânone (Piper luta de adaga + charmspeak, não de chicote). Trocas: `Perícia com Chicotes` (nv1) → **Voz Encantada (Charmspeak)**; `Chicote Relâmpago` (nv10) → **Dança da Lâmina** (adaga finesse 2×/turno). `Chicote de Espinhos` (nv3) fica como a opção-chicote de sabor. **Afinidade de estilo removida** (era Retiarius): a arma de Afrodite é a voz, não uma escola de gladiador — ela aprende estilos só por treino, sem o de graça na criação.
  - **Coerência da charmspeak (alerta do autor):** a Voz Encantada é só o **canal** (entregar charme/medo/comando pela voz, à distância; alvo precisa ouvir e entender), **sem conceder vantagem**. Assim ela *habilita* o resto do kit em vez de anular Língua do Amor / Beleza Inescapável / Criar Simpatia (que dão a vantagem) ou os efeitos de toque/beijo (Beijo que Cura continua toque). Vênus herda tudo pelo "idêntico a Afrodite".
- **Espingarda.** Era a única arma de fogo a dar dano **cheio** a vários (2d6 × 3 alvos), pisando no AoE das magias. Agora: **alvo principal 2d6; até 2 vizinhos no cone levam metade (1d6)** — identidade de dispersão preservada, sem o abuso.

## Desambiguação de descrições de poderes (2026-07)

Passe de redação sobre **todas** as habilidades usadas pelo jogador (Livro dos Poderes inteiro + Estilos/armas do Jogador). Objetivo do autor: descrições **certeiras**, sem interpretação aberta. Nada de mecânica nova de balanceamento — só tornar explícito o que estava implícito. Três convenções, aplicadas de ponta a ponta:

1. **Condição solta → termo canônico da 6.5 + glosa curta.** "Perde a próxima ação" vira "fica **Atordoado** (perde o próximo Feito)"; "prende" vira "**Restrito** (escapa gastando 1 Feito)"; etc. A glosa evita obrigar consulta constante ao quadro de Condições.
2. **Custo de ação em toda habilidade ativa.** Prefixo **Feito** / **Reflexo** / **Gesto** na célula de efeito (magias de ritual/crafting recebem "(fora de combate)", que já implica não ser Feito de turno). Tira a inferência "isso deve custar uma ação".
3. **"Bloqueia 1 ataque" definido.** Ataque defensivo pontual (Controle Parcial Ventos/Água) = **Reflexo** que anula 1 ataque. **Escudos sustentados** (concentração `[C]` ou construídos — Escudo Aéreo, Redemoinho Defensor, Escudo Vulcaniano, Barreira Mágica de Terminus) anulam **1 ataque por rodada automaticamente** (a concentração/construção já pagou o custo). Racional do autor: a maioria deve gastar Reflexo, mas escudo que fica girando/de pé anula sozinho.

Sub-regras da mesma lógica: **"perde N turnos" = Atordoado por N turnos** (não trava total — Paralisado/Inconsciente ficam para travas de verdade); **"paralisado" usado para admiração/visão/medo** virou Atordoado ou Fascinado (Paralisado real dá crít-automático no corpo a corpo, punição grande demais para esses efeitos); **"invulnerável" = imune a dano**; **"vulnerável" = próximo ataque contra ele é crítico automático**.

**Lacunas fechadas** (efeitos que cobravam custo sem dizer o que faziam): empurrão padrão = 3 m; Convocação de Tempestades (Zeus) 8d6/raio 30 m; Anjo do Olimpo "se rende" = não ataca por 3 turnos; Flecha de Doenças (Apolo) ganhou 4 níveis com efeito mecânico; Aquecer Metal (Hefesto) 2d6 fogo/turno + −2 AC; Domínio Elemental Avançado (Hécate) alcance/duração; Profundezas Despertas (Poseidon) = 1d6 criaturas hostis aos inimigos (stats por 7.6). **Correções de força que já eram exageros:** Soco de Expulsão (knockback 30 m→6 m), Lâmina e Toque do Estígio (paralisia 1-7 turnos sem teste → save + Paralisado 1d4), Charme Múltiplo (ganhou teste de resistência). **Reconciliações:** Toque Ardente e Manto Perolado marcados `[C]` (a 7.3 já os citava como exemplos de concentração); flecha **Sônica** deixou de redefinir "atordoado" ao contrário da 6.5.

Duas regras nasceram deste passe (fechavam buracos, não inflam poder):
- **Avaria de armadura (Jogador 8.5.7).** Efeitos que danificam/derretem armadura, cerco, ou crítico (opção narrativa) dão **−1 no bônus de AC** por avaria (acumula; 0 = inutilizada). Conserto: **Soldar Brecha** (Hefesto) 1d8 em combate, ou ferreiro fora de combate; néctar/ambrosia não consertam metal; escudo e AC de magia não sofrem avaria gradual. Motivo: o Soldar Brecha citava "AC perdida" sem que existisse regra de perder AC — ficava órfão. Agora dá nicho a Hefesto ("consertar sob fogo").
- **Reflexo da sorte (Tique).** Os poderes reativos da Tique (reroll, crítico forçado, trocar sortes, esquiva) usam Reflexo, mas **não gastam o Reflexo normal da rodada** (1/rodada à parte, respeitando custos/limites). Sem isso, a fantasia de "mexer no acaso o tempo todo" morreria consumindo a única reação da personagem.

## Revisão completa + cânone (2026-11)

Leitura de ponta a ponta dos três livros, ficha e aventura. Decisões do autor nesta rodada:

- **Cânone corrigido:** Bianca di Angelo não usava pistola (era Caçadora, de arco) — nota de armas de fogo reescrita (o Pistoleiro é licença do sistema); Frank é descendente distante de Poseidon (Periclímeno), não neto; as lâminas-anel são as **sicas da Meg McCaffrey** (Deméter), não "espadas de Nova Roma"; Reyna vira Caçadora em *A Tumba do Tirano*; Empousai têm perna de **jumento**; Festus é autômato do chalé de Hefesto; Tifão caiu quando Poseidon se juntou aos Olimpianos (Hades não é Olimpiano); profecias de missão são em 2ª pessoa; verso quebrado da Profecia dos Sete consertado. **Mantido por decisão do autor:** Belona sem par grego (dito no cânone); a ave de Afrodite é **só a pomba**.
- **Bronze celestial não fere mortais** (atravessa); **ouro imperial fere todos**.
- **Origens raras (Jogador 4):** filhos dos **Três Grandes** só com aval do Mestre, máx. 1 por grupo, com *Faro de Poder*; **Filho do Fogo** (imunidade total a fogo, à la Leo) só por concessão ou 1 no 1d100 — a herança nv 13 de Hefesto virou *Pele de Forja* (imune só a fogo comum).
- **Hera/Juno** aceitam heróis de qualquer gênero e linhagem (Percy, Jason); só **relutam com filhos de Zeus/Júpiter** (Termo mais duro). **Minerva** só tem rancor de Roma antes da devolução da Atena Partenos. **Netuno** mantém o kit naval, mas é mau agouro em Roma.
- **Hades × Plutão separados:** riquezas e gemas amaldiçoadas (Hazel) foram para Plutão; Hades ganhou morte/sombra (Sentir a Morte, Legião de Ossos, Chamar as Fúrias, Ouvir os Mortos, Salvo-conduto de Caronte).
- **Apolo:** sai "o futuro escapa pela boca" (quem profetiza é o Oráculo); entra a **Maldição em Versos** (Escolha nv 3), com efeito mecânico e de interpretação.
- **Hipnos:** o Avatar não ressuscita mais (morte é de Tânatos) — virou *Irmão da Morte* (puxa para o sono quem falharia o 3º Teste das Moiras).
- **Estilos afins:** Hades/Plutão → **Veles** (Nico luta com uma espada só); Deméter/Ceres → **Dimachaerus** (Meg).
- **Magia com dois modos (Jogador 7.8):** **ataque mágico** (d20 + mod PM + BDP vs. AC) para raios/projéteis/toques; **resistência** (alvo vs. DC de magia, metade do dano em área) para áreas e controle. Falha de magia (7.5) só no d20 do conjurador. **Armas conjuradas** contam como dominadas.
- **CDs fixas eliminadas:** 104 CDs numéricas dos Poderes viraram "(DC de magia)"; poderes especialmente difíceis usarão "DC de magia +2". Armas e estilos usam **DC marcial** (10 + mod da arma + ½ BDP).
- **Monstros ganharam bônus por Tier** (ataque +4/+6/+8/+10; resistência +2/+3/+4/+5 somado ao mod). Antes não havia regra nenhuma para monstro atacar ou resistir.
- **Recursos:** descanso curto **até 2 por dia**; refeição cura 1× por descanso longo; truques que davam Ímpeto ilimitado viraram 1× por descanso longo.
- **Lacunas fechadas (Jogador 6.3.1/6.5/7.1/7.4):** duas armas, agarrar, cobertura, flanquear, tiro adjacente, alcance longo, dano desarmado, requisito de For, condições Invisível/Vulnerável/Imobilizado/Petrificado, durações em rodadas, "encontro = combate", tipos de bônus, stats de invocação (com ataque e "invocação maior").
- **Balanceamento:** controles sem teste ganharam teste (Flecha Cômica, Voz do Trovão, Forjar Algema, Invocação de Vinhas, Domínio das Rosas, Grito de Guerra); Dança da Lâmina virou ativação 1×/combate; Frenesi Compartilhado limitado a 2 aliados; Flechas Múltiplas a 4 alvos distintos; Lança Dado = d20 + nível; Canção Hipnótica +1 alvo por 5 PM (máx. 4); Exército de Zumbis = horda como 1 invocação; custos alinhados (Cura Profunda 15, Manto Perolado 25, Escudo Sombrio 20); magias fracas de nível alto reforçadas (Invocação de Raio 6d10, Inverno Eterno 4d6, Tsunami/Convocação 10d6). **Chassis:** Poseidon +2 For/+1 Des, Belona +2 For/+1 Des, Hipnos +2 Int/+1 Car, Tique +2 Car/+1 Des, Terminus +3 Int.

## Progressão, cardápios e centralização (2026-11)

- **Progressão sem níveis vazios:** BDP sobe a cada 4 níveis (+2 a +6); níveis 8, 12 e 19 dão **Aprimoramento**. Aprimoramento e flex usam **um cardápio só** (Jogador 5.3): Escolha, Habilidade, atributo, Estilo novo ou o **Vínculo** do deus.
- **Rituais (Jogador 7.9):** magias só de fora de combate não ocupam slot — o herói conhece todas as do seu deus. Assim utilidade não disputa vaga com combate.
- **Truques:** os 3 de nv 1 vêm de graça no nv 1 (são sabor).
- **Meta de cardápio:** todo deus tem **≥9 Escolhas** (o jogador pega 6 + Aprimoramentos, então há escolha de verdade) e **≥10 magias de combate**, com opção no nv 1 e no nv 20. Antes, a maioria tinha 7 Escolhas para 6 vagas, e Íris tinha 6 (zero escolha).
- **Reformas de identidade:** Hermes = ladrão, estrada e movimento (sem sono, que é de Hipnos — não emprestar arquétipos); Hipnos = sono 1×/combate sem restrição de barulho/sol + **exaustão como arma** (some no fim do combate, máx. 3) + Lete; Íris = luz, suporte e **Juramento do Estige** (mitologia, não exceção do cânone); Hefesto = tabela de **Forja mágica** + autômatos com stats + Colosso de Bronze genérico (não o Talos). Deméter ganhou **Terra Viva** (cria a vegetação de que depende). Guerreiros entram em combate com Ímpeto ≥ nível + mod For.
- **Guerreiros e estilo afim:** Ares/Marte/Belona têm 2 estilos, mas só **um** é afim (o jogador escolhe na criação). Descartados: os dois acelerados (forte demais — o patamar Mestre é o maior salto de dano) e nenhum acelerado (deixaria o guerreiro atrás dos outros deuses).
- **Karpos Leal é Vínculo, não Escolha:** opção de Aprimoramento, decisão do jogador; o Mestre só ajuda a encaixá-lo na narrativa. Invocação de 10 min, não companheiro permanente.
- **Centralização (pedido do autor):** cada assunto num lugar só. Origens raras (Três Grandes, Filho do Fogo, Sangue Plural) reunidas na seção 4; progressão inteira na tabela 5.2 + 5.3; DC marcial junto das propriedades de arma (8.4.2-b). Ao criar regra nova, expandir a seção que já trata do tema.

## Revisão de texto, Dionísio/Baco e Tique (2026-12)

- **Texto.** Reescritos os parágrafos de abertura de todos os deuses e Bênçãos, os textos de clima dos estilos e boa parte do bestiário. Saíram as fórmulas "X é tal coisa; você é tal outra", "não é só X, é Y" e as frases de efeito no fim de cada parágrafo. No lugar entraram fatos do cânone (Sr. D e o castigo do vinho, Hazel e a maldição da riqueza, Juno trocando Percy e Jason, Nico e Cupido, Terminus guardando Nova Roma, Bob no Tártaro). **Convenção daqui em diante:** texto de clima descreve o que o personagem vê e faz, sem antítese e sem moral no final.
- **Dionísio.** *Pâmpano Total* (nv 5) era melhor que a herança de nv 20 (confusão em área por 2 turnos): virou raio 3 m, 1 turno, 1× por combate. *Transformar em Golfinho* tirava um inimigo da luta no nv 3 sem novo teste: foi para o nv 7, só humanos e semideuses, com teste repetido a cada turno. *Loucura Sagrada* ganhou teste no fim de cada turno. *Espelho do Caos* passou a dizer o que "inverter atributo" faz. O truque *Vinho Personalizado* curava sem limite e era melhor que a Escolha *Conjurar Vinho*: o truque virou só sabor e a Escolha cura 1d8 + mdc. *Toque do Pâmpano* ganhou custo (Gesto).
- **Baco.** *Transformar em Pantera* acompanha o Golfinho. "Hera Sagrada" virou *Trepadeira Sagrada* (o nome confundia a planta com a deusa) e "Cultivo Báquico" virou *Iniciado dos Mistérios*.
- **Tique.** *Caos Cósmico* (nv 20) não fazia nada: rerrolar todo mundo de forma obrigatória mantém as mesmas chances. Agora aliados criticam com 18-20 e inimigos erram criticamente com 1-3. *Caminho do Improvável* garantia 11+ em todo d20 por 5 turnos: caiu para 3 turnos, 1× por combate, e o valor invertido não conta como natural. *Trocar Vidas* foi reescrita (o texto antigo não dava para aplicar). *Avatar de Tique* e *Olhar do Destino* ganharam custo de ação. *Trocado Mágico* gera só dinheiro mortal (dracmas grátis quebrariam a economia).
- **Ares.** O Rompante *Rosnado* era igual ao Provocar genérico. Agora pune quem ataca outra pessoa que não o filho de Ares.
- **Bugs.** Tabela de erro crítico, resultado 98, mandava rolar 3d20 numa tabela de d100. Titã Menor citava "Krios", que é o Crio dos Quatro Pilares. A aventura-exemplo dizia usar só Tier 1 (a Empousai é Tier 2), a profecia dela estava no imperativo e a conta de XP não chegava ao nível 3 (clímax subiu para 75% do salto). Exemplos de profecia do Livro do Mestre 8.1 e 8.5 agora estão em 2ª pessoa, como manda a regra, e o verso da traição corresponde ao original.
- **Cânone.** Titãs derrotados se desfazem e voltam ao Tártaro, como qualquer monstro. Ciclopes não são todos burros (Tyson). Empousai servem a Hécate.
- **Repositório.** `campanhas/` fica ignorada no git, exceto a aventura-exemplo.

## Traço de Sangue, Três Grandes, Tique e Dionísio (2026-12)

- **Traço de Sangue.** Ares já tinha uma mecânica própria (o Ímpeto) e era o único deus que jogava diferente no turno a turno. O resto tinha heranças passivas e magias de dano parecidas. Cada deus passa a ter um **Traço de Sangue**, ativo desde o nv 1 e usado em quase todo turno. O nome não é "Dom" porque *Dom do deus* já é a Habilidade de criação (Jogador 2.3). Filhos romanos herdam o Traço do par grego. Já têm Traço: Zeus, Poseidon, Hades, Tique e Dionísio. Faltam os outros deuses.
- **Três Grandes.** Ganharam uma explicação no Jogador 4.1 (os filhos de Cronos que dividiram céu, mar e Mundo Inferior) e uma **rolagem** opcional: 01–03 no 1d100, depois 1d6 para o deus. Uma tentativa por personagem, separada das de Filho do Fogo e Sangue Plural, e o resultado é definitivo nos dois sentidos. Os filhos deles são mais fortes de propósito, e pagam com Faro de Poder, Olhos do Olimpo e o limite de 1 por grupo.
  - **Zeus — Carga:** acumula Cargas acertando com metal ou eletricidade e as solta como dano extra, arco entre alvos e choque de resposta. É o deus do golpe que explode.
  - **Poseidon — Maré:** fica mais forte quanto mais água tem à mão (3 níveis), e a herança *Vontade da Água* (nv 5, no lugar de *Cura das Águas*) leva a água para onde a luta está. É o deus que escolhe o terreno.
    - *Revisão:* a primeira versão só dava bônus passivos (PM mais barato, +1 AC, regeneração) e o jogador não decidia nada no turno; ficou um deus de controle e defesa, e o Percy do cânone usa a água de mil jeitos. Agora a Maré gera **Ondas** (como as Cargas de Zeus), gastas em dano (*Golpe de Onda*), empurrar ou puxar (*Correnteza*), mobilidade (*Surfe*) e proteger a si ou a um aliado (*Muralha d'Água*). Saiu o +1 AC da Maré 2; a Maré 2 passou a deixar o Golpe de Onda em d8. Ganho parecido com o de Zeus: até 2 por turno com água por perto, 1 no seco.
  - **Hades — Almas:** cada criatura que cai perto vira recurso para curar, erguer um zumbi ou espalhar medo. Fica mais forte conforme a luta avança. *Passo de Sombra* entrou no nv 3 (*Respiração Subterrânea* foi para dentro de *Visão Noturna*).
  - Truques sem uso (*Toque na Nuvem*, *Espuma Dançante*, *Aroma do Sal*) viraram truques com efeito (*Ler o Céu*, *Roupa Seca*, *Água Limpa*). Netuno passou a substituir *Roupa Seca*.
- **Tique — Fichas de Sorte.** Antes, quase tudo era um reroll do próprio dado 1× por descanso, e a deusa não fazia nada na maior parte dos turnos. Agora ela começa cada luta com Fichas e ganha mais com cada 1 ou 20 natural por perto. As Fichas servem para refazer o d20 de qualquer um (aliado ou inimigo) ou para somar/subtrair 1d6. Entrou a magia de dano de nv 1 *Acidente*, *Reroll Suplicado* virou *Súplica ao Acaso* (gera Ficha) e as heranças de nv 3, 7 e 13 passaram a alimentar o sistema. O "Reflexo da sorte" ficou só para Crítico Forçado, Trocar Sortes e Esquiva Imprevisível.
- **Dionísio — Delírio.** Falhar contra um poder dele ou levar um golpe do Tirso acumula Delírio. Com 3 Delírios, o alvo fica Confuso. Com um Gesto, ele converte os Delírios em dano psíquico, o que resolve a falta de dano do deus. *Roda da Bacante* (a dança) ficou precisa: o alvo perde Feito e Reflexo por um turno e depois fica imune até o fim do combate, para que não dê para prender um chefe dançando a luta toda. *Festa Eterna* dá imunidade a quem passar no teste. *Loucura Passageira* virou 1× por combate. *Aroma de Uva* virou *Videira Rápida*, e o *Aroma de Mirra* de Baco ganhou efeito.
- **Condições.** *Encantado* e *Fascinado* foram separados (Fascinado perde Feito, Deslocamento e Reflexo e acaba com dano). *Confuso* ganhou uma tabela de 1d6 no lugar de "o Mestre decide".
- **Padrão de texto dos poderes** (Poderes, "Como ler este livro"): ação, limite, alcance, alvo, teste, efeito e duração, com o custo na coluna própria. Sem alcance escrito, o poder é pessoal ou de toque; sem duração escrita, é instantâneo.

## Traços dos outros deuses e bestiário padronizado (2026-12)

- **Todo deus de linhagem tem Traço de Sangue.** Atena: *Plano* (move aliados, dá vantagem, protege). Apolo: *Luz* (acertos e curas geram Luz, que vira dano radiante, cura de passagem ou ofuscamento). Afrodite: *Afeto* (conquista o inimigo aos poucos; ferir quem você conquistou desfaz o Afeto). Hefesto: *Sucata* (cata peças no cenário e monta gambiarra, petardo ou armadilha no meio da luta). Hermes: *Embalo* (só cresce se ele se mexer). Deméter: *Mudas* (não "Brotos", que já é o Rompante dela). Hécate: *Sintonia* (metamagia; *Sobrecarga Arcana* passou a gerar Sintonia). Hipnos: *Areia do Sono* (punir quem já está exausto). Íris: *Espectro* (uma cor por turno; as três seguidas liberam o arco-íris). Eros: *Ponta de Ouro e Ponta de Chumbo* (todo acerto de arco pode encantar ou repelir). Terminus: *Marcos* (fronteiras entre marcos travam o movimento). Ares, Marte e Belona continuam com o Ímpeto. Bênçãos não dão Traço.
- **Correções de equilíbrio.** *Absorção Solar* de Apolo curava 2d8 por turno e acumulava "buffer" sem limite: virou 1d8 com teto de PV temporários. *Escudo de Reflexo* de Atena anulava qualquer golpe a cada 15 PM: 1× por combate. *Escudo Vulcaniano* anulava um ataque por rodada durante uma semana: +2 AC e 1 anulação por combate. *Sede de Sangue*, *Berserker*, *Marca do Conflito* ("permanente até a morte"), *Frenesi de Combate*, *Instinto de Guerra* e *Sangue do Campo* ganharam gatilho e duração claros. "1× por encontro" virou "1× por combate" onde foi tocado.
- **Precisão.** Poderes sem alcance, alvo, duração ou tipo de dano ganharam esses dados (Afrodite, Apolo, Hermes, Deméter, Hécate, Eros e outros). *Lança de Luz Solar* e o arco das Caçadoras deixaram de falar em "criaturas das trevas" (mortos-vivos e criaturas do Mundo Inferior). A cura da Bênção de Héstia vale no início do turno e, fora de combate, 10 minutos perto do fogo contam como descanso curto.
- **Bestiário.** Todas as fichas seguem um formato só (Mestre 2.1): tabela de PV, AC, **Deslocamento**, Iniciativa, **Ataque**, **DC** e XP; **Resistência** já calculada; linha **No turno** dizendo quantos ataques o monstro faz e quais; dano com o modificador já somado. A **DC do monstro é 8 + Ataque** (12/14/16/18 por Tier). As DCs escritas nas fichas foram alinhadas a isso, exceto Leão da Neméia, Atlas, Cronos e Caríbdis, que são marcos da história. Ataques sem alcance escrito são corpo a corpo, com alcance pelo tamanho. Mercenário, Cultista e Senhor Mortal ganharam ficha completa (o Cultista tem regra de ritual com contagem de passos). Velocidades de viagem do Hipocampo e do Pégaso saíram do combate.
- **Decisões de "No turno"** (antes implícitas): Tier 1 faz 1 ataque, salvo Telequine; Lestrigões e Cavalos de Diomedes passaram a 2 ataques, como os outros Tier 2 do mesmo XP. Sopros, cuspes e explosões de Drakon, Drakon Maior e Hipérion recarregam a cada 2 turnos.

## Balanceamento de encontros (2026-12)

- **Método.** Um modelo simples em Python (fora do repositório) calcula, para cada monstro, a *vida efetiva* (PV ÷ chance de um herói da faixa acertar) e o *dano por rodada* (ataques do "No turno" × chance de acertar a AC típica dos heróis), e daí uma *ameaça* (média geométrica dos dois). Para o grupo, usa um grupo-tipo de 4 (Ares, Zeus, Apolo, Hécate): PV pelas regras de 2.4, atributo principal 18→22, BDP da tabela, arma 1d8 e uma estimativa do que Traço, estilo e magia somam. O dano dos heróis é a parte mais incerta; mesmo com +50% nele, as conclusões abaixo não mudam.
- **O orçamento antigo matava o grupo no topo.** Com 350 XP/herói no nv 16-20, o encontro "padrão" eram 4 monstros Tier 4 (~400 PV cada): o modelo dava 2 a 3 vezes o PV somado do grupo em dano recebido. No nv 11 (primeiro da faixa Tier 3), um padrão custava ~100% do PV do grupo; no nv 5 (último da faixa Tier 1), só 13%. A causa é o orçamento fixo por faixa enquanto os heróis crescem nível a nível, e o PV dos monstros que salta muito mais que o dos heróis de um Tier para o outro.
- **Novo orçamento por nível** (Mestre 2.4), resolvido para fácil ≈ 15%, padrão ≈ 30%, difícil ≈ 50% e mortal ≈ 75% do PV somado do grupo. Na prática: Tier 4 é **chefe do grupo inteiro**, não tropa. A nota antiga "no nível alto, prefira massa" foi trocada por "cerque o chefe Tier 4 com Tier 3".
- **XP de monstros fora da curva** (ameaça × XP mediano do Tier): Telequine 20→30, Dracaenae 30→55, Ciclopes 30→65, Lestrigões 35→55, Cavalos de Diomedes 35→60, Fúrias 65→90, Cila 350→450, Cultista 35→20. Gegêneris faziam 6 socos de 2d4 + 3 por 25 XP: mantêm os 6 socos (um por braço), cada um de 1d4 + 3, por 60 XP. Skolopendra estava acima da faixa do Tier 3 (280): 4 ataques e 200 XP. Sereias, Medusa, Basilisco, Cetos e Senhor Mortal ficam com XP "caro" de propósito: tiram heróis da luta com um teste (petrificar, engolir, encantar), o que o modelo de dano não mede.
- **Poderes de dano estão alinhados.** O dano por nível e por PM fica parecido entre os deuses (nv 1: 5-7 por 3 PM; áreas de nv 13: ~27 por 35-40 PM). Os Três Grandes ficam um pouco acima, como planejado. O XP de batalha segue como complemento: o ritmo de nível continua vindo do XP de Jornada.

## Traços em grupo contra chefe solitário (2026-12)

- **O problema.** Com o novo orçamento, o encontro típico do nível 16 a 20 é **um** Tier 4 contra quatro heróis. Os Traços somam: Delírio (Tirso dá Delírio sem teste, e 3 Delírios = Confuso), Pálpebras de Hipnos (Inconsciente, fora do limite de 1× por combate), Pedido de Afrodite (teste com −3), Ponta de Ouro de Eros, Apertar de Hécate (DC +2) e Refazer de Tique em cima da resistência que o chefe passou. Revezados, deixam o chefe sem jogar.
- **Fibra de chefe** (Mestre 2.1): Tier 4 e chefes solitários têm **Teimosia** (passa num teste falho 2× por combate; Titãs 3×; chefe de Tier 1 a 3, 1×) e **Não cede** (imune por uma rodada à condição de que acabou de sair). Preferimos uma regra no monstro a cortar cada Traço, que continuam bons contra bandos.
- **Tique.** Com Súplica ao Acaso (6 PM por Ficha, 2× por turno), as Fichas quase não acabam. Pelo modelo, gastar 2 Refazer por rodada nos ataques de um Tier 4 cortava cerca de 80% do dano dele. Agora, em d20 de **inimigos**, só 1 Ficha por rodada (2 com Avatar de Tique); nos d20 do grupo, sem limite. Fica em torno de 40%, ainda o melhor defensor do grupo, que é o papel dele.
- **Conferidos e mantidos:** Plano (Brecha a cada 2 turnos), Descarga de Zeus, Luz, Sintonia, Afeto, Sucata (Gambiarra limita +1 AC por criatura), Embalo, Mudas, Espectro, Marcos. Somados, os bônus de AC do grupo (Antecipar, Gambiarra, Azul, Marco, Escapada) dão +3 ou +4 numa rodada boa, e o chefe ainda acerta perto de 35% das vezes.

## Vida dos heróis frágeis (2026-12)

- **Hipótese que não se confirmou.** Achávamos que o conjurador ficava frágil demais no nível alto (cerca de 90 PV contra golpes de 25 a 35). O modelo diz o contrário: um golpe médio de Tier 4 leva cerca de 26% do PV de um filho de Hécate no nível 18, contra 34% de um golpe de Tier 1 no nível 3. A curva de vida acompanha a dos monstros, e um chefe Tier 4 sozinho leva perto de 2 rodadas focando nele, o mesmo que dois monstros de Tier 2 ou 3 nas faixas do meio.
- **O problema real eram os deuses de 2d6** (Hécate, Hipnos, Terminus). Pela regra de arredondar o número de dados para cima, 3d6 e 4d6 viram 2d6 por nível (média 7), e 2d6 vira 1d6 (média 4). Esses três tinham metade da vida de Ares e caíam em **1,6 a 1,8 rodadas** sob foco nos níveis 8 a 13, contra 2,3 a 3,8 dos outros frágeis. Hécate e Hipnos também não tinham nenhum poder de defesa (Terminus tem vários).
- **Mudanças.** Deuses de 2d6 ganham **1d6 + 1** por nível (média 5, como Apolo). Hécate ganhou **Véu de Névoa** (1 Sintonia, Reflexo: +2 AC contra um ataque) e Hipnos ganhou **Bocejo** (1 Areia, Reflexo: −2 no ataque de quem o ataca). Com isso, Hécate passa a cair em cerca de 2 rodadas sob foco no nível 8, 2,2 no 13 e 2,8 no 18: ainda o mais frágil do grupo, como cabe a um conjurador, mas não mais um ponto fora da curva.
- **Não mexemos** na vida geral nem nos PV dos monstros: o orçamento de encontros foi calculado sobre o PV do grupo, e subir a vida de todos deixaria os encontros fáceis.

## Economia de PM e cura (2026-12)

- **PM.** Comparamos a reserva (atributo × nível) ao custo mediano das magias das duas faixas mais altas que o herói tem. Soltando a melhor magia toda rodada em 75% das rodadas de um combate de 4 rodadas, a reserva dura **2 a 3 combates** do nível 3 ao 18 (1,2 no nível 1; 1,8 no 20, onde as magias finais custam 80 a 100 e são de 1× por dia). Com dois descansos curtos de 50% e a recuperação temática, o dia rende 5 ou mais combates. Folgado, mas sem ponto fora da curva: não mexemos.
- **Ímpeto.** O piso de início de combate (nível + mod For) renova o guerreiro a cada luta; só as manifestações de 30 a 50 dependem do descanso longo. Não mexemos.
- **Néctar e ambrosia** curavam **5d10 + 5** PV e PM fixos, por 5 dracmas: uma dose curava duas vezes o herói de nível 1 e cerca de 18% do herói de nível 18. Agora curam **2d10 + 2 × nível**: cerca de metade do PV no começo e um quarto no fim, sempre útil e nunca um "reset". As regras de dose seguida (a 4ª mata) continuam iguais.
- **Dia de aventura.** O Mestre 2.4 ganhou uma nota: 3 a 5 encontros padrão por dia com os descansos normais, e a pressão de recursos vem de negar descansos curtos, não de inflar encontros. Os descansos são generosos de propósito: o jogo quer heróis voltando à luta, não contando curativos.

## Assimetrias de propósito (2026-12)

- **Ouro imperial é mais forte que bronze celestial**, e fica assim: fere mortais e causa dano extra, como no cânone. Não é para equilibrar com o bronze.
- **Sangue Plural é muito forte**, e fica assim: é uma origem raríssima, que quase nunca aparece numa campanha. As reservas somadas de PM e Ímpeto são parte da graça.
- Revisões futuras de balanceamento não devem "corrigir" essas duas coisas.

## Auditoria de mecânicas inexistentes (2026-12)

- **Como foi feita.** Varredura dos três livros atrás de: termos de D&D (ação bônus, reação, Constituição, Sabedoria, perícias de D&D), condições citadas mas não definidas, referências a seções que não existem, poderes citando poderes que não existem, e fichas de monstro sem os campos do modelo. Os nomes de poderes e as referências de seção estavam certos.
- **Regras que eram usadas sem existir.** O Jogador ganhou a seção **8.7 Efeitos comuns**: tipos de dano, resistência, imunidade e **fraqueza**, PV temporários, terreno difícil, empurrar e puxar, queda, voo e nado, luz e escuridão, fôlego e afogamento, teleporte, e carregar alguém pelo ar. A **prata** entrou na tabela de materiais (os lobisomens dependiam dela).
- **"Vulnerável a fogo" virou "Fraqueza a fogo"** nos monstros. *Vulnerável* já era uma condição (próximo acerto é crítico) e significava outra coisa.
- **Monstros.** 42 fichas tinham efeitos vagos e ficaram precisas: venenos viraram *Envenenado* com dano e duração; "cai no chão" virou *Caído*; olhares ganharam alcance e a regra de lutar de olhos fechados; captura aérea, engolir, olho único, cabeças da Hidra, teia de Aracne, efeitos das cabeças de Tifão, Poder do Domínio do Titã Menor e cones sem teste ganharam regra. O "Bote" do Lobo de Lupa virou **Salto**, porque *Bote* é o ataque de oportunidade. As 55 fichas sem **Comportamento** (campo do modelo 2.1) ganharam uma linha.
- **Restos de D&D.** Estilos Murmillo e Veles ainda diziam "reação" e "ataque de oportunidade"; invocações diziam "2 ações"; Hipólito e Cronos tinham "ações extras". Tudo virou Feito, Reflexo e Bote.
- **Bênçãos.** Hera e Juno davam vantagem em "testes de liderança e diplomacia", que não existem: virou Lábia e Imposição. O bônus de Juno "em testes de proteção" virou +2 AC para quem ela defende. Vesta seguiu o texto já corrigido de Héstia. A *Leitura Tática* de Minerva ganhou efeito claro. O *Pagamento ao Submundo* de Plutão ganhou lista de favores.

---

> O registro completo das decisões de balanceamento/consolidação até a v1.0.0 (atributos, PM, Sangue Plural, Bênção, a rodada de refino de 2026-06, etc.) está na memória do projeto, fora do repositório.
