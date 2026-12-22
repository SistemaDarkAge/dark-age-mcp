# Espaço da História

O Espaço da História é um quadro privado do mestre para organizar a trama: notas soltas, ligações entre elas, condicionais ("se os jogadores X, então Y"), imagens, desenhos, tabelas e pastas. Os jogadores nunca veem. A campanha pode ter vários quadros (um por arco, por exemplo).

## Como funciona no site

- **Notas** com título, texto, categoria e tags. Categorias: **evento**, **npc**, **local**, **conflito**, **mistério**, **segredo**, **ideia**. Tags: planejado, em andamento, aconteceu, cancelado, secreto, investigado, descoberto, resolvido, aliado, neutro, inimigo, morto.
- **Ligações**: setas entre itens, com um texto curto ("suspeito", "leva a").
- **Condicionais**: uma situação com ramos ("Em sucesso", "Em falha"), cada um ligado ao que acontece depois.
- Nas mesas do Dark Age, notas são o item mais usado, seguidas de textos soltos e imagens.

## Pelo conector

Ler (só o mestre). `ler_espaco_historia` dá uma visão geral, com o texto de cada nota **cortado em 600 caracteres**: não use para ler uma cena. Para retomar uma campanha grande:
1. `indice_espaco_historia` lista as notas de forma compacta e paginada (id, título, categoria, tags, tamanho do texto, resumo de 140 caracteres, versão). Com `busca` ele procura no título e no **texto inteiro** (sem diferenciar acento) e devolve o trecho achado; filtre também por `quadro` e `categoria`. Continue com `inicio = Proximo_inicio` até vir vazio.
2. `ler_nota_historia` devolve a nota **inteira**: texto completo (um parágrafo por linha), ligações com as outras notas, nomes de personagens, mapas e handouts mencionados, posição e `Versao`.
3. Para alterar, tipo `editar_nota_historia` (abaixo). Nunca refaça o quadro inteiro para mudar uma cena.

Editar uma nota: tipo `editar_nota_historia` com `{ "id_nota": "nota-…", "versao": "<Versao lida>", … }` e só o que muda:
- `substituir`: `[{ "de": "trecho exato", "para": "novo trecho" }]` troca um trecho sem refazer a nota e preserva negritos e cores. O trecho precisa aparecer **uma só vez** e dentro de um mesmo trecho de texto (se falhar, use um trecho menor ou mais longo).
- `acrescentar`: parágrafos no fim da nota (aceita o mesmo texto simples de `texto`: "# Título", "**destaque**", "- item").
- `texto`: refaz o corpo inteiro (a formatação própria do cartão se perde). `titulo`, `categoria` (ou null para limpar), `tags` (lista; [] limpa) e `cor`.
- Condicional: `situacao` e `ramos`. Para renomear um ramo que tem seta, envie `{ "id": "ramo-…", "texto": "…" }` (ids em `Ramos_com_id`). Ramo com seta não some pelo conector.
Se o mesmo id existir em dois quadros, informe `id_quadro`. Posição, tamanho, ligações, pasta e todas as outras notas ficam como estão (o cartão só cresce se o texto novo precisar). Se a nota mudou depois da leitura ou da prévia, o pedido é recusado: leia de novo e refaça sobre o texto atual. Para ligar ou criar itens novos use `espaco_historia`.

Acrescentar: tipo `espaco_historia`:

```json
{
  "quadro": "Arco 1",
  "notas": [
    { "ref": "roubo", "titulo": "O roubo do cálice", "texto": "...", "categoria": "evento", "tags": ["planejado"] },
    { "ref": "vorn", "titulo": "Capitão Vorn", "categoria": "npc", "tags": ["secreto", "inimigo"] }
  ],
  "condicionais": [{ "ref": "fuga", "situacao": "Vorn tenta fugir", "ramos": ["Pegam Vorn", "Vorn escapa"] }],
  "ligacoes": [{ "de": "roubo", "para": "vorn", "texto": "suspeito" }, { "de": "vorn", "para": "fuga" }]
}
```

- `ref` é um nome seu para ligar itens no mesmo pedido; para ligar a algo que já existe, use o id de `ler_espaco_historia`.
- Sem `quadro`, usa o quadro aberto. Um nome novo cria um quadro.
- `espaco_historia` só **acrescenta**: nada que já existe é movido ou apagado. Os itens novos entram abaixo dos existentes.
- Até 60 itens por pedido.

Além de notas e condicionais, o mesmo pedido aceita:

