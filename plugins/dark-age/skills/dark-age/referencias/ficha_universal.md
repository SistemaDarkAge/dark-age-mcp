# Ficha Universal

A Ficha Universal é um editor visual de fichas, sem código. Serve para homebrew, sistemas derivados e sistemas que não têm ficha pronta no Dark Age. Para usar, crie a campanha com o sistema **Ficha Universal**. Opcionalmente, indique um **sistema de base**: a Ficha Universal cuida das regras e o sistema de base empresta itens, habilidades e classes.

Uma campanha pode ter mais de um modelo de ficha (por exemplo, um para heróis e outro para monstros). Na criação do personagem, a etapa **Ficha** pergunta qual usar.

## Como a ficha é montada

A ficha é uma tela onde o mestre arrasta e redimensiona **componentes** (módulos). Dá para selecionar vários (Shift + clique, ou Ctrl + arrastar uma caixa), mover em grupo, alinhar, duplicar e remover. Componentes dentro de um **Grupo** ou **Grupo com Abas** andam junto com ele. Há editor de tema (cores, fontes, fundo) e temas prontos.

## Componentes

**Conteúdo**
- Imagem: foto do personagem.
- Nome do Personagem / Nome do Jogador: preenchidos automaticamente.
- Descrição: texto fixo de regra, lore ou instrução.
- Rótulo Dinâmico: texto com contas, ex.: `Defesa {{DES + 10}}`.
- Grupo: agrupa componentes com título e fundo.
- Grupo com Abas: até 5 abas (combate, magia, inventário...).

**Campos**
- Texto Curto e Texto Longo: campos livres.
- Número: valor numérico (atributo, defesa, carga). Pode ser **fixo por fórmula**.
- Dropdown: escolhe uma sigla existente e expõe o valor com outro nome (ex.: escolher qual atributo é o de conjuração).
- Texto + Número: nome com valor.
- Atributo com Pontos: nome e bolinhas, para atributos graduais (estilo Storyteller).
- Dado de Atributo: hexágono com rótulos e valor; pode ter valor central calculado.
- Checklist: itens marcáveis (condições, preparo, objetivos).

**Métricas**
- Marcador de Pontos: bolinhas clicáveis (estresse, usos por sessão).
- Slider: barra deslizante.
- Barra Cur / Max: valor atual e máximo.
- Barra de Status: vida, mana e recursos **ligados ao token**, com visual forte. O máximo pode ser calculado (ex.: `10 + CON * 2`). Dano e cura da automação de combate caem nessas barras.
- Relógio: segmentos em anel (relógios de progresso).

**Cálculos**
- Cálculo em Lista: para perícias e listas repetidas; cada linha tem nome, colunas, total e rolagem própria.
- Cálculo Único: um cálculo isolado (iniciativa, defesa, ataque) com parcelas e rolagem opcional.

**Estrutura**: Tabela (colunas livres) e Lista Livre (linhas que o jogador adiciona).

**Interação**: Botão de Ação. Rola dados (normal, vantagem, desvantagem), altera campos, troca de aba, mostra ou esconde componentes, troca o fundo e dispara animações.

**Especial** (integrados à mesa)
- Slider de Visão: alcance de visão do personagem no mapa.
- Inventário do Sistema: itens reais do personagem e as ações deles.
- Habilidades do Sistema: habilidades reais, com rolagens e ações configuradas.

**Ornamentos**: Divisor, Runa, Moldura, Ornamento e Ícone Decorativo.

### Valor por personagem ou por token
Componentes numéricos têm "Salvar valor em": **personagem** (todos os tokens compartilham o valor) ou **token** (cada token guarda o seu). Barras costumam guardar o atual por token e o máximo por personagem; assim, seis goblins do mesmo personagem têm vidas separadas.

## Siglas e fórmulas

**Sigla** é o apelido do componente nas fórmulas (FOR, DES, VIDA). Maiúsculas e acentos não importam. Sem sigla, o rótulo vira a sigla, mas renomear o rótulo quebra as fórmulas: defina sempre uma sigla. Cada sigla deve ser única na ficha.

