# Game Design Quest

Esta quest foi baseado no jogo que estou construino, Apex Hunter Idle.

## Diagramas do Core Loop e Meta Loop (Mermaid)

```mermaid
flowchart TD
    %% Node Styles
    classDef action fill:#2a1f3d,stroke:#a15efc,stroke-width:2px,color:#fff;
    classDef gate fill:#1b2a47,stroke:#3b82f6,stroke-width:2px,color:#fff;
    classDef reward fill:#1e3d2f,stroke:#10b981,stroke-width:2px,color:#fff;
    classDef danger fill:#4a1525,stroke:#ef4444,stroke-width:2px,color:#fff;

    subgraph Core_Loop [Core Loop - 60 Second Cycle]
        Start((Cycle Start)) --> Siphon[1. SIPHON: Gather Hides/Essences]:::action
        Siphon --> CheckSiphon{Node Exhausted\nor Active DoT?}:::gate
        
        CheckSiphon -->|Yes: Risk of Death| Damage[Take Damage over Time - DoT]:::danger
        CheckSiphon -->|No: Success| Forge[2. FORGE: Process & Craft Equipment]:::action
        Damage --> FailForward[Recovery: Gain Profession XP + Pity Rate]:::reward
        
        Forge --> CheckForge{Crafting Success?}:::gate
        CheckForge -->|Failure: Lose Materials| FailForward
        CheckForge -->|Success: Equipped Item| Purge[3. PURGE: Start Dungeon]:::action
        
        Purge --> Combat{Dungeon Boss Check\nEvasion/DPS Gate}:::gate
        Combat -->|Defeat: Enrage/HP < 20%| FailForward
        Combat -->|Victory: Combo Engine| LootBag[Loot Bag: Active Claim]:::reward
        
        LootBag --> Claim[Click CLAIM REWARDS]:::action
        Claim --> Bank[(Infinite Capacity Storage)]:::reward
        Bank --> Start
    end

    subgraph Meta_Loop [Meta Loop - Mid-Term Progression]
        Bank --> Dungeons[Farming Rank G to S Dungeons]:::action
        Dungeons --> Rep[Guild Reputation Accumulation]:::reward
        Rep --> Trials{Promotion Trials\nArtisan / Magnate / Hunter}:::gate
        Trials --> RankUp[Rank Up: Unlock Areas, Recipes and Tools]:::reward
        RankUp --> MotherSystem[Save the Mother: Resource Drain]:::danger
        MotherSystem --> Degrade{Inactivity/Real Time\nMother HP Decays}:::gate
        Degrade -->|Critical HP| Mourning[Mourning Phase: UI Restriction]:::danger
        Degrade -->|Stable HP| Core_Loop
        Mourning --> Recovery[Spend Healing Essences at Scale]:::action
        Recovery --> Core_Loop
    end
```

## Texto do Arco Narrativo

**Objetivo Narrativo:** Salvar a mãe da corrupção mágica do mundo enquanto o jogador se transforma de um sobrevivente miserável no topo absoluto da guilda dos caçadores.

A história se inicia no Rank G, em uma ruela escura e imunda, onde o jogador executa trabalhos braçais humilhantes e manuais para obter míseras moedas e restos de minério. O ponto de virada ocorre quando um Hunter S-Rank resolve intervir em uma invasão que mataria o jogador, atirando-lhe um saco de espólios de 300 moedas, gerando a fagulha de ambição ("Eu quero esse poder"). A consequência narrativa é a escalada constante: para obter recursos avançados e purificar a infecção de sua mãe, o caçador precisa adentrar masmorras cada vez mais profundas, sacrificando sua humanidade física para adotar as três identidades visuais da interface (Corrompido, Estabilizado, Soberano). A conexão mecânica-trama é invisível: o jogador sente na pele a transição do esforço manual e doloroso do início (Squeeze / Rank G) para a automação e sensação de domínio divino com magias no late-game (Release / Rank S), onde os cliques dão lugar à pura simulação matemática de poder.

