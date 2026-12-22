# Itens

Itens ficam na **loja de itens** da campanha. O mestre (ou jogadores, se a campanha liberar) cria os itens, e eles vão para o inventário dos personagens.

## Como funcionam no site

- **Tipo**: Arma, Armadura, Joalheria, Comida, Serviço, Matéria-prima, Consumível, Bomba, Equipável, Erva, Miscelânea, Equipamento de Aventura, Mochila, Ferramentas. Nas mesas do Dark Age, armas são cerca de 40% dos itens criados, seguidas de armaduras, consumíveis e equipamento de aventura.
- **Status**: texto curto que aparece no detalhe, como "Dano 1d8", "Defesa D4", "Raro" ou "Categoria: 1".
- **Peso** e **carga** (quanto o item aumenta o limite de peso, como numa mochila).
- **Custo** em uma ou mais moedas do sistema.
- **Material**: o item é matéria-prima de receitas de criação.
- **Dificuldade** e **profissão**: usadas na criação de itens (crafting). O padrão é o primeiro de cada lista do sistema.
- **Ações**: o que o item faz em jogo. A arma tem um ataque (ex.: `1d20 + FOR + PROF`) e um dano (ex.: `1d8 + FOR`) com tipo de dano (cortante, perfurante, fogo...). Clicar na ação rola os dados e aplica no alvo.
- Bônus em stats, receitas, efeitos visuais e sons das ações são ajustados no editor do site.

## Pelo conector

Consulte `detalhar_sistema` (campo `itens`): tipos, moedas, dificuldades, profissões e tipos de dano do sistema, com os ids.

Criar: tipo `item`:

```json
{
  "nome": "Espada Longa", "id_tipo_item": 1, "descricao": "Lâmina de aço bem equilibrada.",
  "status": "Dano 1d8", "peso": 1.5,
  "custos": [{ "id_moeda": 3, "quantidade": 15 }],
  "acoes": [{ "nome": "Golpe", "ataque": "1d20 + FOR + PROF", "dano": "1d8 + FOR", "id_tipo_dano": 44, "alcance": 1.5 }]
}
```

- Nome até 60 caracteres; descrição até 1000; até 5 ações.
- Fórmulas usam as siglas do sistema. Sem `!(`, o servidor envolve sozinho, como o editor faz.
- Item sem ataque (poção, mochila): deixe `acoes` vazio ou use só `descricao` na ação.
- Quem pode: mestre e assistente; o jogador só se a campanha liberar a criação de itens.

## Boas práticas

- Monte uma loja coerente com o cenário: armas e armaduras básicas, consumíveis, e poucos itens raros.
- Para itens mágicos, descreva o efeito na descrição; bônus automáticos a pessoa liga no site.


## Distribuir o tesouro

Tipo `distribuir_tesouro`: `{ "destinos": [{ "id_personagem": "…", "itens": [{ "id_item": "…", "quantidade": 1 }], "moedas": [{ "id_moeda": 3, "quantidade": 50 }] }] }`. Itens entram no inventário e as moedas **somam** ao que o personagem já tem. A prévia mostra o que cada um recebe; entregue só depois do "sim" da pessoa. Os ids de moeda vêm de `detalhar_sistema`.

## Limites do tesouro

`distribuir_tesouro` aceita até **40 entradas** em `destinos`. O limite é técnico, não do produto: entradas repetidas do mesmo personagem, item ou moeda são somadas antes da prévia, então 40 entradas podem virar menos destinatários. Cada item chega a no máximo 9999 unidades por personagem no pedido e cada moeda a 1.000.000.000. Só o mestre da campanha ou quem controla uma peça do personagem entrega (a regra de posse do inventário no site); um destino sem posse barra o pedido inteiro.
