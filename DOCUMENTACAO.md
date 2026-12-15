# Lendas do Dragão Verde - Documentação técnica

**Versão da documentação: 1.1** (cobre as Fases A a G e a revisão visual integral). As seções marcadas como **\[gerada\]** (10 e 11) vêm direto do código por `gerar-docs.js`; não edite à mão. O restante é escrito à mão e fica em `docs-manual-1.md` e `docs-manual-2.md`.

## 1. Visão geral

- RPG medieval de fantasia, **single player**, em um único arquivo HTML5/CSS3/JavaScript, publicado como Artifact. Sem backend, sem multiplayer.
- Idioma: português do Brasil. Identidade visual: pergaminho, madeira e verde-floresta (tokens CSS em `:root`, com modo escuro).
- Fases entregues: **A** interface e criação de personagem; **B** atributos e progressão; **C** combate por turnos; **D** mapa e exploração; **E** inventário, equipamentos e economia (com refinamentos 0.6 a 0.8.5); **F** campanha narrativa, missões, diálogos ramificados, diário e progresso (Prólogo + Capítulo I).
- Pendentes: G integração final e capítulos seguintes (o Capítulo II permanece bloqueado após o Capítulo I).

## 2. Arquitetura do código

Um só arquivo, dividido por blocos comentados (`/* ===== ... ===== */`):

- **DADOS**: `ATTRS`, `ATTR_INFO`, `CLASSES`, `SKILLS`, `REGIOES`, `FUTURO`.
- **FÓRMULAS**: objeto `F`, **única fonte** das fórmulas de personagem.
- **ESTADO E PERSISTÊNCIA**: variável global `S` (personagem e campanha), objeto `Save`, `novoPersonagem()`.
- **PROGRESSÃO**: `efetivos()`, `Vida`, `ganharXp()`, `confirmarDist()`, `nivelUp()`.
- **COMBATE**: `CFG`, `ST`, `MON`, `MSK`, `SKC`, `ENC`, `ITENS` (derivado do catálogo), estado `C`, funções do motor e das telas `Lista`/`Combate`.
- **EXPLORAÇÃO**: `REGIOES`, `LOCS`, `NPCS`, `EVT`, `TES`, `TAB`, `AMB`, `VIG`, `efeitos()`, `explorar()`, `lutar()`, ilustrações `cena()`.
- **CAMPANHA (Fase F)**: `MISSOES` (5 missões principais), `CENAS` (cenas narrativas), `CAPS`, estado `S.camp`, `campReconciliar()` (avaliação de objetivos por predicados sobre flags/visitas/fixos/itens), `campIniciar/campConcluir/campDarRecomp`, `campIrObjetivo()` (navegação ao objetivo no mapa) e o Diário de campanha em `Diario()`.
- **INVENTÁRIO E ECONOMIA**: `CAT` (catálogo), `LORE`, `SHOPS`, `somaEq()`/`derivar()` (estatísticas efetivas), `addItem()`/`remItem()`, `equipar()`/`desequipar()`, `comprar()`/`vender()`, `transacao()`.
- **INTERFACE**: `Titulo`, `Criar`, `Jogo` (abas), `Vila`, `Pers`, `Mapa` (com Atlas de Eldoria), `Regiao`, `Loja`, `Inv`, `Diario`, `Bestiario`, `Menu`.

Princípios: (1) a interface não contém regras, só chama o motor; (2) nenhuma fórmula duplicada, tudo passa por `F` e `CFG`; (3) `S` é a fonte de verdade; no combate, `C.pl` é uma cópia temporária sincronizada com `S` por `sync()` após cada ação; (4) dados (monstros, habilidades, itens) ficam em tabelas, separados do código.

## 3. Estado do jogo e salvamento

- Chave de armazenamento: `ldv_save_v1`. Salva em LocalStorage (dentro de try/catch) a cada mudança relevante.
- Campos de `S` (versão 6): nome, cls, port, level, xp, pontos, attrs{str,dex,int,vit,agi}, hp, mp, gold, equip{slot: {id,uid}}, inv\[{id,q,uid?}\] (equipamentos têm `uid`), uidn, loja{} (estoques limitados), eco\[\] (últimas 40 operações), exp{} (exploração, ver 5b), regioes\[\] (legado da Fase A), cap, diario\[\], hist\[\], skills\[\], best{} (bestiário descoberto), temp (efeitos temporários; vazio por enquanto), camp{} (Fase F: `cap`, `mis{id:{st,obj,opt,ini,fim}}`, `escolhas`, `cenas`, `pago` (recompensas já concedidas — idempotência), `pendCenas`, `log`, `seq`), meta{} (Fase G: `id` da campanha, `criadoEm`, `atualizadoEm`, `seq`, `app`) e cb{} (combate salvo da Fase G, ou `null`). Em disco, `S` vai dentro de um envelope `{kind:"ldv-save",formato:1,schema:6,app,seq,salvoEm,checksum,dados}` (ver 5f).
- **Integridade**: `Save.valido()` exige classe existente, nome, nível >= 1, cinco atributos numéricos, ouro, vida e mana numéricos.
- **Migração** (`Save.migrar`): v1 para v2 acrescenta hist e skills; v2 para v3 cria `exp` (exploração); v3 para v4 converte inventário e equipamentos de nomes para ids e instâncias (`migrarInv`); v4 para v5 acrescenta `camp` (Fase F) via `campNormalizar`/`campDerivar`, que **preserva** uma campanha existente e, para saves antigos sem ela, deriva o ponto da história das flags já alcançadas (ex.: `cap1_fim` ⇒ Capítulo I concluído, com recompensas marcadas como já pagas para não duplicar); v5 para v6 acrescenta `meta`/`cb` (Fase G) e os reparos semânticos de `migrarInv` (slot incompatível devolvido ao inventário, arma de duas mãos sem mão secundária equipada, `uid`s únicos sem cópia entre inventário e slot, estoques negativos anulados) e de `campNormalizar` (missão concluída sem objetivos marcados tem os objetivos completados **sem** conceder recompensa). Também normaliza pontos, xp, atributos e ouro e limita vida e mana aos máximos efetivos. É idempotente, e saves antigos mantêm seus atributos originais.
- **Exportar/importar**: JSON em Base64 (menu), com a mesma validação e migração.
- Carregar um save nunca concede XP ou pontos (só leitura e normalização).
- Combate em andamento **é salvo** desde a Fase G (ver 5f): recarregar restaura o estado da batalha; recompensas já processadas (`C.pago`) nunca são repetidas.

## 4. Progressão (Fase B)

- **Atributos**: Força, Destreza, Inteligência, Vitalidade, Agilidade. Valores iniciais por classe na seção 11.
- **Atributos efetivos** = base + bônus de equipamento (`modsEquip`, hoje vazio) + efeitos temporários (`S.temp`). Todo cálculo usa `efetivos()`, nunca `S.attrs` direto.
- **Experiência**: `ganharXp(n)` soma o XP, sobe quantos níveis forem possíveis, guarda o excedente, concede 5 pontos por nível, restaura vida e mana ao subir, desbloqueia habilidades por nível e salva. O nível máximo é 50.
- **Distribuição de pontos** é uma transação: na tela, uma prévia (→) sem alterar `S`; `confirmarDist()` valida (inteiros, sem reduzir, sem exceder pontos livres), grava, e ao subir o máximo de vida ou mana o valor atual sobe o mesmo tanto. Cancelar descarta a prévia.
- **Vida e mana**: `Vida.dano/curar/gastarMana/recMana/atualizarLimites`; sempre entre 0 e o máximo.
- Painel "NÍVEL AUMENTADO!" aparece ao subir de nível, inclusive após combate.

## 5. Combate (Fase C)

### 5.1 Máquina de estados

`IDLE` (C nulo) → `INITIALIZING` → `PLAYER_TURN` / `ENEMY_TURN` → `VICTORY` | `DEFEAT` | `ESCAPED`. Ao aceitar uma ação válida, o estado passa a `ENEMY_TURN` imediatamente: isso bloqueia cliques repetidos e ações fora do turno. Os turnos dos inimigos rodam de forma síncrona até voltar ao jogador.

### 5.2 Iniciativa

Cada combatente: iniciativa derivada + 1d10. A ordem é ordenada de forma decrescente (desempate por Agilidade e depois o jogador). Depois, com chance `CFG.iniPrimeiro` (85%), o jogador é movido para a frente. A ordem é fixa durante a batalha; derrotados são pulados.

### 5.3 Sequência de um turno (igual para jogador e monstros)

1. Reduz recargas de habilidades em 1.
2. Remove status com duração 0 ou menos.
3. Processa dano periódico (veneno, queimadura, sangramento) e reduz a duração em 1.
4. Se estiver Atordoado: perde o turno e o status é removido.
5. Age (jogador escolhe; monstro usa a IA).

Efeito disso: duração N significa N turnos do próprio afetado. Defendendo e Protegido têm duração 0 e expiram no início do próximo turno do dono.

### 5.3.1 Resolução de um golpe (`resolver`)

1. Acerto = precisão do atacante + bônus - esquiva do alvo (- 10 se Lento), limitado a 5%-95%. Falhou: esquivado.
2. Imunidade ao elemento: dano 0.
3. Dano bruto com variação de ±10%.
4. Crítico (chance do atacante + bônus da habilidade, máx. 95%): bruto × 1,5, **antes** da defesa.
5. Enfraquecido do atacante: × 0,75.
6. Elemento: resistência × 0,5, fraqueza × 1,5.
7. Defesa: × 100/(100 + defesa do alvo); a defesa mágica é usada em ataques mágicos.
8. Defendendo × 0,5, Protegido × 0,7. Resultado arredondado, mínimo de 1. Dano periódico de status ignora defesa e elemento.

### 5.3.2 Reprodução animada (versão 0.4)

