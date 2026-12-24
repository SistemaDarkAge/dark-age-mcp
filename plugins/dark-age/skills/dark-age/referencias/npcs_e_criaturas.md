# NPCs e criaturas

NPCs e criaturas são **personagens do mestre**: ficam nos grupos da campanha e viram tokens no mapa. Nas mesas do Dark Age, há mais personagens do mestre do que de jogadores, e a maioria tem tamanho médio.

## Como funcionam no site

- Todo personagem precisa de um **retrato** (imagem). O retrato vira o token no mapa.
- **Tamanho**: miúdo, médio, grande, enorme ou imenso. Define o tamanho do token na grade.
- **Grupo**: a pasta da lista de personagens. Uma campanha nova só tem os grupos padrão: não informe `grupo` e o conector usa o do mestre. Nomes como Inimigos ou Aliados só valem se a pessoa já criou o grupo na mesa.
- Em sistema oficial: raça, origem, classes com nível e atributos. Vida, mana e os outros status o sistema calcula pela classe e pelos atributos.
- Em Ficha Universal: o personagem usa um modelo de ficha da campanha (slot 1 a 3) e nasce com os valores iniciais da ficha.
- Habilidades, itens e a posição no mapa também saem pelo conector (guias `personagens_e_sistemas` e `mapas`).

## Pelo conector

**1. O retrato.** Antes da prévia, siga “Imagem do personagem e do token” em `personagens_e_sistemas`. Se faltar a escolha, pergunte se o mestre prefere gerar e enviar uma arte, usar uma imagem própria ou ficar com o padrão provisório. Para arte nova, combine retrato redondo ou corpo inteiro transparente e o ângulo. Para um grupo de NPCs, combine a preferência de uma vez.

**2. O personagem.** Use `preparar_pedido` tipo `personagem` com o `id_imagem` da galeria ou de `enviar_imagem`. Para o provisório, omita o campo.

```json
{
  "nome": "Capitão Vorn", "id_imagem": "…", "descricao": "Capitão da guarda, suspeito do roubo.",
  "tamanho": "medio",
  "id_raca": 3, "classes": [{ "id_classe": 12, "nivel": 5 }],
  "atributos": { "FOR": 16, "DES": 12 }
}
```

- Raças, origens, classes e siglas de atributos vêm de `detalhar_sistema`. Em `atributos` só entram as siglas com `aceito_no_npc: true`; os status (vida, esforço etc.) o sistema calcula sozinho.
- Em campanha de Ficha Universal, informe `slot_ficha` (padrão 1) em vez de raça, classe e atributos.
- Quem pode: o dono da campanha.
- Depois de aplicar, o NPC aparece na lista de personagens (a mesa aberta precisa recarregar). Para colocá-lo numa cena, use `posicionar_personagem` (guia `mapas`).

## Deixar um jogador controlar

Crie o NPC e depois prepare `transferir_personagem`. O que muda, o que continua igual e a diferença para um personagem de jogador estão em `personagens_e_sistemas`, em "Tipos de personagem".

## Boas práticas

- Para um grupo de inimigos iguais, crie um NPC e coloque-o várias vezes com `posicionar_personagem` e `nova_copia: true`.
- Dê a cada NPC importante uma nota no Espaço da História, ligada aos eventos em que aparece.


## Clonar

Tipo `clonar_personagem`: `{ "id_personagem": "…", "grupo": "Inimigos", "copias": 3, "id_imagem": "…" }`. Copia a ficha inteira (atributos, classes, ficha universal) pelo mesmo serviço do botão "clonar" do site; o original não muda. Só o dono da campanha; o sistema e o tipo de ficha precisam ser os mesmos. Os ids novos voltam em `id_personagens_clonados` e, para ligar a passos seguintes de um conjunto, em `id_personagem` (a primeira cópia: `"$goblin"`) e `id_personagem_1`, `id_personagem_2`… (`"$goblin.id_personagem_2"`). Exemplo: clonar 5 criaturas e posicionar cada uma com `posicionar_personagem` e `"id_personagem": "$goblin.id_personagem_3"`.
