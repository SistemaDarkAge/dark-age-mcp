# Ações: ataques, magias e poderes

Ação é o botão que a pessoa usa no jogo: rola dados no chat, escolhe alvos, gasta recurso, aplica dano ou condição e mostra efeito e som. Ela fica num **personagem**, numa **habilidade** (uma magia, um poder) ou num **item** (uma arma). Quem tem a habilidade ou equipa o item ganha a ação.

## Antes de criar

1. `opcoes_acao` (com `id_campanha` ou `id_sistema`): siglas do sistema, tipos de dano, condições, sons, efeitos, magias 3D, Grimório e ícones. Use `busca` para achar efeito e som ("fogo", "espada", "cura").
2. `listar_acoes` do personagem (avulso ou de campanha) ou `listar_acoes_de_cadastro` de uma habilidade ou item: veja como as ações dele já escrevem as fórmulas e siga o mesmo padrão. Não crie repetida.
3. Se não souber a regra (o que rola, contra o quê, o custo), pergunte à pessoa ou leia a habilidade no sistema. Não invente.

## Fórmulas

Tudo dentro de `!( )` é calculado: `!(1d20 + FOR)`, `!(2d6 + max(FOR,DES))`, `!(1d20 + DES + floor(Nivel/2))`.
- Dados `XdY`; contas `+ - * /`; funções `max`, `min`, `floor`, `ceil`.
- Atributos, perícias e status pela **sigla** do sistema (veja `opcoes_acao`); nível é `Nivel`.
- Texto fora de `!( )` aparece como está no chat.
- Sem `!( )` o conector coloca sozinho. Numa ação de personagem, sigla desconhecida é recusada.

## Dados de `preparar_pedido` tipo `acao`

<!-- exemplo:completo -->
```json
{
  "id_personagem": "00000000-0000-0000-0000-000000000001",
  "nome": "Bola de Fogo",
  "icone": "fa-fire",
  "descricao": "Explosão de chamas num círculo.",
  "ataque": "!(1d20 + DES)",
  "dano": [{ "formula": "8d6", "tipo": "Fogo" }],
  "jogada": "resistencia",
  "defesa": "DES",
  "comparador": "maior_igual",
  "status_afetado": "PV",
  "efeito_no_alvo": "dano",
  "dano_se_resistir": "metade",
  "alvos": { "tipo": "area", "area": "circulo", "raio": 6, "alcance_maximo": 36, "filtro": "inimigos" },
  "custo": [{ "status": "PM", "formula": "3" }],
  "condicoes_aplicar": [{ "condicao": "Em chamas", "duracao_turnos": 2 }]
}
```

### Exemplos prontos por caso

Troque só o dono e os nomes. As siglas (`FOR`, `DES`, `PV`, `PM`) e o tipo de dano vêm de `opcoes_acao` do sistema.

**Ataque corpo a corpo em personagem avulso** (`preparar_na_biblioteca`, tipo `acao`):

<!-- exemplo:avulso -->
```json
{
  "id_personagem": "00000000-0000-0000-0000-000000000001",
  "nome": "Golpe de espada",
  "icone": "fa-khanda",
  "ataque": "!(1d20 + FOR)",
  "dano": [{ "formula": "1d8 + FOR" }],
  "jogada": "acerto",
  "defesa": "DES",
  "status_afetado": "PV",
  "efeito_no_alvo": "dano",
  "alvos": { "tipo": "unidade", "quantidade": 1, "alcance_maximo": 1.5 }
}
```

**Ação de um item** (a arma dá o ataque a quem a equipa; `id_item` vem do pedido que criou o item):

<!-- exemplo:item -->
```json
{
  "id_item": "00000000-0000-0000-0000-000000000002",
  "nome": "Disparo",
  "ataque": "!(1d20 + DES)",
  "dano": [{ "formula": "1d6 + DES", "tipo": "Fogo" }],
  "jogada": "acerto",
  "defesa": "DES",
  "status_afetado": "PV",
  "efeito_no_alvo": "dano",
  "custo": [{ "status": "PM", "formula": "1" }]
}
```

