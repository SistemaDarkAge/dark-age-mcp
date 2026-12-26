# Ficha Universal

A Ficha Universal é um editor visual de fichas, sem código. Serve para homebrew, sistemas derivados e sistemas que não têm ficha pronta no Dark Age. Para usar, crie a campanha com o sistema **Ficha Universal**. Opcionalmente, indique um **sistema de base**: a Ficha Universal cuida das regras e o sistema de base empresta itens, habilidades e classes.

Uma campanha pode ter mais de um modelo de ficha (por exemplo, um para heróis e outro para monstros). Na criação do personagem, a etapa **Ficha** pergunta qual usar.

## Ajuda da Nyx no editor

No painel da campanha, o mestre abre o lápis, escolhe **Sistema** e entra em **Editar fichas universais**. A Nyx fica no canto do editor e ajuda em dois níveis:

- **No balão**, ela comenta o que a pessoa está fazendo: a peça escolhida, o campo em que está escrevendo, o próximo passo. **Mais uma dica** traz outra.
- **No caderno**, ela explica a peça por dentro: como montar, tudo o que dá para mudar nela, as siglas que ela cria, um exemplo e com o que combina. Abra com **Destrinchar a peça** (com uma peça selecionada) ou **Perguntar**. **Só o essencial** volta ao balão.

No caderno, em **Pergunte à Nyx**, descreva o que quer montar, por exemplo “como faço uma barra de mana?”. Ao escolher uma peça na ajuda, a Nyx aponta para ela no painel de componentes. As abas do caderno:

- **Jornadas** orienta a montagem por etapas, inclusive a organização da versão para celular. Dá para pular etapas, pausar e retomar depois.
- **Fórmulas** traz exemplos com as siglas da ficha. Confira os nomes em **Guia → Siglas** e experimente as contas em **Guia → Fórmulas**.
- **Revisar** mostra o que conferir, como uma sigla repetida ou um gráfico com poucos atributos.

**Pode ir dormir, Nyx** a transforma no gatinho do canto; um toque nele a acorda.

A Nyx orienta. Quem edita aplica as configurações e usa **Salvar ficha** para gravar o modelo na campanha.

## Como a ficha é montada

A ficha é uma tela onde o mestre arrasta e redimensiona **componentes** (módulos). Dá para selecionar vários (Shift + clique, ou arrastar uma caixa no fundo da ficha), mover em grupo, alinhar, duplicar, copiar e colar (Ctrl+C / Ctrl+V, até entre fichas), agrupar (Ctrl+G) e remover. O botão **Ímã** liga as linhas guia, que puxam o componente para a borda, o centro e o mesmo espaço dos vizinhos; segurar Alt solta. **Arrumar** acerta o que ficou quase alinhado. Ctrl + roda do mouse dá zoom. Componentes dentro de um **Grupo** ou **Grupo com Abas** andam junto com ele. Há editor de tema (cores, fontes, fundo) e temas prontos. Em **Personalização > Estilo dos componentes** o mestre escolhe entre **Refinado** (minimalista e redondo, com movimentos suaves; a borda começa com opacidade 0 e é ajustada em **Cores > Bordas**) e **Clássico** (o visual original). Ficha em branco começa no Refinado; ficha que já existia continua no Clássico até alguém trocar. A troca muda só a aparência: valores, fórmulas e posições ficam iguais.

## Tamanho ideal

Ficha nova começa em **1200 x 724 px**, a medida das fichas de sistema do Dark Age. Ao redimensionar pelo canto, a folha encaixa nesse tamanho, e o botão **Usar tamanho ideal** aplica a medida em fichas antigas. Outras medidas continuam valendo.

## Ficha no celular

Em tela de celular a Ficha Universal abre em tela cheia, com as abas embaixo e as barras de vida fixas no topo. Esse arranjo é montado sozinho a partir da ficha do PC, e quem joga pode trocar para a versão do PC no botão do topo.

No editor, o seletor **PC | Celular** mostra e ajusta as duas versões:
- Enquanto ninguém mexe, a versão do celular acompanha cada mudança da ficha do PC ("Automática").
- Mover ou redimensionar algo no celular trava só aquela aba ("Arrumada por você"): mudanças no PC não desfazem o ajuste, e componente novo entra no espaço livre, com contorno tracejado.
- Dá para criar, renomear, ordenar e excluir abas, soltar um componente em cima de outra aba, fixar uma barra no topo e esconder um componente só no celular. **Voltar esta aba ao automático** desfaz os ajustes.
- Textos, fórmulas, siglas e cores são os mesmos nas duas versões. Só o lugar de cada coisa muda.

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
- Dropdown: em **Origem das opções**, escolha **Identificadores** para selecionar uma sigla existente (por exemplo, o atributo de conjuração) ou **Lista manual** para digitar as **Opções manuais** separadas por vírgula. Defina um identificador para usar o valor escolhido em outras fórmulas.
- Dado de Atributo: sigla, valor e nome do atributo, no formato de um dado (no Refinado: D20, D12, D10, D8, D6 ou D4); pode ter valor central calculado.
- Dado em Degraus: um dado que sobe e desce de tamanho (Savage Worlds, Dungeon World, dado de uso). O mestre escreve a escala em "Dados da escala": `4, 6, 8, 10, 12`, ou dados fora do comum, como `3, 5, 7, 14, 16, 24`. Pode esgotar. Na fórmula, `1d{SIGLA}` rola o dado atual.
- Texto + Número: nome com valor.
- Atributo com Pontos: nome e bolinhas, para atributos graduais (estilo Storyteller).
- Checklist: itens marcáveis (condições, preparo, objetivos).

