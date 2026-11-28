# Enamore

Mod de Crusader Kings III que reúne interações de prisão, uma interação de família, uma decisão de orgia do harém e um sistema de casamento múltiplo, o **Enamore**. Atualizado para o jogo **1.21 (Florin)**. Até 28/11/2026 o mod se chamava Polycarater; a pasta, o repositório e o prefixo `pcr_` continuam os mesmos.

O mod foi refeito a partir de quatro mods de outros autores, que estavam misturados e desatualizados. Todos os arquivos e chaves passaram a usar o prefixo `pcr_`, os erros de script foram corrigidos e tudo foi ajustado à versão 1.20. A localização está em inglês, e os comentários do código, em português.

## Recursos

### Enamore

- **Traço Enamore** (`pcr_enamore`): permite ter até **20 esposas**, independentemente do que a fé ou a cultura permitem. Aparece no designer de personagem (custo 20).
- **Tradição Enamore Customs** (`tradition_pcr_enamore_customs`): só quem tem o traço pode ter várias esposas; os outros membros da cultura ficam com uma. Substitui as tradições Monogamous, Polygamous e Concubines.
- **Decisão Establish Enamore Customs**: o governante com o traço adota a tradição na própria cultura.
- **Decisão Embrace Enamore**: o jogador que vive numa cultura com a tradição recebe o traço por **500 de piedade**.
- As concubinas seguem as regras vanilla e as da fé.
- **Ficha de personagem**: a linha de esposas secundárias se comporta como a de concubinas. Até 2, retratos lado a lado; a partir de 3, retratos sobrepostos; a partir de 4, um contador "+N" e o cabeçalho abre a lista completa.

### Interação pessoal

- **Join Concubine Parent's House** (`pcr_concubine_parent_house_interaction`): só para o jogador. No vanilla, o filho de concubina nasce na casa de quem tem a concubina; esta interação passa o filho para a casa (e a dinastia) da concubina ou do concubino.
  - Aparece para um filho do jogador que ainda está na casa dele e cujo outro genitor é ou foi concubina ou concubino do jogador, mesmo que já tenha morrido.
  - Bloqueada se esse genitor for plebeu ou já for da mesma casa.
  - Custa **10 de renome** da dinastia do jogador, que não precisa ser o chefe da dinastia.
  - Só o filho muda de casa; os descendentes dele ficam onde estão.

### Orgia do harém

- **Host a Harem Orgy** (`pcr_harem_orgy_decision`): só para o jogador homem adulto. Reúne as consortes elegíveis (cônjuges e concubinas, mulheres adultas com até 50 anos, não grávidas, não presas e sem filho com menos de 1 ano) num evento 5 dias depois.
  - Custa **10 de piedade por participante** e tem cooldown de 720 dias.
  - O evento mostra a favorita (alma gêmea, depois amante, depois qualquer uma) e uma segunda participante; com uma só participante, a versão curta do evento. Um painel ao lado lista os retratos de todas.
  - Jogador: menos estresse e experiência de Intriga por participante, 5% de ganhar 1 de Prowess por participante, e efeitos dos traços Lustful, Chaste, Shy, Gregarious e Seducer.
  - Participantes: menos estresse, 50% de virar amante, 33% de ficar Lustful, 25% de amizade ou rivalidade com outra participante, opinião positiva por 5 anos e o modificador Satisfied Desire por 1 ano.
  - Cada participante pode engravidar, conforme a fertilidade dela e a do jogador (chance de 50% com 0,5 nos dois).
  - Origem: **Lay With Your Harem / Lay your Realm** (Workshop 3786186573); só a decisão e o evento foram mantidos.

### Deitar com parceiro ou parente

- Seis interações na categoria Pessoal, sem cooldown, cada uma abrindo o evento `pcr_bed.0001` (texto e opções conforme o sexo dos dois):
  - **Lay with Spouse**, **Lay with Concubine**, **Lay with Lover**: aceitas sempre; menos estresse para os dois, opinião do parceiro e chance de virar amante ou alma gêmea.
  - **Lay with Cousin**, **Lay with Sibling**, **Lay with Child**: o parente precisa ter opinião 25 ou mais e pode recusar; chance de virar amante e segredo de incesto se a fé condena. A de filho só aparece para quem é Seducer, Deviant, Lustful, Incestuous ou Rakish.
  - Entre sexos opostos, se a mulher não estiver grávida e tiver fertilidade, o evento oferece gravidez de um filho ou de gêmeos (garantida). Em seguida, um segundo evento deixa escolher o sexo (filho, filha ou ao acaso), que vale para todos os filhos da gravidez.
  - Gêmeos e sexo são reaplicados 5 e 60 dias depois da revelação da gravidez, porque o vanilla e o Love Marriage forçam 1 filho na gravidez de mãe solteira.
  - Origem: **Bed Relations**; a interação de prisioneiro do original ficou de fora porque o mod já tem a Impregnate Captive.

### Interações de prisão