**Ficha Universal** (campanha que usa modelo de ficha): em vez da sigla do sistema, use a sigla do **campo do modelo** (`detalhar_modelo_ficha`; o servidor normaliza). O resto é igual:

<!-- exemplo:universal -->
```json
{
  "id_personagem": "00000000-0000-0000-0000-000000000001",
  "nome": "Tiro certeiro",
  "ataque": "!(1d20 + DES)",
  "dano": [{ "formula": "1d10" }],
  "jogada": "acerto",
  "defesa": "CA",
  "status_afetado": "PV",
  "efeito_no_alvo": "dano",
  "custo": [{ "status": "PM", "formula": "1" }]
}
```

**Trocar por rolagem livre** (apaga ataque, dano e defesa antigos) e **remover o custo**:

<!-- exemplo:alterar -->
```json
{ "id_acao": "00000000-0000-0000-0000-000000000003", "formula": "!(2d6 + FOR)", "custo": null }
```

**Efeito visual, magia do Grimório e som** (o nome vem de `opcoes_acao` com `busca`; magia do Grimório entra em `efeito` como as outras; `efeito_3d` é para o mapa 3D; `som` aceita uma música sua):

<!-- exemplo:visual -->
```json
{
  "id_acao": "00000000-0000-0000-0000-000000000003",
  "efeito": "NOME_DO_EFEITO",
  "som": { "nome": "NOME_DO_SOM", "volume": 0.6, "atraso_ms": 300 }
}
```

### Omitir, substituir e remover (ao alterar)

- Campo **omitido**: continua como estava.
- Campo com **valor novo**: substitui por inteiro (lista de `dano`, `custo` e condições são trocadas, não somadas).
- Campo com **null** ou lista vazia: remove (`efeito`, `som`, `custo`, `dano`, `defesa`, `alvos`...).
- `formula` sem `ataque` nem `dano` troca a estrutura inteira por rolagem livre: ataque, dano, defesa e status afetado antigos saem.
- Limites: até 12 danos, 8 custos e 16 condições; acima disso o pedido é recusado (nada é cortado em silêncio).
- Texto sem `!( )` em `formula` é narrativo: aparece como está no chat. Para rolar, use `ataque`, `dano` ou `!( )`.

Outros campos: `formula` (rolagem livre, quando não é ataque nem dano), `valor_critico`, `multiplicador_critico`, `formula_critica`, `ataque_separado_por_alvo`, `reacao`, `frase`, `mostrar_descricao_no_chat`, `modelo_efeito`, `consome_item` `{ "id_item", "quantidade" }` (munição, poção).

- `alvos.tipo` `unidade`: a pessoa clica em cada alvo (`quantidade` limita quantos). `area`: `circulo` (raio), `cone` (raio e `angulo`) ou `linha` (raio é o comprimento, mais `largura`). Distâncias na unidade do mapa (metros ou pés, como o sistema usa).
- `jogada` `acerto`: a rolagem de `ataque` é comparada com a `defesa` do alvo; o dano só entra se acertar. `resistencia`: o alvo rola para resistir.
- `custo` é o que **quem usa** gasta. `"efeito": "cura"` no custo devolve em vez de gastar.
- Para alterar: `{ "id_acao": "…", e só o que muda }`. Mandar `null` num campo de texto, efeito ou som remove.

## Conferir

Depois de aplicar, `listar_acoes` e diga à pessoa como usar: a ação aparece no painel de ações do personagem e pode ir para a barra de atalhos. Peça um teste no mapa antes de criar muitas iguais.

Ficam no site: imagem própria para a ação, efeitos de reação (defesa, redução de dano, contra-ataque), recurso de combate e montar uma magia nova no Grimório.