**Métricas**
- Marcador de Pontos: bolinhas clicáveis (estresse, usos por sessão).
- Slider: barra deslizante.
- Barra Cur / Max: valor atual e máximo.
- Barra de Status: vida, mana e recursos **ligados ao token**, com visual forte. O máximo pode ser calculado (ex.: `10 + CON * 2`). Dano e cura da automação de combate caem nessas barras.
- Relógio: segmentos em anel (relógios de progresso).
- Contador: número com botões de somar e tirar (munição, usos, moedas, inspiração). Pode ter mínimo, máximo, passo e um botão que volta ao valor de recarga.
- Trilha de Dano: caixas marcadas com dano superficial e agravado, ou com contusão, letal e agravado (Storyteller, Vampiro). O máximo pode ser calculado. A sigla vale as caixas **livres**: dano da automação marca, cura desmarca.
- Escala de Estágios: lista em que só um estágio vale por vez (exaustão, fome, reputação). A sigla é o número do estágio, e o primeiro vale 0.
- Balança: valor entre dois opostos, com o zero no meio (Luz e Trevas, Ordem e Caos).
- Espaços por Nível: gastos por nível ou círculo (espaços de magia). A sigla é o total de espaços livres.
- Corpo por Partes: um valor para cada parte do corpo (armadura ou vida por local).
- Gráfico de Atributos: desenha um gráfico com os valores de 3 a 10 siglas da ficha. Só mostra.

**Fichas oficiais**: peças das fichas prontas do site, já configuradas. É só arrastar e ajustar. O desenho é o da ficha original: quando ela muda, a peça muda junto.
- Roda de Ordem, Roda Shinobi, Hexágonos D&D e Pontos Vampiro: são o mesmo componente, o Conjunto de Atributos, com quatro desenhos. Na configuração, cada atributo tem nome e sigla (até 5 na Roda de Ordem, 8 na Shinobi e 12 nas outras), e dá para mudar mínimo, máximo, valor inicial e a fórmula de dado. Nela, `{value}` é o valor do atributo clicado e `{mod}`, o modificador de D&D. Na ficha, clicar rola e o lápis no canto abre a edição dos valores.
- Barra de Ordem (Barra de Status), Caixas Vampiro (Trilha de Dano), Gotas Vampiro (Marcador de Pontos) e Abas Oficiais (Grupo com Abas): são os componentes comuns com outro desenho.
- Escudo de CA (Número), Gemas de Magia (Espaços por Nível) e Riscos de NEX (Barra Cur / Max): também são componentes comuns com outro desenho. O escudo tem a versão de D&D 5.5e e a de 2014. Nos riscos, a configuração define quantos são e o texto depois do número, como `%`; clicar num risco leva o valor até ele.
- Contra a Morte: marca sucessos e falhas até um limite, com um botão que rola o dado. Os nomes dos lados, o limite (até 10), os avisos e a fórmula mudam na configuração, então serve para qualquer disputa de dois lados. O jogador rola e marca o resultado.
- Quem já tem um desses componentes comuns na ficha não precisa trocar: basta escolher em "Desenho", na configuração dele. O Grupo com Abas aceita o visual de Ordem Paranormal, D&D 5.5e, Tormenta 20, Vampiro, Shinobi no Sho, Cyberpunk RED, Delta Green e O Um Anel.
- Em "Cores", a peça usa as cores da ficha ou um dos temas da ficha original.

**Cálculos**
- Cálculo em Lista: para perícias e listas repetidas; cada linha tem nome, colunas, total e rolagem própria.
- Cálculo Único: um cálculo isolado (iniciativa, defesa, ataque) com parcelas e rolagem opcional.
- Tabela de Faixas: transforma um valor em outro por faixas, "a partir de = resultado". Ex.: entrada `XP`, faixas `0=1, 300=2, 900=3` dá o nível; o resultado também pode ser um dado, como `1d6`.