- **Checklist**: no `texto` da nota, linhas `[ ] item` (ou `[x] item` para marcado).
- **Tabela**: `"tabelas": [{ "nome": "PV", "colunas": [{ "largura": 180 }, { "tipo": "barra" }], "linhas": [["Nome", "PV"], ["Vorn", "7/10"]] }]`. A primeira linha é o cabeçalho (`"cabecalho": false` tira). Coluna `check` marca com `x`.
- **Imagem** da galeria da pessoa: `"imagens": [{ "id_imagem": "…", "largura": 400 }]`.
- **Cartão de referência** de um cadastro da campanha: `"cartoes": [{ "tipo": "personagem", "id": "…" }]` (tipo personagem, mapa ou handout). Nome, texto e imagem vêm do cadastro.

## Organizar o quadro

1. Leia o layout: `indice_espaco_historia` com `layout=true` e `quadro` (opcional `area` `[x, y, largura, altura]`). Vêm posição, tamanho, cor, letra, pasta, sumário e ligações de todos os itens, inclusive imagens, tabelas e desenhos, e a `Versao_quadro`.
2. Peça `organizar_espaco_historia` com `id_quadro`, `versao_quadro` e `operacoes`. Um pedido mexe em um quadro só e é gravado de uma vez.

```json
{
  "id_quadro": "canvas-…",
  "versao_quadro": "…",
  "operacoes": [
    { "op": "alinhar", "ids": ["nota-1", "nota-2", "nota-3"], "modo": "esquerda" },
    { "op": "estilo", "ids": ["texto-1"], "cor_borda": "azul", "tamanho": 32 },
    { "op": "criar_pasta", "ref": "mina", "nome": "Mina" },
    { "op": "para_pasta", "ids": ["nota-1"], "pasta": "mina" }
  ]
}
```

- Operações: `mover`, `alinhar`, `distribuir`, `redimensionar`, `estilo`, `sumario`, `criar_pasta`, `renomear_pasta`, `para_pasta`, `renomear_quadro`, `rotulo_ligacao`.
- Coordenadas de 0 a 10000 x 6000. Um item que passaria a cobrir outro faz o pedido ser recusado: escolha outra posição. Nada é movido por conta própria.
- `cor` é de nota e condicional; em texto livre use `cor_borda`. Letra: 14, 18, 24, 32 ou 44. A altura de texto livre é medida na tela, então o conector não promete ajuste exato.
- Mudar o quadro no site depois da leitura invalida o pedido: leia o layout de novo.
- Apagar cartões, ligações, pastas ou quadros só no site.

## Aparência: quadro vivo, não uma folha cinza

O servidor já cuida do visual, para o quadro ficar parecido com o que os mestres montam no site:

- **Cor**: cada nota nasce colorida. Sem `cor`, vale a da categoria (evento e ideia laranja, NPC azul, local verde, conflito vermelho, mistério roxo, segredo rosa). Para escolher, use `"cor": "roxo"` (roxo, vermelho, laranja, verde, azul ou rosa). O título e os destaques do texto usam a cor da nota.
- **Seções**: `"secao": "Capítulo 1"` em cada nota ou condicional agrupa os cartões sob um cabeçalho grande e colorido. Para escolher a cor do cabeçalho, mande `"secoes": { "Capítulo 1": "azul" }` no pedido.
- **Tamanho**: o cartão cresce para caber o texto e os cartões se arrumam em colunas, sem buracos nem sobreposição. Não precisa informar posição.
- **Texto do cartão** (`texto`): parágrafos separados por linha em branco; `# Título` vira um intertítulo na cor da nota; `**assim**` vira destaque colorido; linhas com `- ` viram marcadores. Escreva cartões de 3 a 8 linhas, no estilo de anotação de mestre, não parágrafos longos.
- Desenhos à mão livre são feitos pelo mestre no site.

Exemplo com seções:

```json
{
  "quadro": "Capítulo 1",
  "secoes": { "Chegada": "azul", "O culto": "vermelho" },
  "notas": [
    { "ref": "a", "secao": "Chegada", "titulo": "A estalagem", "categoria": "local", "texto": "# Visão geral\nO grupo chega à **Estalagem do Corvo**.\n- Mara, a dona, esconde algo\n- Um bilhete embaixo da porta" },
    { "ref": "b", "secao": "O culto", "titulo": "Irmão Veld", "categoria": "npc", "tags": ["secreto", "inimigo"], "texto": "Líder do culto. Quer o **cálice**." }
  ],
  "ligacoes": [{ "de": "a", "para": "b", "texto": "leva a" }]
}
```

## Boas práticas

- Monte a trama em camadas: eventos principais, depois NPCs e locais ligados a eles, depois segredos e mistérios.
- Use condicionais para os pontos em que os jogadores decidem.
- Marque com a tag "secreto" o que os jogadores não podem descobrir cedo.