O motor continua síncrono: a ação inteira (jogador e inimigos) é resolvida de uma vez e cada linha do log guarda um **snapshot** (`s`: vida, mana e status de cada combatente após aquele evento) e um **evento** (`e`: tipo, atacante, alvo, valor). A interface reproduz o log linha a linha (`passo()`, 650-1050 ms por linha): a cada linha atualiza barras, números, status e dispara a animação do evento. Assim o jogador vê a vida cair exatamente na linha do dano, e nunca o resultado final antes da hora.

- Enquanto a reprodução roda, os botões de ação ficam desabilitados e `acao()` recusa cliques ("Aguarde a animação"). O botão **Pular animação** mostra tudo de uma vez.
- O painel de vitória/derrota e o aviso de nível só aparecem depois da última linha. A barra de vida do cabeçalho se atualiza no fim.
- Animações (CSS): barras com transição de largura, estocada do atacante, tremor e brilho no alvo, números flutuantes (dano, crítico, cura, mana, esquiva), pulso ao aplicar status, tremor do campo em críticos, flutuação ocioso das figuras, névoa animada e fundo por região. `prefers-reduced-motion` desativa as animações.
- O log agora é cronológico (mais novo embaixo, rolagem automática).
- Detalhe: a linha de derrota registra a vida em 0; a recuperação de 25% só aparece ao continuar.

### 5.4 Ações do jogador

- **Atacar**: Mago usa poder mágico e elemento Arcano; as outras classes usam ataque físico.
- **Habilidades**: validam posse, nível, mana e recarga. Dano = (ataque ou poder mágico) × pm + poder base. O campo `mult` do cadastro da Fase B **não** é usado no combate, para não aplicar Força ou Inteligência duas vezes. A recarga efetiva é cd + 1 (a decrementação ocorre no início do turno).
- **Itens**: consomem o turno e só 1 unidade por uso válido; bloqueados com vida ou mana cheia.
- **Defender**: recebe 50% menos dano até o início do próximo turno.
- **Fugir**: 50% + (Agilidade do jogador - Agilidade média dos inimigos vivos) × 3, entre 20% e 80%. Bloqueado em chefes e no Guardião. A Agilidade dos monstros é derivada da esquiva: (esq - 5) × 2.

### 5.5 IA dos monstros

Arquétipos: **agressivo** (usa habilidade sempre que disponível), **veloz** (50% de habilidade, +10 de chance de crítico), **controlador** (prioriza aplicar status que o jogador ainda não tem), **resistente** (defende com pouca vida, usa regeneração), **mágico** (habilidade sempre que disponível), **chefe** (abaixo de 50% de vida entra na fase 2 e prioriza habilidades mágicas e de status). Monstros usam apenas recarga (sem mana). Curas próprias só são usadas se a vida estiver abaixo de 95%.

### 5.6 Recompensas e derrota

- **Vitória**: marca `C.pago` (impede pagamento duplo), soma o XP dos monstros, sorteia ouro e drops uma vez, chama `ganharXp` e mostra o resumo.
- **Derrota**: vida e mana vão para 25% do máximo (arredondado para cima); nada é perdido; sem XP.
- **Fuga**: sem recompensas.
- **Bestiário**: resistências, fraquezas e imunidades só são reveladas ao serem descobertas em combate (`S.best`).

## 5b. Exploração (Fase D, versão 0.5)

- **Modelo de dados** (tabelas no código, ver seção 11.7 a 11.10): `REGIOES`, `LOCS` (locais), `NPCS` (com blocos de diálogo), `EVT` (eventos), `TES` (tesouros), `TAB` (encontros aleatórios por região), mais encontros fixos em `LOCS[].fix`. Adicionar conteúdo = adicionar uma linha; nenhuma tela precisa mudar.
- **Estado** em `S.exp`: reg, loc, flags, desc (locais descobertos), vis (visitados), tes (tesouros abertos), fix (encontros fixos concluídos), ev (eventos concluídos), npc (conversas), dlg (efeitos de diálogo já aplicados), hist, cnt, ult.
- **Flags e efeitos**: tudo é aplicado por `efeitos()` com uma lista de textos: `f:flag` (marca flag), `r:regiao` (desbloqueia região), `d:local` (descobre local), `g:N` (ouro), `i:Item` (item no inventário), `h:texto` (histórico). Regiões desbloqueadas são guardadas como flag `r:id`. Condições `if`/`no` listam flags (separadas por vírgula) exigidas/proibidas.
- **Estados**: região = Bloqueada / Desbloqueada / Explorada (todos os locais visitados); local = Desconhecido (invisível) / Descoberto / Visitado; encontro fixo, evento e tesouro = pendente ou concluído (persistente).
- **Acesso, navegação e retirada**: um local só é acessível com região desbloqueada, local descoberto e flag `req` atendida; ações exigem estar no local. A barra superior do Mapa exibe um painel de localização (`Atlas de Eldoria` / `Recuar à entrada`) em vez de links de navegação. Os serviços da aba Vila só podem ser usados quando o jogador está fisicamente em Arvendal; em regiões perigosas, viajar para fora da região exige recuar primeiro até o ponto de entrada (`l.ini`), sujeito a chance de emboscada (`r.chance × 0,75`) durante a retirada.
- **Explorar região** (só onde `chance` > 0): uma resolução por clique. Primeiro rola a chance de encontro aleatório da região (25% floresta, 35% caverna, 30% montanhas), **a menos que a exploração anterior tenha sido um encontro** (`ult`, proteção anti-repetição); sem encontro, 60% de descobrir o próximo local oculto da região, senão nada. A vila (chance 0) nunca gera encontros.
- **Encontros**: aleatórios sorteiam de `TAB`; fixos aparecem como botão com confirmação e só concluem na **vitória** (`concluirFixo`, uma vez). Ambos chamam o `iniciar()` da Fase C com um contexto (`C.ctx`); ao fim voltam à aba Mapa no mesmo local. Derrota leva à Praça Central de Arvendal (fluxo da Fase C).
- **Cadeia narrativa (v0.6, com travas reais)**: cada local tem de 1 a 3 **observações** (`obs`): textos descritivos que dão XP e viram flags. Locais ocultos só podem ser achados explorando depois de cumprir os pré-requisitos (`pre`, lista de flags, ex.: a Clareira exige examinar marcas e pegadas na Trilha da Entrada; o Bosque exige vencer o lobo e examinar as pedras). Cada encontro fixo exige uma observação (`fix.if`) e mostra a dica do que falta (`fix.reqT`) e uma narração (`fix.nar`) antes da luta. Eventos exigem encontro vencido e observação. Cadeia: Ancião → Floresta; Entrada → Clareira (lobo) → Bosque (aranha) → Ruínas (esqueleto) e rastros → Caverna; Túneis → Depósito → Acampamento → Câmara (guardiões) → Montanhas; Passagem (orc) → Mirante → Ruínas Antigas (troll). Um bot de teste percorre tudo e garante que não existem becos sem saída.
- **Narração**: ao chegar pela primeira vez em uma região ou local aparece um texto de cena (2 a 4 frases, sentidos variados, sem dizer o que o personagem sente). `AMB` guarda o ambiente das regiões; `VIG` guarda vinhetas aleatórias de "Explorar região" (70% de chance quando nada mais acontece, com pequenos prêmios).
- **Estado explorado**: região só é Explorada quando todos os locais foram visitados, todas as observações lidas e todos os encontros fixos vencidos.
- **Persistência**: save passa para versão 3 com `exp` (migração cria `exp` e normaliza); exportar/importar incluem a exploração.
- **Ilustrações**: SVG original por região (viewBox 100×60) em um contêiner de proporção 5:3; marcadores posicionados em % do mesmo contêiner, então acompanham o redimensionamento.

## 5d. Inventário, equipamentos e economia (Fase E, versão 0.7)

