# Habilidades

Habilidades são poderes, magias, talentos e rituais. Cada sistema oficial traz milhares; a campanha pode criar as próprias.

## Como funcionam no site

- **Ativa** (usada em jogo, com rolagens, custos e ações) ou **passiva** (efeito permanente). Nas mesas do Dark Age, cerca de 4 em cada 10 habilidades criadas são ativas.
- Ligadas a uma **classe** ou **origem** (liberadas num nível) ou a uma **categoria** (escola de magia, tipo de poder). Sem vínculo, só como "exclusiva do mestre".
- **Exclusiva do mestre**: só o mestre vê e dá a personagens. Serve para poderes de vilões e recompensas secretas.
- Podem ter pré-requisito de stats (FOR 13), bônus e ações com fórmulas. Isso é ajustado no editor do site.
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

Alterar: tipo `editar_habilidade` (só as criadas na campanha; as do sistema ficam como estão):

```json
{ "id_habilidade": 901, "descricao": "Agora custa 2 PM.", "acrescentar": true, "ativa": true }
```

## Boas práticas

- Antes de criar, procure com `buscar_habilidades` se já existe algo igual no sistema.
- Siga o formato do sistema: custo, execução, alcance, duração, efeito.
- Use as siglas do sistema nas fórmulas (FOR, DES, PROF...).