Componentes que expõem sigla: Número, Dropdown, Texto + Número, Atributo com Pontos, Marcador de Pontos, Slider, Barra Cur / Max, Dado de Atributo e Barra de Status. Sufixos:

| Componente | Sufixos |
|---|---|
| Número, Slider, Marcador, Dado | `_VALUE`, `_MIN`, `_MAX` |
| Texto + Número | `_NUM` |
| Atributo com Pontos | `_DOTS`, `_MAX` |
| Barra Cur / Max, Barra de Status | `_CUR`, `_MAX` |
| Dropdown | `_VALUE` |

Exemplos:

| Objetivo | Fórmula | Onde |
|---|---|---|
| Rolar com bônus | `1d20 + FOR` | fórmula de dado |
| Modificador estilo D&D | `floor((FOR - 10) / 2)` | número por fórmula, rótulo |
| Quantidade de dados vinda da ficha | `{FOR}d6` | fórmula de dado |
| Lados calculados | `1d{FOR * 2 + 2}` | fórmula de dado e chat |
| Maior de dois valores | `max(FOR, DES)` | qualquer fórmula |
| Proporção da barra | `VIDA_CUR / VIDA_MAX` | qualquer fórmula |
| Máximo de vida | `10 + CON * 2` | Barra → Máximo calculado |
| Somar coluna de tabela | `sum(Peso)` | qualquer fórmula |
| Texto calculado | `Defesa {{DES + 10}}` | Rótulo Dinâmico |

Funções aceitas: `abs`, `max`, `min`, `floor`, `ceil`, `round` e `sum`. Fórmulas de dado vão para a mesa (aparecem no chat); contas sem dado aparecem direto na ficha. Para vantagem e desvantagem, use o modo do botão em vez de escrever max/min. No chat da mesa, a mesma fórmula vai entre `!( )`: `!(1d20 + FOR)`.

A ficha tem um **Guia** embutido (tecla `?`) com as siglas atuais, um testador de fórmula e uma revisão que aponta siglas repetidas, siglas inexistentes e botões sem ação.

## Modelos prontos

Há modelos de ficha enviados pela comunidade e aprovados pela equipe (Storyteller, 2d6, Daggerheart, Mausritter, Mutant: Year Zero, Warhammer, Tormenta, Ordem Paranormal, Naruto e outros). Use `listar_modelos_ficha` e `detalhar_modelo_ficha` para ver os componentes, siglas e fórmulas reais de cada um e usá-los como exemplo. A ficha também tem link público de compartilhamento, com prévia; quem abre o link pode importar a ficha para uma campanha sua. Exportar em JSON serve de cópia de segurança.

## Roteiro para ajudar a montar uma ficha

1. Pergunte quais atributos, perícias e recursos o sistema tem e como se rola um teste.
2. Proponha as siglas (curtas e únicas) e as fórmulas de dado de cada atributo e perícia.
3. Recursos que sobem e descem (vida, mana, sanidade) viram **Barra de Status**, com máximo calculado.
4. Perícias viram **Cálculo em Lista**; defesa e iniciativa, **Cálculo Único** ou **Número por fórmula**.
5. Organize em **Grupo com Abas** (Principal, Combate, Habilidades, Inventário, História).
6. Procure um modelo parecido em `listar_modelos_ficha` e sugira partir dele.
7. Com a permissão de alterar, monte o JSON adaptando o modelo (`detalhar_modelo_ficha` com `incluir_estrutura`) e grave: `preparar_campanha` com `ficha_universal: true` para uma campanha nova, ou `preparar_pedido` tipo `ficha_universal` (slot 1 a 3) numa campanha que já usa Ficha Universal. Para alterar a ficha atual, leia-a do mesmo jeito com `id_campanha` e devolva-a alterada. Sem a permissão, entregue a lista de componentes para a pessoa montar no editor.


## Antes de trocar o modelo de uma ficha

Chame `comparar_modelos_ficha` (id do modelo atual e do novo). Ela lista o que só existe na origem (se perde), o que só existe no destino e as siglas com fórmula diferente. Mostre à pessoa e só substitua (tipo `ficha_universal`) depois do "sim" dela.