- **Catálogo** (`CAT`, função `I()`): fonte única dos itens, por **id** estável (os nomes antigos são resolvidos por `idDe`). Campos: categoria (`c`: equip, cons, mat, quest, outros), raridade `r` (0 Comum a 4 Lendário, sempre com o nome escrito), preço de compra `p`, slot, duas mãos (`th`), bônus de atributos `b`, bônus diretos `d` (atk, mag, def, prec, esq, ini, crit, hp, mp), percentuais `p`, resistências `rs` (% por elemento), requisitos `rq` (nível e atributos-base), efeito de consumível `ef`, `nv` (não comercializável).
- **Inventário** (`S.inv`): consumíveis e materiais empilham até `max` (padrão 20; ervas 50) em várias pilhas; equipamentos são **instâncias** com `uid`. Não há limite de espaço (o projeto não definia). Itens de missão não são vendáveis.
- **Equipamentos** (`S.equip`, slot → instância): 10 slots (arma, mão secundária, cabeça, peitoral, mãos, pernas, pés, pescoço, anel 1, anel 2). Item equipado sai do inventário e volta ao trocar ou desequipar (nunca existe em dois lugares). Arma de duas mãos devolve a mão secundária e a bloqueia. Anéis permitem escolher o slot. Trocas são bloqueadas durante o combate. Sem restrição por classe: só os requisitos do próprio item (comparados com os atributos-base).
- **Estatísticas efetivas, fonte única** (`efetivos` + `derivar`): 1) atributo efetivo = base + bônus `b` dos equipados; 2) derivadas pelas fórmulas `F` da Fase B; 3) soma dos bônus diretos `d`; 4) percentuais `dmgF`/`dmgM` multiplicam ataque e poder mágico; 5) limites finais (precisão 95%, esquiva 75%, crítico base 35% mais bônus). A ficha, a comparação e o combate (`mkJogador`) usam as mesmas funções. Resistências de equipamento (`rp`) entram no `resolver` do combate como multiplicador `1 - min(75, rp)/100`, antes da defesa. Os atributos-base nunca mudam ao equipar.
- **Vida e mana**: ao equipar ou desequipar, os valores atuais **não** recebem cura; só são reduzidos se passarem do novo máximo.
- **Comparação** (`simular`/`cmpHtml`): simula a troca numa cópia do estado, mostra bônus lado a lado e as estatísticas efetivas antes e depois; indica o efeito sobre a mão secundária; não altera o personagem.
- **Consumíveis** (`ITENS`, derivado do catálogo): vida, mana e remoção de status. Em combate, `usar()` delega para `acao("item")` da Fase C, sem lógica paralela.
- **Economia**: ouro inteiro em `S.gold`; venda = 40% da compra (mínimo 1). Lojas (`SHOPS`): Ferreiro Brunnar (compra e vende equipamento) e Casa de Ervas de Lysa (consumíveis e materiais), com estoque infinito ou limitado, persistido em `S.loja`. Compra e venda confirmam antes, validam de novo e rodam dentro de `transacao()`: trava contra operação simultânea, snapshot e **rollback** em qualquer falha. Últimas 40 operações em `S.eco`.
- **Persistência**: save versão 4. Migração converte inventário por nomes e equipamentos antigos (weapon/armor/shield) para ids e instâncias, sem duplicar itens nem ouro e sem reconceder itens iniciais; é idempotente. Estatísticas efetivas são sempre recalculadas, nunca salvas.
- **Interface (v0.8–v0.8.1)**: o equipamento aparece como "boneco" no estilo Diablo (cabeça no alto; arma à esquerda, peitoral ao centro, mão secundária à direita; mãos, pescoço, pernas, pés e anéis ao redor). Filtros são ícones SVG (sem emojis) com rótulo de acessibilidade. Cada item mostra ícone, nome, tipo (ex.: "Armadura · Peitoral") e raridade. Ao selecionar um equipamento, na mochila ou na loja, a **comparação com o item equipado aparece automaticamente**. Na loja, o botão Comprar fica desativado sem ouro suficiente, sem mostrar saldos negativos. O total só aparece para quantidade maior que 1.
- **Lore dos itens**: cada item tem um texto de história (`LORE` no código, uma entrada por id), separado da descrição funcional (`ds`), no estilo Dark Souls: o item conta quem o usou e de onde veio. Os textos são uma primeira versão, para serem refinados quando a história for escrita; para editar, basta mudar a entrada do id.
- **Menu do desenvolvedor** (aba Menu, "Ferramentas de teste", função `dev`): XP (+50, +250, +1.000, +1 nível), ouro (+100, +1.000, +10.000, zerar), restaurar vida e mana, receber todos os equipamentos, receber consumíveis e materiais (×5) e desbloquear todas as regiões. Novos recursos de teste entram aqui.
- **Não implementado (de propósito)**: durabilidade, aprimoramento, encantamento, criação de itens, peso e capacidade.

## 5e. Campanha, missões e diálogos (Fase F, versão 0.9)

- **Estrutura**: `INTRODUCTION → PROLOGUE → CHAPTER_1 → CHAPTER_1_DONE` (`CAPS`/`S.camp.cap`, com `S.cap` textual mantido para compatibilidade). As 5 missões principais (`MISSOES`) rodam em sequência estrita (A Badalada na Mata → Vozes de Arvendal → A Seiva Escura → O Arquivo Esquecido → Rastros Sob a Pedra) e são ativadas automaticamente pela narrativa ao concluir a anterior; a M1 nasce da cena de introdução. Estados: `LOCKED/AVAILABLE/ACTIVE/COMPLETED` (sem `FAILED` nas missões principais).
- **Objetivos por predicado**: cada objetivo tem tipo (`flag`, `visit`, `fix`, `item`, `ev`) avaliado contra o estado real (`X().flags`, `X().vis`, `X().fix`, inventário). `campReconciliar()` roda após `efeitos()`, `irLoc()`, diálogos/eventos e na abertura de telas (`Jogo`), marca objetivos novos, concede opcionais e conclui a missão quando todos os obrigatórios estão cumpridos. Recompensas passam por `campDarRecomp` com guarda `S.camp.pago[chave]` (uma única vez, inclusive após recarregar/exportar/importar). Derrota/fuga deixam o objetivo pendente (a reconciliação também é adiada enquanto há combate em curso, `C` ativo).
- **Flags narrativas** vivem no mesmo `X().flags` lido por `cond()`/eventos/bloqueios da Fase D (fonte única): `prologue_started`, `arrived_at_arvendal`, `m1_guarda`, `m1_trabalhador`, `m1_vestigios`, `m1_relato`, `prologue_completed`, `chapter_1_started`, `m2_*`, `m3_*`, `dark_sap_sample_analyzed`, `m4_*`, `green_dragon_legend_mentioned`, `m5_*`, `chapter_1_completed`, além das escolhas (`escolha_atenta/pergunta/agir/entender/crer_lenda/duvidar_lenda/conexao/cautela`). Condições de diálogo/evento ganharam o token `i:<itemId>` (posse de item), e `efeitos()` ganhou `u:<item>` (entrega/consumo de item de missão, ex.: a amostra `seiva` para Lysa). Observações podem ter `if` (a do fragmento exige `acamp_limpo`).
- **NPCs**: nenhum nome da Fase D foi trocado — Orvald = ancião/responsável (papel de “Edric”), Lysa = herbalista (“Maelis”), Tomas = guarda/capitão (“Tarian”), Marga = taverneira (“Nara”). Novo: **Bento, o lenhador** (`praca`), o trabalhador ferido do prólogo. Blocos de diálogo por NPC ganharam campanhas em camadas (primeiro que casa em `cond()` vence; blocos com `id` têm efeito aplicado uma única vez via `X().dlg[id]`), com opções que ativam flags/eventos/itens e reações posteriores (ex.: variantes do Tomas conforme a escolha da introdução e epílogo do Orvald conforme conexão/cautela).
- **Combate/inventário integrados**: os combates de missão são os encontros fixos existentes (`fx_lobo` e1, `fx_aranha` e5, `fx_acamp` e12) pelo motor da Fase C; itens de missão (`seiva` já existente, novos `registro_antigo` e `fragmento_verde`, categoria `quest`, `nv` não vendáveis) usam o inventário da Fase E. Novo local **Arquivo da Vila** (`arquivo`, Arvendal) e observações `o_cla_raizes`, `o_bos_agua`, `o_aca_fragmento`. A flag antiga `cap1_fim` (guardiões da Câmara, que desbloqueia as Montanhas) continua existindo e é distinta de `chapter_1_completed` (fim da M5).
- **Diário e HUD**: a aba Diário ganhou progresso da campanha (capítulo atual, missão ativa e próximo objetivo), missões principais expandidas com checklist real (obrigatórios/opcionais, responsável, região, recompensas), concluídas, bloqueadas (sem spoilers) e secundárias (estrutura preparada), além do histórico e do Bestiário (aba preservada). O HUD exibe capítulo/missão/próximo objetivo com botão “Ver no mapa” (`campIrObjetivo`, que seleciona o local sem concluir o objetivo por teleporte). Marcadores `!` dourados indicam o local/NPC do objetivo atual no mapa e nos botões de conversa.
- **Cenas**: `CENAS` (intro com escolha, fim do prólogo, fim do Capítulo I) em fila (`pendCenas`), exibidas uma de cada vez quando não há modal aberto, marcadas em `S.camp.cenas` para não repetir; contam como avanço de blocos ou fechamento no fundo.
- **Recompensas das missões** (sem contar combate): M1 30 XP/15 ouro/Poção de Vida Menor; M2 40/20/Poção de Mana Menor; M3 60/30/Poção de Vida Menor; M4 70/35/Poção de Mana Menor; M5 90/50/Poção de Vida. Opcionais dão XP/ouro pequenos, uma única vez.
- **Persistência**: `camp` entra no save (v6 desde a Fase G, ver 5f), no `localStorage` com backup automático e no exportar/importar (arquivo JSON e código Base64 legado) sem duplicar recompensas; salvar no meio de uma missão restaura capítulo, objetivos, flags, escolhas, cenas vistas e itens de missão.
- **Apresentação das interações (0.9.1)**: diálogos, eventos, exames, tesouros, descanso, exploração da região, prompts de combate fixo/emboscada e narrações de chegada **não usam mais pop-ups** no Mapa — acontecem num **log embutido** (`INT`/`ilogHtml`/`intRender`: entradas de narrador, NPC, “Você” e sistema) logo abaixo das ações do local, sem recarregar a tela nem saltar a rolagem (o HUD é atualizado pontualmente por `hudRefresh`). Conversas ficam **abertas**: cada assunto pode ser explorado uma vez na sessão e opções restantes continuam visíveis até “Encerrar conversa” (opções de postura têm `grupo`+`fim:1`); tópicos únicos continuam marcados por `no:` nas flags. Encerrar devolve as opções de exploração do local. As ações do local foram reorganizadas em grupos com botões em linha (`acoesLocHtml`: Pessoas aqui, Examinar o local, Acontecendo aqui, Achados e serviços, Explorar), com ícone, subtítulo e selo de objetivo de missão; observações já feitas ficam em “Já examinado”. Eron (caçador), Mara e Garn ganharam assuntos de diálogo exploráveis que não tinham opções concentradas configuradas. Cenas de capítulo (intro/prólogo/capítulo I) seguem em modal, pois são transições de campanha.
- **Refinamento imersivo (0.9.2)**: o log passou a ser **por instância de local** (`INT.loc`/`intEscopo`, limpo em `irLoc` e a cada troca de local — ver outro local no mapa não mostra o registro alheio) e virou um **dock fixo inferior** (`position:sticky;bottom:8px` em `.ilogwrap`, acima das ações no painel): examinar/conversar/explorar atualiza o registro **à vista do jogador, sem rolar a página** (removido o `scrollIntoView` automático e o `scroll-behavior:smooth` do log; a rolagem interna é instantânea). Modo livre mostra só o registro recente compacto com “Minimizar”/“Mostrar registro”.
- **Dimensionamento do registro (0.9.3)**: a janela de interação foi ampliada após análise — uma fala longa de NPC ocupa ~200–250px (7–9 linhas a 27px/linha), então 340px obrigava rolagem a cada troca. Agora: em conversa, o log tem até **480px (52dvh)**; o modo livre compacto subiu de 150px para **230px** (30dvh no mobile); as opções têm rolagem própria (34dvh) e o dock inteiro é limitado a `100dvh − 112px` em coluna flex, de modo que duas trocas longas caibam à vista sem a janela cobrir a tela nem expulsar as opções — a rolagem interna fica só para o excesso. Falas do **jogador e de NPCs são digitadas progressivamente** (`digitarIniciar`: ~180–900ms conforme o tamanho, cursor piscando, respeita `prefers-reduced-motion`), com fila voz→resposta (`INT.fila`, ~0,5s máx.) para a resposta não atropelar a fala; clicar no log ou escolher outra opção conclui a digitação na hora (`digitarPular`/`digitarFlush`). O rótulo do falante do jogador é o **nome do personagem** (`S.nome`), não “Você”.