## Design do Core Loop e Mecânicas

Três Verbos de Ação

1. **Sifão de Essência (Sifonar/Coletar):** Extrair matérias-primas e essências mágicas de nós ativos e biológicos em zonas de risco (Duração do ciclo: 20s).
2. **Forge (Forjar/Alquimizar):** Processar os insumos coletados no banco infinito para fabricar equipamentos ou poções com mecânica de Fail Forward (Duração: 15s).
3. **Purge (Purgar/Combater):** Iniciar incursões em Dungeons com combate turn-based automático e interferência opcional do Combo Engine (Duração: 25s).

## Tempo de Ciclo e Pacing

O ciclo completo de preparação dura exatamente 60 segundos de interação ativa. O pacing alterna de forma cirúrgica:

- **Squeeze (Aperto - 45s):** Coleta e combate sob risco de dano por tempo (DoT) ou falha tática. O inventário e a vida do jogador chegam ao limite, gerando tensão.
- **Release (Alívio - 15s):** O momento em que o jogador abre o Loot Bag no final da dungeon, resgata os materiais garantidos e aplica upgrades definitivos sem perdas na forja.

## Feedback Loops

### Loop Positivo (Amplificação de Poder)

[Vitória na Dungeon] ➔ [Drops de Runic Dust / Minérios Raros] ➔ [Upgrades na Forja / Encantamentos] ➔ [Aumento de Battle Power (BP)] ➔ [Desbloqueio de Ranks mais Altos]

Cada vitória garante materiais que aceleram a velocidade de fabricação, diminuindo o tempo de "Squeeze" e aumentando o multiplicador de ouro de forma exponencial.

### Loop Negativo (Estabilizador de Economia)

[Progresso no Meta Loop] ➔ [Aumento de Custos no Banco / Estações] ➔ [Deterioração de HP da Mãe] ➔ [Desvio de Recursos para Cura] ➔ [Estabilização da Inflação]

À medida que o jogador acumula poder, os custos das estações de trabalho escalam em progressão geométrica na Guild Store. Adicionalmente, a infecção da mãe consome recursos com maior frequência e exigência de raridade, forçando o jogador a desviar sua capacidade produtiva de ouro puro de volta para a sustentação, impedindo o snowballing econômico descontrolado antes do limite do jogo base.

## Estrutura de Progressão: Opção A (Linear)

Para o protótipo da aula, o design adota a estrutura Linear, focada em micro-deadlines e escalada de dificuldade de forma dramática:

- Ciclos 1–3 (Rank G - Sobrevivência): Foco exclusivo na extração manual de recursos, culminando na fabricação do Porrete para atingir os 275 de Battle Power necessários para o teste da Guilda.
- Ciclo 4 (Ponto de Virada): O evento do S-Rank Hunter que destrói a horda e entrega as 300 moedas, alterando as regras do mercado e liberando a primeira compra de ferramenta.
- Ciclo 5 (Clímax do Arco Curto): O teste de admissão da Guilda contra o chefe Dire Wolf na masmorra Feral Thicket. A vitória altera o mundo, desbloqueia o Rank G- e atualiza a interface visualmente do tema Corrompido para o tema Estabilizado.

## Personagens e Comportamentos

- **Player (O Sobrevivente):** Agente ativo. Suas capacidades dependem dos equipamentos e do nível de Maestria de classe. Tem a agência de intervir manualmente no combate por meio do Combo Engine para encurtar lutas difíceis.
- **Mãe (O Ponto de Retenção):** NPC passivo que drena recursos constantemente (1% a cada 2h de jogo inativo no mid-game). Seu comportamento afeta a ambientação: se a vida zerar, o jogo entra em luto de 24 horas, alterando os diálogos da interface para tragédia.
- **Inimigo (Monarcas / Chefes de Dungeon):** Possuem rotinas de combate estruturadas em fases e testes de atributo (DPS check, Evasion check e Sustain check). O enrage é ativado após 50 turnos, forçando o jogador a equilibrar sua build defensiva com poder de ataque para evitar a derrota automática.