**Estrutura**: Tabela (colunas livres) e Lista Livre (linhas que o jogador adiciona).
- Ataques e Rolagens: linhas com nome, teste e dano, cada um com o seu botão de rolar. As fórmulas aceitam siglas, como `1d20 + FOR`.
- Cartões: textos que abrem e fecham (talentos, magias escritas à mão, traços), com etiqueta e marca de "usado".
- Etiquetas: palavras curtas que o jogador cria e risca quando gasta (aspectos, condições, vínculos).

Os componentes que estrearam há menos de dois meses aparecem com a tag "novo" na lista do editor.

**Interação**: o **Botão de Ação** da ficha rola dados (normal, vantagem ou desvantagem), troca a aba ou o fundo, mostra ou esconde componentes e abas e dispara animações. Para selecionar alvos, aplicar dano, curar, gastar mana ou impor condições automaticamente, configure uma ação no personagem, item ou habilidade (guia `acoes`). O botão da ficha por si só não aplica dano nem desconta recursos.

**Especial** (integrados à mesa)
- Slider de Visão: alcance de visão do personagem no mapa.
- Inventário do Sistema: itens reais do personagem e as ações deles.
- Habilidades do Sistema: habilidades reais, com rolagens e ações configuradas.

**Ornamentos**: Divisor, Runa, Moldura, Ornamento e Ícone Decorativo.

### Valor por personagem ou por token
Componentes numéricos têm "Salvar valor em": **personagem** (todos os tokens compartilham o valor) ou **token** (cada token guarda o seu). Barras costumam guardar o atual por token e o máximo por personagem; assim, seis goblins do mesmo personagem têm vidas separadas.

## Siglas e fórmulas

**Sigla** é o apelido do componente nas fórmulas (FOR, DES, VIDA). Maiúsculas e acentos não importam. Sem sigla, o rótulo vira a sigla, mas renomear o rótulo quebra as fórmulas: defina sempre uma sigla. Cada sigla deve ser única na ficha.

Componentes que expõem sigla: Número, Dropdown, Texto + Número, Atributo com Pontos, Marcador de Pontos, Slider, Barra Cur / Max, Dado de Atributo, Barra de Status, Contador, Dado em Degraus, Trilha de Dano, Escala de Estágios, Balança, Tabela de Faixas, Espaços por Nível e Corpo por Partes. Sufixos:

| Componente | Sufixos |
|---|---|
| Número, Slider, Marcador, Dado | `_VALUE`, `_MIN`, `_MAX` |
| Texto + Número | `_NUM` |
| Atributo com Pontos | `_DOTS`, `_MAX` |
| Barra Cur / Max, Barra de Status | `_CUR`, `_MAX` |
| Dropdown | `_VALUE` |
| Contador, Dado em Degraus, Escala de Estágios, Balança | `_VALUE`, `_MIN`, `_MAX` |
| Trilha de Dano | `_MAX` (caixas), `_DANO` (marcadas), `_GRAVE` |
| Espaços por Nível | `_1`, `_2`... (livres em cada linha, na ordem) |
| Corpo por Partes | `_CABECA`, `_TRONCO`, `_BRACO_D`, `_BRACO_E`, `_PERNA_D`, `_PERNA_E` |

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
3. Recursos que sobem e descem (vida, mana, sanidade) viram **Barra de Status**, com máximo calculado. Vida marcada em caixas vira **Trilha de Dano**; munição e usos, **Contador**; espaços de magia, **Espaços por Nível**.
4. Perícias viram **Cálculo em Lista**; defesa e iniciativa, **Cálculo Único** ou **Número por fórmula**; ataques com teste e dano, **Ataques e Rolagens**; o que sai de uma tabela do livro (nível por XP, bônus por atributo), **Tabela de Faixas**.
5. Organize em **Grupo com Abas** (Principal, Combate, Habilidades, Inventário, História).
6. Procure um modelo parecido em `listar_modelos_ficha` e sugira partir dele.
7. Com a permissão de alterar, monte o JSON adaptando o modelo (`detalhar_modelo_ficha` com `incluir_estrutura`) e grave: `preparar_campanha` com `ficha_universal: true` para uma campanha nova, ou `preparar_pedido` tipo `ficha_universal` (slot 1 a 3) numa campanha que já usa Ficha Universal. Para alterar a ficha atual, leia-a do mesmo jeito com `id_campanha` e devolva-a alterada, mantendo a chave `celular` e os módulos com `so: "celular"` como vieram (são os ajustes de quem montou a ficha para o celular). Ficha nova usa `sheetWidth: 1200` e `sheetHeight: 724` e não precisa da chave `celular`. Sem a permissão, entregue a lista de componentes para a pessoa montar no editor.


## Antes de trocar o modelo de uma ficha

Chame `comparar_modelos_ficha` (id do modelo atual e do novo). Ela lista o que só existe na origem (se perde), o que só existe no destino e as siglas com fórmula diferente. Mostre à pessoa e só substitua (tipo `ficha_universal`) depois do "sim" dela.