## 5f. Persistência, integridade e auditoria (Fase G, versão 1.0)

- **Camada central** (objeto `Save`, único acesso a `localStorage`): `ldv_save_v1` (principal), `ldv_save_v1_bak` (backup da última gravação válida) e `ldv_save_v1_corrompido` (diagnóstico). Saves legados (JSON puro de `S`, v1–v5) continuam legíveis. Cada gravação vai num **envelope** `{kind:"ldv-save", formato:1, schema:6, app, seq, salvoEm, checksum (djb2), dados}`; `S.meta` (id estável da campanha, criação, última gravação, `seq`) viaja junto e é atualizado a cada escrita confirmada.
- **Salvamento automático**: `Save.gravar()` agenda com **debounce de 700ms** (as chamadas frequentes de `efeitos()` e afins não gravam em loop); `Save.gravar(true)`/`Save.flush()` é **checkpoint imediato** em criação de personagem, nível/distribuição, cada ação de combate (`sync()`), fim de combate/recompensas, transações da loja (`transacao()`), conclusão de missão e troca de capítulo. Gravações são serializadas (`gravando`/`pendente` + `seq` crescente: uma escrita antiga nunca sobrescreve uma mais nova). `visibilitychange` (oculto), `pagehide` e `beforeunload` fazem flush adicional. Indicador discreto no HUD/Menu (`#savestat`: salvo/pendente/salvando/falha/restaurado) só muda para “salvo” **depois** da leitura de conferência em disco; falha mantém o estado em memória, marca pendente e avisa (com throttle).
- **Backup e recuperação**: antes de substituir o principal, o conteúdo atual válido vira backup; o novo envelope só é confirmado após reler e conferir checksum+`seq`. `Save.ler()` valida principal → backup: principal corrompido restaura o backup, **preserva o arquivo corrompido** para diagnóstico, avisa na tela inicial (“cópia de segurança restaurada”) e nunca sobrescreve a única cópia válida com dados inválidos. Ambos corrompidos ⇒ sem campanha (mensagem clara; importar um arquivo exportado continua possível).
- **Integridade**: `Save.problemasBrutos()` (pré-migração, rejeita importações: classe/nome/nível, ouro/xp/pontos negativos ou não finitos, vida/mana, atributos) e `Save.problemas()` (pós-migração: itens/uids/slots/lojas, localização, missões, combate). Dados inválidos **não são gravados** por cima de um save válido. A migração (v1→v6) é idempotente, recalcula derivados de `efetivos()`/`derivar()` e **nunca concede XP/ouro/itens nem altera atributos-base**.
- **Combate persistido**: `serializarCombate()` grava encontro, `ctx`, estado, `pago`/`res`, vida/mana/status/recargas do jogador e de cada monstro, ordem de iniciativa, índice/alvo e o log (últimas 40 linhas com snapshots). `restaurarCombate()` reconstrói `C` sem reexecutar ações nem re-sortear recompensas; vitória/derrota/fuga restauram o painel final (`pago=1`) e “Continuar” limpa o `cb` salvo. Combate irrecuperável é descartado de forma controlada (personagem preservado, sem recompensa).
- **Exportar/importar**: arquivo JSON `lendas-do-dragao-verde-campanha-AAAA-MM-DD.json` (`{kind:"ldv-campanha", formato:1, schema, app, exportadoEm, checksum, dados}` completo, incluindo combate) baixado no Menu; o código Base64 antigo continua aceito. Importar lê o arquivo, confere formato/versão/checksum/dados brutos, **mostra resumo** (personagem, classe, nível, capítulo, missão, região, ouro, última gravação, combate ativo), exige confirmação, faz backup da campanha atual e aplica com **rollback** total em caso de falha (memória + disco). Versão futura do esquema é rejeitada sem interpretar às cegas.
- **Auditoria de responsividade**: nenhuma rolagem horizontal em 1920×1080, 1366×768, 768×1024, 390×844 e 360×640 nas telas Vila/Personagem/Mapa/Mapa da região/Inventário/Diário/Combate/Menu (medido em headless; larguras internas do headless têm piso ~492px em janelas pequenas).

## 5g. Revisão visual integral (v1.1)

Direção de arte: **códice de campanha do cronista de Arvendal** — um RPG clássico de texto com acabamento editorial contemporâneo. Autocrítica (skill `frontend-design`): o pergaminho quente é o default “fantasia gerada por IA”, mas é a identidade já estabelecida do jogo; o diferencial deliberado está nos acentos — primárias em **verde-floresta profundo** (não marrom-madeira genérico), pergaminho mais frio/envelhecido, cantos vivos de fólio (3–4px) em vez de cartões arredondados uniformes, e a **espiral-seiva** do próprio roteiro como selo estrutural.

- **Paleta** (tokens `:root`, claro/escuro): fundo `#d8c9a3`/`#121a14`, painéis `#ece1c2`/`#1f2b21`, tinta `#2a2016`/`#e9dec0`, texto secundário `#6d5c3e`, floresta primária `#2e5d3f` (`--wood` redefinido p/ verde — botões, ribbon de abas e cabeçalho do log), latão `#93712a`, sucesso `#2f7d4f`, erro `#8a3324`, arcano `#5f4b8b` (só combate).
- **Tipografia**: Cinzel (títulos/ações) + Crimson Text (leitura) já carregadas — sem dependência nova. Escala editorial: `h2` 26px com régua de latão, `h3` em verde-floresta, corpo 18px/1.5 com linha de leitura confortável.
- **Componentes**: `.panel` achatado (1px, sombra única suave, padding 16×18); `.btn` floresta com raio 3px; aba ativa em pergaminho sobre a ribbon verde; `.card` com filete lateral verde ao selecionar; modais com filete superior de latão; foco visível em latão; microtransições só de hover/seleção (120–150ms).
- **Assinatura**: `seloHtml()` (espiral SVG) usado só onde há estado narrativo — título, indicador de campanha no HUD e cabeçalho do Diário. Grupos de ações perderam o caixa-alta decorativo (rótulo em caixa de frase com filete lateral de latão).
- **Sem mudança funcional**: apenas CSS/tokens e 3 inserções de apresentação (`seloHtml` no título, HUD e Diário); regras, dados e mecanismos de save intactos (regressão de campanha 40/40, capturas claro/escuro conferidas).

## 5c. Benchmarking e princípios adotados (v0.6)

Pesquisa feita em jogos e textos de referência. Princípios extraídos e como foram aplicados:

| Referência | O que ensina | Aplicação no jogo |
| --- | --- | --- |
| Legend of the Red Dragon (BBS, 1989) | Ritmo de lutas na floresta, eventos aleatórios diários, taverna como centro social e de rumores, módulos expansíveis | Taverna com rumores que mudam com o progresso; vinhetas aleatórias ao explorar; conteúdo em tabelas expansíveis |
| Fallen London / StoryNexus (narrativa por qualidades) | Trechos de história presos a locais e liberados por qualidades (flags); passos de progressão; conversas sem custo; pré-requisitos explícitos | Observações e eventos presos a locais, liberados por flags; mensagem de requisito (`reqT`) sempre visível; conversas sem custo |
| Ficção interativa (Zork, Inform) | Descrição de lugar que comunica possibilidades; objetos "carregados de significado"; foreshadowing | Cada local tem 1 a 3 itens examináveis, que antecipam inimigos e pistas (ex.: ossos antes da aranha) |
| Texto de leitura em voz alta de D&D | Curto (2 a 4 frases por local), vários sentidos, sem dizer o que o jogador sente, peso proporcional à importância, descrever NPCs e monstros | Descrições de locais reescritas; aparência dos NPCs; narração antes de cada luta fixa |
| Fighting Fantasy (gamebooks) | Códigos/flags e chaves acumuladas; tentativa e erro punitivo e becos sem saída são ruins | Travas por flags claras; teste automático garante que tudo é concluível |

Fontes consultadas: CRPG Addict, MobyGames, Wikipedia e MassivelyOP (Legend of the Red Dragon); blog de Emily Short, Failbetter Games e pesquisa de Kreminski e Wardrip-Fruin (storylets); D&D Beyond, ENWorld, Sly Flourish e DScryb (texto de leitura em voz alta); Sub-Q e ensaios de IF (descrição de lugar); Wikipedia, Black Gate e TV Tropes (Fighting Fantasy).

## 6. Premissas e decisões de design