## Condições de Vitória e Derrota

### Vitória

A cura da mãe e a derrota do Soberano do Vazio no Trono Cósmico. A vitória não é representada por um número no placar, mas pelo desaparecimento definitivo da barra de deterioração da mãe na UI e a liberação da transição para a DLC Monarca, onde os Ranks normais são substituídos pela barra de usurpação de territórios cósmicos.

### Derrota

A morte da mãe por negligência ou a derrota em um teste de promoção. A derrota não deleta o save do caçador, mas aplica penalidades de custos no mercado da guilda de até 5x o valor normal para obter medicamentos de ressurreição, ensinando o jogador que a inatividade tem um custo operacional alto no ecossistema do jogo.

## Economia do Jogo

### 1. Classificação dos Recursos

#### 1.1. Recurso Suave (Soft Currency) - Ouro Terreno
*   **Origem:** Drop passivo por abates em dungeons e recompensas de conclusão de masmorras.
*   **Utilidade na Lore:** Representa o poder financeiro e de influência do caçador frente aos mercadores do continente de Aethermoor.
*   **Impacto no Loop:** Usado para adquirir as ferramentas de mineração de nível superior, estações de trabalho aprimoradas e receitas adicionais exclusivas na Guild Store. Age como um limitador de velocidade de progressão técnica das profissões.

#### 1.2. Recursos Duros (Hard Resources) - Essências, Minérios e Runic Dust
*   **Origem:** Mineração direta, colheita de plantas, sfonamento de nós elementais e batch-looting de monstros em dungeons de elite.
*   **Utilidade na Lore:** Fragmentos da energia vital e física do continente que sofre com o avanço da Mana Infection.
*   **Impacto no Loop:** Impossíveis de serem comprados com ouro comum, exigem esforço manual e investimento ativo de tempo (Squeeze). São consumidos diretamente para criar armas, armaduras leves de Rangers, poções de cura para a masmorra subsequente e, fundamentalmente, como o insumo cirúrgico para estabilizar a infecção de sua mãe.

---

### 2. Tabelas de Equilíbrio Econômico e Progressão

#### 2.1. Balanço de Ganhos por Incursão (Dungeons)

Abaixo estão os multiplicadores padronizados por faixa de nível de dungeon (Dungeons 1 a 10):

| Rank da Dungeon | Ouro Base por Conclusão | Chance de Drop Comum (Insumo) | Chance de Drop Raro (Gems/Essences) |
| :--- | :---: | :---: | :---: |
| **Rank G** (Masmorras 1-2) | `R$ 50` a `R$ 200` | 85% | 1% |
| **Rank F** (Masmorras 3-4) | `R$ 200` a `R$ 400` | 80% | 2% |
| **Rank E** (Masmorras 5-7) | `R$ 500` a `R$ 1.000` | 75% | 3% |
| **Rank D** (Masmorras 8-9) | `R$ 1.500` a `R$ 3.000` | 70% | 5% |
| **Rank C** (Masmorra 10) | `R$ 3.000` a `R$ 6.000` | 65% | 8% |

---

#### 2.2. Tabela de Custos e Upgrade da Guild Store (Progression Gates)

Investimento obrigatório de ouro acumulado para amplificação da taxa de coleta e desbloqueio de novas camadas de recursos:

| Equipamento / Estação | Custo em Ouro | Material de Forja Adicional | Quantidade Requerida no Banco |
| :--- | :---: | :--- | :---: |
| **Martelo de Ferro** (Smithing F) | `R$ 500` | Ferro Bruto (*Mineração F*) | 10 |
| **Bigorna de Bronze** (Smithing G+) | `R$ 1.200` | Cobre Refinado (*Mineração G*) | 25 |
| **Forja de Aço** (Smithing E) | `R$ 3.500` | Aço Temperado (*Mineração E*) | 15 |
| **Mesa de Alquimia** (Alquimia D) | `R$ 8.000` | Essência de Fogo (*Sifão D*) | 20 |
| **Bancada de Encantamento** (Enchant A) | `R$ 25.000` | Cristal de Mana Focado (*Mage Path*) | 5 |

