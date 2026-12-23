# Habilidades

Habilidades são poderes, magias, talentos e rituais. Cada sistema oficial traz milhares; a campanha pode criar as próprias.

## Como funcionam no site

- **Ativa** (usada em jogo, com rolagens, custos e ações) ou **passiva** (efeito permanente). Nas mesas do Dark Age, cerca de 4 em cada 10 habilidades criadas são ativas.
- Ligadas a uma **classe** ou **origem** (liberadas num nível) ou a uma **categoria** (escola de magia, tipo de poder). Sem vínculo, só como "exclusiva do mestre".
- **Exclusiva do mestre**: só o mestre vê e dá a personagens. Serve para poderes de vilões e recompensas secretas.
- **Bônus e resistências** entram sozinhos na ficha de quem tem a habilidade. **Ações** com fórmulas saem pelo tipo `acao` (guia `acoes`).
- Podem ter pré-requisito (FOR 13, outra habilidade). Isso é ajustado no editor do site.
- Descrições costumam ser completas (perto de mil caracteres em média): efeito, custo, alcance, duração.

## Pelo conector

Ler: `buscar_habilidades` (com `id_campanha` inclui as da campanha; `completa: true` traz a descrição inteira). Classes, origens, categorias e níveis vêm de `detalhar_sistema`.

Criar: tipo `habilidade`:

```json
{ "titulo": "Lâmina Sombria", "descricao": "...", "ativa": true, "id_classe": 12, "nivel": 3 }
```

- Com `id_classe` ou `id_origem`, informe o `nivel` em que ela é liberada.
- `apenas_mestre: true` cria a exclusiva do mestre (só o mestre pode).
- Quem pode: o mestre; o jogador só se a campanha liberar a criação de habilidades.

Com bônus na ficha:

```json
{ "titulo": "Pele de Pedra", "descricao": "A pele endurece.", "ativa": false, "id_classe": 12, "nivel": 3,
  "bonus": [{ "sigla": "CA", "por_nivel": [{ "nivel": 3, "valor": 1 }, { "nivel": 9, "valor": 1 }] }, { "sigla": "DES", "valor": -1 }],
  "resistencias": [{ "tipo": "geral", "reducao_fixa": 2 }] }
```

- `por_nivel` faz o bônus crescer: cada valor é o que se **ganha** naquele nível e eles se somam (no exemplo, +1 no 3º e +2 no total a partir do 9º).
- Os tipos de bônus e as afinidades são os mesmos dos itens (guia `itens`).
- O bônus vale sempre, mesmo em habilidade ativa. Para um efeito que liga e desliga na luta, use uma condição da campanha (guia `campanhas`) aplicada por uma ação.

Alterar: tipo `editar_habilidade` (só as criadas na campanha; as do sistema ficam como estão):

```json
{ "id_habilidade": 901, "descricao": "Agora custa 2 PM.", "acrescentar": true, "bonus": [{ "sigla": "CA", "valor": 2 }], "remover_bonus": ["DES"] }
```

`buscar_habilidades` mostra os bônus e as resistências atuais. A edição muda só as siglas e os tipos citados; o resto, inclusive ações e vínculos, fica como está. Uma habilidade liberada em níveis diferentes por classe ou origem tem os bônus mudados no site.

## Boas práticas

- Antes de criar, procure com `buscar_habilidades` se já existe algo igual no sistema.
- Siga o formato do sistema: custo, execução, alcance, duração, efeito.
- Use as siglas do sistema nas fórmulas (FOR, DES, PROF...).