1. **Vida máxima** é 100 + Vit × 10 (Fase B), sem termo de nível. Os monstros foram escalados para isso.
2. **Resistência física** (2% a cada 5 Vit) é apenas exibida; no combate vale só a defesa derivada, para não duplicar o efeito da Vitalidade.
3. **Iniciativa**: usa-se Agilidade × 2 (seção derivada), não a regra "1 ponto a cada 2 Agi" do texto original; a carga usa 50 + Força × 10.
4. A defesa mágica do jogador é igual à defesa física (não há atributo próprio).
5. Equipamentos: sistema completo na Fase E (seção 5d). A tabela provisória `EQC` foi removida.
6. Os monstros dos documentos tinham apenas nome; stats, regiões, habilidades e recompensas foram **criados** e são um balanceamento inicial, ainda não testado em jogo real.
7. Lento reduz a esquiva (não a iniciativa), porque a ordem de turnos é fixa.
8. Personagens da Fase A não foram reescritos: mantêm os atributos originais e os 3 pontos livres.
9. Região "Descoberta" (do texto da Fase D) foi fundida com "Desbloqueada": todas as regiões são visíveis desde o início e o bloqueio é narrativo. "Avistado" também não foi implementado.
10. Cura: a taverna de Arvendal oferece descanso gratuito (restaura vida e mana), sem custo em ouro por decisão de teste.
11. Brunnar e Lysa agora têm lojas funcionais (Fase E).
12. A aba Combate lista apenas patrulhas de regiões desbloqueadas; a simulação livre de qualquer encontro fica em Ferramentas de teste (v0.8.4).
13. Fase F: nomes e papéis da Fase D foram preservados (Orvald/Lysa/Tomas/Marga equivalem aos papéis de ancião/herbalista/capitão/taverneira do roteiro); o Dragão Verde é apenas mencionado como lenda na M4 — sua natureza permanece aberta. Objetivos de missão usam predicados sobre o estado real, portanto progresso de exploração anterior à ativação de uma missão (ex.: saves antigos) conta quando a missão ativa, sem reabrir missões concluídas.

## 7. Limitações e pendências conhecidas

- A interface do combate foi validada apenas por testes de lógica; falta conferência visual, em dispositivos e em responsividade.
- Combate não é persistido; não existe habilidade de múltiplos alvos; arquétipo Suporte não foi usado.
- Capítulos além do Capítulo I não foram implementados (o Capítulo II permanece bloqueado ao fim da M5; a Câmara das Montanhas e o restante da cadeia da Fase D continuam exploráveis). A campanha foi testada ponta a ponta em navegador headless (Edge) por suítes automatizadas de lógica/DOM; falta conferência visual em dispositivos reais e balanceamento por partidas humanas.
- O balanceamento dos monstros e das classes não passou por partidas humanas.

## 8. Testes realizados

- **Fase B (24 verificações em Node)**: atributos iniciais das 4 classes, curva de XP, 1 e vários níveis, distribuição válida e inválida, limites de vida e mana, recarregar/exportar/importar, migração de save da Fase A, tetos de precisão e esquiva.
- **Fase C (22 verificações em Node)**: 44 combates automáticos (4 classes × 11 encontros) sem estados inválidos; vitória com XP e ouro sem pagamento duplo; ações bloqueadas fora do turno e após o fim; chefes sem fuga; fuga e derrota sem XP; poções; veneno (máx. 3 acúmulos, 3 ticks); atordoamento; expiração de Defender; fórmulas de elemento, defesa e dano mínimo.
- **Iniciativa**: 2000 combates simulados, jogador primeiro em cerca de 95%.
- **Fase F (49 verificações em Edge headless, campanha do zero)**: cena de introdução com escolha e variantes, M1–M5 completas em sequência (diálogos, exploração, combates fixos reais, entrega da seiva, arquivo, fragmento), ativação automática, recompensas sem duplicação, exportar/importar e `localStorage`, Diário/HUD renderizados, migração v4→v5 derivada.
- **Regressão pós-Fase F (43 verificações)**: ordem livre de diálogos, derrota em `e11` sem concluir objetivo, renderização de todas as abas e Bestiário, cadeia antiga completa até a Câmara/Montanhas (todos os fixos, eventos e tesouros), itens de missão não vendáveis, compra normal, variantes de escolha, migração v1→v5.
- **Fase G (34 verificações dedicadas em Edge headless)**: envelope/checksum e `seq` único, debounce×flush com estado pendente→salvo, backup anterior preservado, corrupção do principal recuperada do backup (e ambos corrompidos ⇒ `null` com aviso), adulteração/versão futura/ouro negativo rejeitados, combate no meio restaurado (HPs, ordem, índice, alvo, recargas) e continuado até a vitória **sem duplicar recompensas** na recarga, derrota restaurada, importação válida com backup prévio e inválida sem alterar a campanha, reparos semânticos (uids, slot, duas mãos, objetivos de missão concluída), carregar sem conceder nada, nível/pontos/distribuição persistidos.
- **Responsividade (medido nas 5 resoluções de referência)**: zero rolagem horizontal nas 8 telas medidas.
- **Regressão de campanha pós-Fase G**: suíte M1–M5 reexecutada 40/40.
- **Dimensionamento 0.9.3 (verificado em desktop 1200×1000 e mobile 390×844)**: altura computada do log ≥380px em desktop em conversa e ≥200px no modo livre, última de duas trocas longas visível ao fim do log sem rolar a página, dock nunca excedendo a viewport.
- **Refinamento 0.9.2 (18 verificações dedicadas + campanha 40/40 reexecutada em Edge headless)**: log limpo ao trocar de local e invisível ao ver outro local, digitação ativa/pular/concluir, nome do jogador como falante, dock `sticky` computado e acima das ações, zero salto de rolagem, minimizar/restaurar registro.
- **Interação embutida 0.9.1 (40 verificações + 9 isoladas em Edge headless)**: conversa sem modal e sem salto de rolagem, assuntos múltiplos exploráveis na mesma conversa (Bento, Lysa, Eron) até encerrar, ações agrupadas renderizadas, exame/evento/tesouro/descanso/exploração/prompt de combate no log, campanha completa M1–M5 pelo novo fluxo; regressão adaptada da cadeia antiga 42/43 (1 asserção de fluxo da suíte antiga retestada isoladamente 9/9).
- **Não testado**: conferência visual em aparelho real (capturas headless desktop/mobile do Diário e do Mapa conferidas), toque em celular e partidas humanas de balanceamento.

## 9. Roadmap

Concluídas: D exploração e mapas · E inventário, equipamentos e economia · F campanha com Prólogo e Capítulo I · G persistência/integridade/auditoria (v1.0). Próximas: capítulos seguintes (Capítulo II bloqueado ao fim do Capítulo I) e balanceamento por partidas humanas.

## 10. Fórmulas e parâmetros **\[gerada\]**

### 10.1 Fórmulas de personagem (objeto F)

| Nome | Significado | Definição no código |
| --- | --- | --- |
| pontosPorNivel | Pontos de atributo por nível | `5` |
| nivelMax | Nível máximo | `50` |
| vidaMax | Vida máxima | `a=>100+a.vit*10` |
| manaMax | Mana máxima | `a=>30+a.int*3` |
| ataque | Ataque físico | `a=>10+a.str*2` |
| poderMagico | Poder mágico | `a=>10+a.int*2` |
| precisao | Precisão (%), com teto | `a=>Math.min(95,75+a.dex*.5)` |
| esquiva | Esquiva (%), com teto | `a=>Math.min(75,5+a.agi*.5)` |
| iniciativa | Iniciativa | `a=>a.agi*2` |
| defesa | Defesa física (usada também como defesa mágica do jogador) | `a=>5+a.vit*.5` |
| resistencia | Resistência física (%) - apenas exibida, NÃO usada no combate | `a=>Math.floor(a.vit/5)*2` |
| carga | Capacidade de carga (exibida; sem uso ainda) | `a=>50+a.str*10` |
| xpProximo | XP para sair do nível informado | `l=>Math.ceil(100*Math.pow(l,1.5))` |

### 10.2 XP necessária por nível

| Nível | XP para o próximo |
| --- | --- |
| 1 | 100 |
| 2 | 283 |
| 3 | 520 |
| 4 | 800 |
| 5 | 1119 |
| 6 | 1470 |
| 7 | 1853 |
| 8 | 2263 |
| 9 | 2700 |
| 10 | 3163 |

### 10.3 Parâmetros de combate (CFG)

| Parâmetro | Valor |
| --- | --- |
| crit | `{"base":5,"dex":0.25,"max":35,"mult":1.5}` |
| acerto | `[5,95]` |
| defK | `100` |
| res | `0.5` |
| fraq | `1.5` |
| defender | `0.5` |
| protegido | `0.3` |
| enfraq | `0.25` |
| lento | `10` |
| fuga | `{"base":50,"k":3,"min":20,"max":80}` |
| lowHp | `0.3` |
| derrota | `0.25` |
| varia | `0.1` |
| iniPrimeiro | `0.85` |
| rpMax | `75` |

### 10.4 Efeitos de status (ST)

| Id | Nome | Sigla | Duração | Acúmulos máx. | Dano/turno por acúmulo | Descrição |
| --- | --- | --- | --- | --- | --- | --- |
| veneno | Envenenado | VE | 3 | 3 | 4 | Dano periódico de veneno. |
| queimando | Queimando | QU | 2 | 1 | 5 | Dano periódico de fogo. |
| sangramento | Sangramento | SA | 3 | 3 | 4 | Dano físico periódico. |
| atordoado | Atordoado | AT | 1 | 1 | - | Perde a próxima ação. |
| lento | Lento | LE | 2 | 1 | - | Esquiva reduzida. |
| enfraquecido | Enfraquecido | EN | 2 | 1 | - | Causa 25% menos dano. |
| protegido | Protegido | PR | 0 | 1 | - | Recebe 30% menos dano. |
| defendendo | Defendendo | DF | 0 | 1 | - | Recebe 50% menos dano. |