- **Forcefully Marry Prisoner** (`pcr_force_marriage_interaction`): casa o prisioneiro com o captor, com um cortesão ou com um filho do captor. Desfaz o casamento anterior do prisioneiro, e o ex-cônjuge passa a ter rancor do captor.
- **Impregnate Captive** (`pcr_impregnate_interaction`): só para o jogador.
  - A prisioneira sempre engravida.
  - A opinião dela sobre o captor muda para -100 (80% de chance) ou +100 (20%).
  - Sem cooldown; só não aparece válida enquanto a prisioneira estiver grávida.
  - Se ela for solteira, o jogador recebe um aviso quando a criança nasce.

## Instalação

1. Copie a pasta para `Documents\Paradox Interactive\Crusader Kings III\mod\polycarater`.
2. Crie `mod\polycarater.mod` com o conteúdo do `descriptor.mod` mais a linha `path="<caminho completo da pasta>"`.
3. Ative o mod no launcher, de preferência perto do fim da ordem de carga.

## Compatibilidade

- O mod sobrescreve um único gatilho vanilla, o `can_marry_trigger`, em `common/scripted_triggers/zz_pcr_marriage_overrides.txt`. Mods que também o sobrescrevem entram em conflito; vence o que carregar por último.
- O aviso de nascimento é anexado ao `on_birth_child` por um on_action próprio. Os eventos vanilla desse on_action continuam funcionando.
- O mod sobrescreve o arquivo inteiro `gui/window_character.gui` (base: vanilla 1.21) para a linha de esposas. Mods que também sobrescrevem esse arquivo, como o **Ethnicities and Portraits Expanded**, entram em conflito: vence o que carregar por último, e as mudanças do outro somem da ficha de personagem. Para usar os dois, é preciso um patch que junte as duas versões e carregue depois de ambos.
- A orgia usa o flag `is_naked` (o mesmo do Love Marriage) para despir as personagens; só tem efeito visual com um mod de retrato que o leia. A janela de evento é a vanilla (retratos esquerdo, direito e central inferior).
- **Love Marriage Family**: se a regra de gravidez realista estiver ligada, ela cancela gravidezes em que mãe e pai não estão no mesmo lugar. O evento marca a prisioneira com o flag `allow_event_pregnancy`, que é a exceção que o próprio Love Marriage usa para gravidez criada por evento. Sem o Love Marriage, esse flag não faz nada.

## Estrutura

| Arquivo | Conteúdo |
|---|---|
| `common/character_interactions/pcr_prison_interactions.txt` | As duas interações de prisão |
| `common/character_interactions/pcr_personal_interactions.txt` | Interação Join Concubine Parent's House |
| `common/scripted_effects/pcr_marriage_effects.txt` | Efeito do casamento forçado |
| `common/scripted_triggers/pcr_marriage_triggers.txt` | Gatilhos de quem pode ser casado à força e de concubina atual ou antiga |
| `common/scripted_triggers/zz_pcr_marriage_overrides.txt` | Sobrescrita do `can_marry_trigger` (limite do Enamore) |
| `common/scripted_effects/pcr_orgy_effects.txt` | Efeitos da orgia do harém |
| `common/scripted_triggers/pcr_orgy_triggers.txt` | Gatilho de participante elegível |
| `common/script_values/pcr_orgy_values.txt` | Custo de piedade e chance de concepção |
| `common/modifiers/pcr_modifiers.txt` | Modificador Satisfied Desire |
| `common/opinion_modifiers/pcr_opinions.txt` | Opiniões do casamento forçado, da gravidez forçada e da orgia |
| `common/traits/pcr_traits.txt` | Traço Enamore |
| `common/culture/traditions/pcr_traditions.txt` | Tradição Enamore Customs |
| `common/decisions/pcr_decisions.txt` | Decisões Establish Enamore Customs, Embrace Enamore e Host a Harem Orgy |
| `common/on_action/pcr_on_actions.txt` | Ligação do aviso de nascimento ao `on_birth_child` |
| `events/pcr_impregnate_events.txt` | Evento da gravidez forçada e aviso de nascimento |
| `events/pcr_orgy_events.txt` | Eventos da orgia do harém |
| `gui/pcr_orgy_panel.gui` | Painel de retratos das participantes |
| `gui/scripted_widgets/pcr_orgy_widgets.txt` | Registra o painel para o jogo criá-lo na inicialização |
| `gfx/interface/illustrations/decisions/pcr_decision_orgy.dds` | Ilustração da decisão |
| `gui/window_character.gui` | Ficha de personagem com a linha de esposas no estilo das concubinas |
| `localization/english/pcr_l_english.yml` | Localização |

## Validação

- Validado com um validador derivado do [ck3-tiger](https://github.com/amtep/tiger) para a 1.21. Ele acusa só 2 erros de `datafunctions` em linhas vanilla do `window_character.gui`, que são falsos positivos.
- Testado em jogo na 1.20.1.1 em 16/10/2026, sem nenhum erro do mod no `error.log`. A interação pessoal e a ficha de personagem foram testadas no mesmo dia, com 2, 3, 4 e 10 esposas.

## Créditos

Baseado em quatro mods de outros autores:

- **Forcefully Marry Prisoner**: casamento forçado de prisioneiro.
- **Impregnate**: interação de gravidez forçada.
- **MWT Unbound Unions**: traço, tradição e decisão que deram origem ao Enamore.
- **Lay With Your Harem** (Lay your Realm): a decisão e o evento da orgia do harém.