---

#### 2.3. Tabela de Dreno de Recursos (Save the Mother)

Evolução do custo e degradação da Mana Infection da mãe, servindo como o grande sumidouro de recursos para conter a inflação da economia base:

| Rank Ativo do Jogador | Taxa de Deterioração de HP (Inativo) | Recurso de Cura Necessário | Quantidade por Dose de Estabilização |
| :--- | :---: | :--- | :---: |
| **Ranks G a F** | Estabilizada (Narrativa) | Erva de Moonflower | 5 |
| **Rank E** | 1% a cada 2 horas | Poção de Cura Menor | 10 |
| **Rank D** | 1.5% a cada 2 horas | Essência de Natureza Pura | 15 |
| **Rank C** | 2% a cada 2 horas | Elixir Estabilizador Médio | 20 |
| **Rank B a A** | 2.5% a cada 2 horas | Cristal Celestial (*Dungeons A*) | 5 |
| **Rank S** (Endgame) | 3% a cada 2 horas | Essência Soberana (*Endgame*) | 10 |

## Pontos de Interação, Game Feel e Polimento

### Inputs e Resposta

O protótipo responde de maneira instantânea ao mouse e toques na tela (Mobile). A janela do Combo Engine é de 200ms para cliques perfeitos, adaptando-se em tempo real para celulares com baixa taxa de atualização para evitar lag de toque.

### Animações e Câmera

- **Coleta/Craft:** O botão de ação treme e sofre hit stop (parada de 0.1s no frame de impacto) ao concluir uma barra ou poção, soltando partículas físicas correspondentes ao elemento (ex: lascas de ferro ou fagulhas mágicas).
- **Combate:** A câmera aplica um efeito de screen shake proporcional ao dano causado pelos acertos críticos ou pelo Combo Engine.

### Áudio e Feedback Sensorial

- **Skins de Áudio:** O clique inicial no Rank G soa abafado e "sujo" (som de madeira lascada ou metal enferrujado). No Rank A (Soberano), os efeitos sonoros mudam para tons cristalinos e harmônicos (sinos e ecos cósmicos).
- **Modulação em Camadas:** A trilha sonora reage dinamicamente às fases da masmorra:
  - Camada de Alerta (Exploração): Batida instrumental abafada e minimalista.
  - Camada de Conflito (Combate): Percussão pesada com adição de metais e guitarras sintéticas.
  - Camada de Alívio (Loot Bag): Fade out dos tambores de guerra e entrada de sopros ascendentes ao clicar em resgatar recompensas.


## Autoavaliação do Protótipo

| Critério de Validação | Status | Justificativa |
|---|---|---|
| Meu loop conta uma história sem cutscene? | [X] Sim | Toda a narrativa de ascensão e a deterioração da mãe são transmitidas por meio de HUD, da barra de infecção ativa e da evolução diegética de temas da UI. |
| O jogador entende o que fazer nos primeiros 30 segundos? | [X] Sim | O botão único "Scavenge" no início do Rank G força o input intuitivo pelo clique, ensinando o sistema por curiosidade mecânica. |
| Cada ciclo muda algo no mundo do jogo? | [X] Sim | A conclusão de cada masmorra acumula reputação visível, abre novas faixas de mercado na Guild Store e muda o layout estético da interface global. |
| A narrativa e mecânicas estão amarradas de forma invisível? | [X] Sim | O dreno de recursos para curar a mãe impede a hiperinflação do jogo, enquanto obriga o jogador a se aventurar em novos níveis de masmorra por insumos. |
| Consigo jogar meu próprio protótipo e sentir que funciona? | [X] Sim | O sistema de Fail Forward garante que as perdas de craft gerem Mastery XP e pity rate, removendo a frustração e mantendo o momentum de progresso tátil. |