## 11. Dados do jogo **\[gerada\]**

### 11.1 Classes

| Classe | Força | Destreza | Inteligência | Vitalidade | Agilidade | Vida | Mana | Habilidade | Afinidade | Equipamento inicial |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Guerreiro | 12 | 6 | 3 | 12 | 5 | 220 | 39 | Golpe Poderoso | Armas pesadas e escudos | Espada de Ferro, Cota de Malha Velha, Escudo de Madeira |
| Arqueiro | 6 | 12 | 5 | 7 | 10 | 170 | 45 | Disparo Preciso | Arcos e armas de longo alcance | Arco Curto, Gibão de Couro |
| Mago | 3 | 6 | 14 | 7 | 10 | 170 | 72 | Projétil Arcano | Cajados e magia arcana | Cajado de Carvalho, Manto de Aprendiz |
| Ladino | 7 | 11 | 5 | 7 | 12 | 170 | 45 | Ataque Furtivo | Ataques críticos e efeitos negativos | Adaga Afiada, Colete Escuro |

### 11.2 Habilidades do jogador

| Habilidade | Classe | Tipo | Mana | Recarga | Nível | Elemento | Mult. poder (pm) | Poder base | Bônus acerto | Bônus crítico | Efeito |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Golpe Poderoso | guerreiro | Físico | 10 | 2 | 1 | Físico | 1.6 | 15 | 0 | 0 | Dano físico ampliado |
| Disparo Preciso | arqueiro | Físico à distância | 8 | 2 | 1 | Físico | 1.3 | 12 | 15 | 0 | Precisão elevada |
| Projétil Arcano | mago | Mágico | 12 | 1 | 1 | Arcano | 1.5 | 14 | 0 | 0 | Dano mágico arcano |
| Ataque Furtivo | ladino | Físico | 9 | 3 | 1 | Físico | 1.25 | 12 | 0 | 25 | sangramento (50%) |

### 11.3 Monstros

| Monstro | Região | Nv | Vida | Atq | Mag | Def | Prec | Esq | Ini | Crít% | IA | Habilidades | Fraquezas | Resist. | Imune | XP | Ouro |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Lobo Selvagem | Floresta Sombria | 1 | 60 | 24 | 0 | 5 | 80 | 12 | 14 | 12 | veloz | Dilacerar | Fogo | - | - | 40 | 5-10 |
| Goblin | Caverna dos Goblins | 2 | 50 | 22 | 0 | 6 | 78 | 10 | 12 | 8 | controlador | Adaga Suja | Gelo | - | - | 45 | 6-14 |
| Morcego das Cavernas | Caverna dos Goblins | 2 | 38 | 20 | 0 | 3 | 80 | 28 | 26 | 10 | veloz | Sugar Sangue | Elétrico | - | - | 40 | 2-6 |
| Aranha Gigante | Floresta Sombria | 3 | 80 | 26 | 0 | 8 | 80 | 10 | 14 | 6 | controlador | Teia Pegajosa, Picada Venenosa | Fogo | - | Veneno | 90 | 8-18 |
| Esqueleto Guerreiro | Floresta Sombria | 3 | 95 | 30 | 0 | 14 | 78 | 6 | 8 | 6 | resistente | Golpe de Osso | Arcano | Gelo | Veneno | 100 | 10-22 |
| Serpente Venenosa | Floresta Sombria | 4 | 75 | 28 | 0 | 6 | 82 | 22 | 20 | 8 | controlador | Picada Venenosa | Gelo | - | Veneno | 120 | 10-20 |
| Orc Saqueador | Montanhas do Norte | 4 | 140 | 38 | 0 | 12 | 78 | 6 | 10 | 10 | agressivo | Golpe Brutal | Arcano | - | - | 170 | 15-30 |
| Troll da Floresta | Floresta Sombria | 5 | 210 | 42 | 0 | 18 | 75 | 3 | 4 | 5 | resistente | Regeneração, Esmagar | Fogo | Natureza | - | 280 | 25-45 |
| Guardião Corrompido | Montanhas do Norte | 6 | 220 | 30 | 46 | 20 | 82 | 6 | 10 | 8 | magico | Raio Corrompido | Fogo | Natureza | - | 400 | 40-70 |
| Dragão Jovem | Montanhas do Norte | 8 | 380 | 58 | 60 | 26 | 85 | 8 | 18 | 12 | chefe | Golpe de Cauda, Sopro Flamejante | Gelo | Fogo | - | 900 | 100-150 |

Drops: Lobo Selvagem (Poção de Vida Menor 25%; Presa de Lobo 60%) · Goblin (Poção de Mana Menor 20%) · Morcego das Cavernas (nenhum) · Aranha Gigante (Poção de Vida Menor 30%; Teia Espessa 60%) · Esqueleto Guerreiro (Poção de Vida Menor 30%) · Serpente Venenosa (Poção de Mana Menor 30%) · Orc Saqueador (Poção de Vida Menor 40%) · Troll da Floresta (Poção de Vida Menor 50%) · Guardião Corrompido (Poção de Mana Menor 60%) · Dragão Jovem (Poção de Vida Menor 100%)

### 11.4 Habilidades dos monstros

| Habilidade | Mult. (pm) | Elemento | Mágica | Recarga | Efeito | Cura |
| --- | --- | --- | --- | --- | --- | --- |
| Dilacerar | 1.3 | Físico | não | 3 | sangramento (50%) | - |
| Adaga Suja | 1 | Físico | não | 2 | veneno (60%) | - |
| Teia Pegajosa | 0.7 | Físico | não | 3 | lento (90%) | - |
| Picada Venenosa | 1 | Veneno | não | 2 | veneno (80%) | - |
| Golpe de Osso | 1.4 | Físico | não | 3 | - | - |
| Sugar Sangue | 0.9 | Físico | não | 3 | - | 0.6 |
| Golpe Brutal | 1.5 | Físico | não | 3 | atordoado (30%) | - |
| Esmagar | 1.6 | Físico | não | 3 | - | - |
| Regeneração | - | Físico | não | 4 | auto-cura | 0.15 |
| Raio Corrompido | 1.5 | Natureza | sim | 2 | enfraquecido (50%) | - |
| Sopro Flamejante | 1.5 | Fogo | sim | 3 | queimando (80%) | - |
| Golpe de Cauda | 1.4 | Físico | não | 3 | atordoado (35%) | - |

### 11.5 Encontros

| Id | Nome | Nível rec. | Monstros | Fuga |
| --- | --- | --- | --- | --- |
| e1 | Lobo na estrada | 1 | Lobo Selvagem | permitida |
| e2 | Goblins saqueadores | 2 | Goblin, Goblin | permitida |
| e3 | Morcegos da caverna | 2 | Morcego das Cavernas, Morcego das Cavernas | permitida |
| e4 | Alcateia | 3 | Lobo Selvagem, Lobo Selvagem, Morcego das Cavernas | permitida |
| e5 | Teia na floresta | 3 | Aranha Gigante | permitida |
| e6 | Ossos inquietos | 3 | Esqueleto Guerreiro | permitida |
| e7 | Serpente do pântano | 4 | Serpente Venenosa | permitida |
| e8 | Orc saqueador | 4 | Orc Saqueador | permitida |
| e9 | Troll da ponte | 5 | Troll da Floresta | permitida |
| e10 | Guardião Corrompido | 6 | Guardião Corrompido | bloqueada |
| e11 | Dragão Jovem | 8 | Dragão Jovem | bloqueada |
| e12 | Acampamento goblin | 4 | Goblin, Goblin, Goblin | permitida |
| e13 | Guardiões da câmara | 4 | Aranha Gigante, Goblin, Goblin | permitida |

### 11.6 Catálogo de itens

| Id | Nome | Categoria | Raridade | Slot | Compra | Venda | Bônus (b atributos, d diretos, p %, rs resistência %) | Requisitos |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| espada_ferro | Espada de Ferro | equip | Comum | Arma principal | 40 | 16 | d{"atk":5} p40 | - |
| adaga | Adaga Afiada | equip | Comum | Arma principal | 30 | 12 | d{"atk":3,"crit":2} p30 | - |
| arco_curto | Arco Curto | equip | Comum | Arma principal (2 mãos) | 35 | 14 | d{"atk":4,"prec":2} p35 | - |
| cajado_carvalho | Cajado de Carvalho | equip | Comum | Arma principal (2 mãos) | 35 | 14 | d{"mag":5} p35 | - |
| machado | Machado de Guerra | equip | Incomum | Arma principal (2 mãos) | 90 | 36 | d{"atk":11} p90 | {"lv":2,"str":10} |
| espada_longa | Espada Longa | equip | Incomum | Arma principal | 120 | 48 | b{"str":1} d{"atk":8} p120 | {"lv":3} |
| arco_longo | Arco Longo de Teixo | equip | Raro | Arma principal (2 mãos) | 260 | 104 | d{"atk":9,"prec":3} p260 | {"lv":4,"dex":12} |
| cajado_arcano | Cajado Arcano | equip | Raro | Arma principal (2 mãos) | 280 | 112 | b{"int":2} d{"mag":8} p280 | {"lv":4,"int":12} |
| adaga_sombria | Adaga das Sombras | equip | Raro | Arma principal | 240 | 96 | b{"agi":2} d{"atk":6,"crit":5} p240 | {"lv":4} |
| lamina_esmeralda | Lâmina Esmeralda | equip | Épico | Arma principal | 420 | 168 | d{"atk":14} p420 rs{"Veneno":10} | {"lv":5} |
| escudo_madeira | Escudo de Madeira | equip | Comum | Mão secundária | 30 | 12 | d{"def":2} p30 | - |
| escudo_ferro | Escudo de Ferro | equip | Incomum | Mão secundária | 110 | 44 | b{"vit":1} d{"def":4} p110 | {"lv":2,"str":9} |
| grimorio | Grimório de Aprendiz | equip | Comum | Mão secundária | 45 | 18 | d{"mag":4} p45 | - |
| capuz_couro | Capuz de Couro | equip | Comum | Cabeça | 25 | 10 | d{"def":1} p25 | - |
| elmo_ferro | Elmo de Ferro | equip | Incomum | Cabeça | 80 | 32 | d{"def":3} p80 | - |
| tiara | Tiara de Ferro Verde | equip | Épico | Cabeça | 320 | 128 | b{"int":2} d{"mag":4,"def":2} p320 rs{"Natureza":10} | {"lv":4} |
| gibao_couro | Gibão de Couro | equip | Comum | Peitoral | 35 | 14 | d{"def":2} p35 | - |
| cota_malha | Cota de Malha Velha | equip | Comum | Peitoral | 45 | 18 | d{"def":4} p45 | - |
| manto_aprendiz | Manto de Aprendiz | equip | Comum | Peitoral | 30 | 12 | d{"def":1,"mag":2} p30 | - |
| colete_escuro | Colete Escuro | equip | Comum | Peitoral | 38 | 15 | b{"agi":1} d{"def":2} p38 | - |
| couraca_aco | Couraça de Aço | equip | Incomum | Peitoral | 150 | 60 | d{"def":7} p150 | {"lv":3,"vit":10} |
| tunica_arcana | Túnica Arcana | equip | Raro | Peitoral | 220 | 88 | b{"int":2} d{"def":3,"mag":5} p220 | {"lv":3,"int":11} |
| luvas_couro | Luvas de Couro Curtido | equip | Comum | Mãos | 20 | 8 | d{"def":1} p20 | - |
| luvas_ferro | Manoplas de Ferro | equip | Incomum | Mãos | 70 | 28 | d{"def":2,"atk":2} p70 | - |
| calcas_couro | Calças de Couro Reforçado | equip | Comum | Pernas | 25 | 10 | d{"def":1} p25 | - |
| grevas_ferro | Grevas de Ferro | equip | Incomum | Pernas | 85 | 34 | d{"def":3} p85 | - |
| botas_couro | Botas de Couro | equip | Comum | Pés | 25 | 10 | b{"agi":1} p25 | - |
| botas_vento | Botas do Vento | equip | Raro | Pés | 200 | 80 | b{"agi":2} d{"ini":4,"esq":3} p200 | {"lv":3} |
| amuleto_madeira | Amuleto de Madeira | equip | Comum | Pescoço | 40 | 16 | b{"vit":1} p40 | - |
| talisma_rubro | Talismã Rubro | equip | Incomum | Pescoço | 120 | 48 | p120 rs{"Fogo":15} | - |
| colar_presas | Colar de Presas | equip | Incomum | Pescoço | 100 | 40 | d{"crit":3,"prec":2} p100 | - |
| escama_dragao | Escama do Dragão Verde | equip | Lendário | Pescoço | 900 | não vende | b{"vit":2,"int":2} d{"def":3} p900 rs{"Natureza":15,"Veneno":15} | {"lv":6} |
| anel_ferro | Anel de Ferro | equip | Comum | Anel | 35 | 14 | b{"str":1} p35 | - |
| anel_prata | Anel de Prata | equip | Incomum | Anel | 95 | 38 | b{"dex":1} d{"prec":2} p95 | - |
| anel_safira | Anel de Safira | equip | Raro | Anel | 210 | 84 | b{"int":2} d{"mp":10} p210 | - |
| anel_vigor | Anel do Vigor | equip | Raro | Anel | 200 | 80 | b{"vit":1} d{"hp":20} p200 | - |
| pocao_vida | Poção de Vida Menor | cons | Comum | - | 15 | 6 | p15 | - |
| pocao_vida2 | Poção de Vida | cons | Incomum | - | 45 | 18 | p45 | - |
| pocao_mana | Poção de Mana Menor | cons | Comum | - | 18 | 7 | p18 | - |
| antidoto | Antídoto | cons | Comum | - | 20 | 8 | p20 | - |
| unguento | Unguento Curativo | cons | Incomum | - | 22 | 8 | p22 | - |
| erva_cura | Erva-curadeira | mat | Comum | - | 4 | 1 | p4 | - |
| presa_lobo | Presa de Lobo | mat | Comum | - | 8 | 3 | p8 | - |
| teia | Teia Espessa | mat | Comum | - | 6 | 2 | p6 | - |
| cristal_verde | Cristal Verde | mat | Incomum | - | 25 | 10 | p25 | - |
| seiva | Amostra de Seiva Corrompida | quest | Incomum | - | - | não vende | - | - |
| mapa_goblin | Mapa dos Goblins | quest | Incomum | - | - | não vende | - | - |
| registro_antigo | Registro Antigo | quest | Incomum | - | - | não vende | - | - |
| fragmento_verde | Fragmento com Símbolo Verde | quest | Raro | - | - | não vende | - | - |
| curio | Objeto Curioso | outros | Comum | - | 1 | 1 | p1 | - |

### 11.6b Lojas

**Forja de Brunnar** (Brunnar, o ferreiro), compra: equip. Estoque: Espada de Ferro (∞), Adaga Afiada (∞), Arco Curto (∞), Cajado de Carvalho (∞), Grimório de Aprendiz (∞), Escudo de Madeira (∞), Capuz de Couro (∞), Gibão de Couro (∞), Luvas de Couro Curtido (∞), Calças de Couro Reforçado (∞), Botas de Couro (∞), Amuleto de Madeira (∞), Anel de Ferro (∞), Machado de Guerra (1), Espada Longa (2), Escudo de Ferro (2), Elmo de Ferro (2), Couraça de Aço (1), Manoplas de Ferro (2), Grevas de Ferro (2), Anel de Prata (1)

**Casa de Ervas** (Lysa, a herbalista), compra: cons, mat. Estoque: Poção de Vida Menor (∞), Poção de Mana Menor (∞), Poção de Vida (5), Antídoto (∞), Unguento Curativo (8), Erva-curadeira (∞)

### 11.7 Regiões

| Região | Nível rec. | Estado inicial |
| --- | --- | --- |
| Vila de Arvendal | 1 | aberta |
| Floresta Sombria | 2 | bloqueada |
| Caverna dos Goblins | 4 | bloqueada |
| Montanhas do Norte | 6 | bloqueada |

Estabelecimentos de Arvendal conectados na aba Vila: Praça Central, Forja de Brunnar, Casa de Ervas, Taverna do Javali Dourado, Arquivo da Vila (Fase F) e Portão/Mapa. O Diário de campanha (Fase F) reúne as missões do Prólogo e do Capítulo I.

### 11.8 Locais

| Id | Região | Nome | Início | Achável explorando | Pré-requisito (pre) | Acesso (req) | Obs. | Encontro fixo |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| praca | arvendal | Praça Central | sim | não | - | - | 2 | - |
| taverna | arvendal | Taverna do Javali Dourado | sim | não | - | - | 2 | - |
| forja | arvendal | Forja de Brunnar | sim | não | - | - | 1 | - |
| ervas | arvendal | Casa de Ervas | sim | não | - | - | 1 | - |
| portao | arvendal | Portão da Vila | sim | não | - | - | 1 | - |
| arquivo | arvendal | Arquivo da Vila | sim | não | - | - | 3 | - |
| f_entrada | floresta | Trilha da Entrada | sim | não | - | - | 3 | - |
| f_clareira | floresta | Clareira Antiga | não | sim | o_ent_marcas,o_ent_pegadas | - | 3 | e1 (exige o_cla_pedras) |
| f_bosque | floresta | Bosque Corrompido | não | sim | clareira_limpa,o_cla_pedras | - | 3 | e5 (exige o_bos_seiva) |
| f_ruinas | floresta | Ruínas Esquecidas | não | sim | pista_corrupcao | pista_corrupcao | 2 | e6 (exige o_rui_pilares) |
| f_trilhacav | floresta | Trilha da Caverna | não | não | - | - | 1 | - |
| c_entrada | caverna | Entrada da Caverna | sim | não | - | - | 2 | - |
| c_tuneis | caverna | Túneis Subterrâneos | não | sim | o_cen_fumaca,o_cen_ecos | - | 2 | e2 (exige o_tun_marcas) |
| c_deposito | caverna | Depósito dos Goblins | não | sim | tuneis_limpo | - | 2 | e3 (exige o_dep_selos) |
| c_acamp | caverna | Acampamento Goblin | não | sim | tuneis_limpo,deposito_limpo | - | 3 | e12 (exige o_aca_tendas) |
| c_camara | caverna | Câmara Principal | não | não | - | acamp_limpo | 2 | e13 (exige o_cam_trono) |
| m_trilha | montanhas | Trilha das Montanhas | sim | não | - | - | 2 | - |
| m_acamp | montanhas | Acampamento Abandonado | não | sim | o_mt_vento,o_mt_degraus | - | 2 | - |
| m_passagem | montanhas | Passagem Rochosa | não | sim | o_mac_diario | - | 2 | e8 (exige o_pas_pedras) |
| m_mirante | montanhas | Mirante do Norte | não | sim | passagem_livre | passagem_livre | 1 | - |
| m_ruinas | montanhas | Ruínas Antigas | não | sim | passagem_livre,viu_vale | passagem_livre | 1 | e9 (exige o_mru_pilares) |

### 11.9 NPCs, eventos e tesouros

| NPC | Local | Blocos de diálogo |
| --- | --- | --- |
| Ancião Orvald | praca | 18 |
| Marga, a taverneira | taverna | 7 |
| Brunnar, o ferreiro | forja | 3 |
| Lysa, a herbalista | ervas | 7 |
| Tomas, o guarda | portao | 10 |
| Bento, o lenhador | praca | 4 |
| Eron, o caçador | f_clareira | 2 |
| Mara, a exploradora | c_entrada | 2 |
| Garn, o viajante | m_trilha | 1 |

Missões principais da Fase F (todas com objetivos por predicado e recompensas únicas):

| Ordem | Missão | Capítulo | Conclusão (obrigatórios) | Recompensa |
| --- | --- | --- | --- | --- |
| 1 | A Badalada na Mata | Prólogo | Chegar a Arvendal (cena), Tomas, Bento, marcas na entrada, vencer `fx_lobo`, raízes na clareira, relato a Orvald | 30 XP, 15 ouro, Poção de Vida Menor |
| 2 | Vozes de Arvendal | Capítulo I | Orvald, Lysa, Tomas, Marga e relato a Orvald | 40 XP, 20 ouro, Poção de Mana Menor |
| 3 | A Seiva Escura | Capítulo I | Bosque, chão/água junto às raízes, vencer `fx_aranha`, coletar `seiva` e entregá-la a Lysa | 60 XP, 30 ouro, Poção de Vida Menor |
| 4 | O Arquivo Esquecido | Capítulo I | Orvald, Arquivo da Vila, registros, símbolo e retorno a Orvald (primeira menção ao Dragão Verde) | 70 XP, 35 ouro, Poção de Mana Menor |
| 5 | Rastros Sob a Pedra | Capítulo I | Tomas, rastros de goblins, Acampamento Goblin, vencer `fx_acamp`, fragmento e retorno a Orvald | 90 XP, 50 ouro, Poção de Vida |

| Evento | Local | Condição | Opções |
| --- | --- | --- | --- |
| Caçador perdido | f_entrada | aceitou_invest | 3 |
| Rastros pequenos | f_clareira | clareira_limpa,o_cla_musgo | 1 |
| A árvore doente | f_bosque | bosque_limpo,o_bos_chao | 2 |
| Inscrições antigas | f_ruinas | ruinas_limpa,o_rui_laje | 2 |
| O mapa dos goblins | c_camara | cap1_fim | 1 |
| O vale coberto de névoa | m_mirante | o_mir_luneta | 1 |
| Portas seladas | m_ruinas | ruinas_m_limpa | 2 |

| Tesouro | Local | Requisito | Conteúdo |
| --- | --- | --- | --- |
| Baú coberto de musgo | f_clareira | clareira_limpa | g:35, i:Poção de Vida Menor, i:Luvas de Couro Curtido |
| Baú das ruínas | f_ruinas | - | g:60, i:Poção de Mana Menor, i:Poção de Mana Menor, i:Lâmina Esmeralda |
| Caixas roubadas | c_deposito | deposito_limpo | g:50, i:Poção de Vida Menor, i:Poção de Vida Menor, i:Calças de Couro Reforçado |
| Cofre do líder goblin | c_camara | cap1_fim | g:120, i:Poção de Vida Menor, i:Tiara de Ferro Verde |
| Relicário das ruínas | m_ruinas | ruinas_m_limpa | g:80, i:Escama do Dragão Verde |
| Mochila esquecida | m_acamp | - | g:40, i:Poção de Mana Menor, i:Botas de Couro |

Encontros aleatórios (ids de ENC): floresta: e1 e1 e5 e6 e7 · caverna: e2 e3 e2 e3 e4 · montanhas: e8 e8 e9

## 12. Changelog

| Versão | Mudança |
| --- | --- |
| 0.1 | Fase A: interface, navegação, criação de personagem, mapa, salvamento, exportar/importar |
| 0.2 | Fase B: atributos efetivos, fórmulas centralizadas, XP e níveis, distribuição transacional, habilidades cadastradas, migração de save v1 para v2 |
| 0.3 | Fase C: combate por turnos, 10 monstros, status, elementos, IA, recompensas, derrota, fuga, bestiário |
| 0.3.1 | Iniciativa: jogador age primeiro em cerca de 95% dos combates (`CFG.iniPrimeiro`) |
| 0.4 | Combate animado: log revelado linha a linha com snapshots, barras de vida animadas, números flutuantes, efeitos de ataque e dano, ambiente por região, botão Pular animação |
| 0.5 | Fase D: mapa de Eldoria e mapas das 4 regiões (SVG), 21 locais, 7 NPCs, 8 eventos, 5 tesouros, flags, desbloqueio narrativo, exploração com encontros aleatórios e fixos ligados ao combate, histórico de exploração, save v3 |
| 0.6 | Exploração aprofundada: observações por local (XP e flags), locais ocultos e encontros fixos travados por pré-requisitos, descrições reescritas em estilo mestre de jogo, narração ao chegar e antes de lutas, novos NPCs e diálogos por progresso, vinhetas aleatórias, benchmarking documentado |
| 0.7 | Fase E: catálogo estruturado (48 itens), 10 slots de equipamento, atributos efetivos com bônus de equipamento ligados ao combate, comparação, consumíveis, ferreiro e alquimista com compra e venda, transações atômicas, histórico econômico, save v4 com migração |
| 0.8 | Inventário e loja redesenhados: boneco de equipamento estilo Diablo, filtros por ícones SVG, tipo visível em cada item, comparação automática ao selecionar equipamento (mochila e loja), Comprar desativado sem ouro, remoção de informações inúteis, lore inicial em todos os 48 itens, ferramentas de teste ampliadas |
| 0.8.1 | Melhorias na loja: indicador de posse (equipado e/ou quantidade no inventário) apenas quando o jogador possui o item, prévia de comparação rápida na lista de compra e abertura dos detalhes/comparação em modal pop-up em telas mobile (≤ 760px) |
| 0.8.2 | HUD e inventário: exibição numérica de vida e mana (`atual/máximo`) dentro das barras do cabeçalho principal e filtro automático do inventário por slot ao clicar em uma peça do boneco de equipamento |
| 0.8.3 | HUD e navegação: barra de experiência (`XP atual/próximo`) no cabeçalho com ouro reposicionado no topo direito; menu de abas sem sobreposição de texto, sem barra de rolagem visível, com suporte a toque e setas laterais automáticas (`‹`/`›`) quando houver overflow |
| 0.8.4 | Vila conectada aos serviços reais (Praça, Forja, Casa de Ervas, Taverna com descanso rápido e Mapa); aba Combate restrita a patrulhas de regiões desbloqueadas (simulação livre movida para Ferramentas de teste); Bestiário consultável na aba Diário; testes de atributo efetivo (`chkChance`) em eventos de exploração |
| 0.8.5 | Regras de exploração e imersão: substituição do breadcrumb por barra de Atlas de Eldoria; bloqueio dos serviços da Vila à distância quando fora de Arvendal; exigência de recuar até a entrada da região antes de viajar para outra região, com risco de emboscada na retirada |
| 0.9 | Fase F: campanha Prólogo + Capítulo I com 5 missões sequenciais por predicados, capítulos e flags narrativas no `exp`, diálogos ramificados com escolhas persistentes (Orvald/Lysa/Tomas/Marga/Bento), cenas, Diário de campanha com progresso real, marcadores de missão no mapa/HUD, itens de missão (`registro_antigo`, `fragmento_verde`), Arquivo da Vila, save v5 com migração derivada sem duplicar recompensas |
| 0.9.1 | Interação embutida: log/chat no painel do local substituindo pop-ups de diálogo/evento/exame/tesouro/exploração (sem reset de rolagem), conversas abertas com todos os assuntos exploráveis até encerrar, ações do local agrupadas e redesenhadas (ícones, grupos, selos de missão), assuntos novos para Eron/Mara/Garn |
| 0.9.2 | Refinamento imersivo do log: instância por local (limpa ao mover-se), dock sticky inferior sempre visível ao interagir (sem rolagem programática), digitação progressiva rápida de falas do jogador/NPC com fila e clique-para-pular, rótulo do falante com o nome do personagem, registro recente compacto minimizável |
| 0.9.3 | Dimensionamento do registro de interação: log em conversa até 480px/52dvh (modo livre compacto 230px), opções com rolagem própria e teto total do dock pela viewport — duas trocas longas visíveis sem rolagem interna |
| 1.0 | Fase G: camada central de persistência (envelope com checksum, debounce 700ms + checkpoints imediatos, backup verificado e recuperação, indicador de estado), save v6 com meta da campanha, combate em andamento persistido e restaurado sem regrant, exportação/importação por arquivo JSON com resumo/confirmação/rollback, validações semânticas e reparos na migração (uids, slots, duas mãos, missões concluídas), auditoria de responsividade nas 5 resoluções de referência |
| 1.1 | Revisão visual integral (“códice de campanha”): tokens novos (pergaminho esverdeado, floresta primária, latão, oxblood), painéis-fólio de cantos vivos sem sombra interna dupla, botões/abas em verde-floresta, selo-espiral como assinatura narrativa, hierarquia editorial (títulos com régua), foco em latão e respiro da tela inicial — sem alterar regras, dados ou persistência |

## 13. Como manter esta documentação

1. Alterou o jogo: rode `node gerar-docs.js jogo.html DOCUMENTACAO.md` (as seções **\[geradas\]** 10 e 11 se atualizam sozinhas).
2. Adicione uma linha ao changelog em `docs-manual-2.md` e atualize a versão no cabeçalho de `docs-manual-1.md`.
3. Se uma regra, premissa ou limitação mudou, edite apenas o trecho correspondente em `docs-manual-1.md` ou `docs-manual-2.md`.
4. Se algum campo de fórmula aparecer como "(sem descrição)", acrescente-o em `FDESC`.