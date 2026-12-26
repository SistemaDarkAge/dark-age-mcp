# Sistemas e personagens no Dark Age

## Sistemas

Cada campanha usa um sistema. Os sistemas **oficiais** têm ficha própria, cadastro de raças, classes, origens, atributos, perícias, status e habilidades, e automação de combate. Use `listar_sistemas` para ver quais estão disponíveis agora (a lista muda; não decore). Exemplos que costumam aparecer: D&D 5e (2014), Tormenta20, Ordem Paranormal, Ordem Paranormal II (Playtest), Feiticeiros & Maldições, Fabula Ultima e Slasher.

**Ficha Universal** aparece como sistema, mas é livre: o mestre desenha a ficha. Veja o guia `ficha_universal`.

Cada sistema também define regras que o Dark Age automatiza (veja em `detalhar_sistema`):
- **Crítico**: valor padrão (ex.: 20), multiplicador e efeito.
- **Dado principal** (ex.: d20) usado nos testes.
- **Nível por personagem ou por classe** (`tipo_nivel`): por personagem, o nível é um só para a ficha inteira; por classe (ex.: Fabula Ultima), cada classe sobe o próprio nível. O sistema também pode ter nível máximo de classe e de personagem.
- **Reação**, **habilidades repetidas** e **evolução automática**, quando o sistema usa.

## Como o cadastro de um sistema é organizado

- **Tipos de stats**: grupos como *Atributos*, *Perícias*, *Status Base*, *Treinamento*. Cada grupo tem um formato de controle: número inteiro, caixa de marcar, três estados, passos de 2 ou 5, ou vários estados (ex.: destreinado/treinado/veterano/expert).
- **Stats**: cada atributo, perícia ou status. Tem nome, **sigla** (FOR, DES, PV, DEF), descrição, fórmula de dado (ex.: `!(1d20 + FOR)`), limite máximo e mínimo, e valor inicial.
  - **Atributos** são a base (Força, Destreza...).
  - **Perícias** são testes específicos que somam atributo e treino.
  - **Status** são recursos que sobem e descem: vida (PV), mana (PM), sanidade, esforço, defesa, vida temporária. Alguns aparecem como barras no token.
- **Raças** (e sub-raças): dão bônus de atributo e habilidades. Nem todo sistema usa raça.
- **Classes** (e subclasses): definem status base por nível (ex.: PV da classe), bônus e as habilidades que a classe libera em cada nível.
- **Origens** (no banco, "antecedentes"): o passado do personagem. Dão bônus, perícias treinadas e habilidades. Em Ordem Paranormal a origem é obrigatória.
- **Habilidades**: poderes, magias, talentos, rituais. Podem ser ativas (usadas em jogo, com rolagens e custos) ou passivas. Ficam em **categorias** (ex.: escola de magia, tipo de poder), podem ser padrão de uma classe ou origem em certo nível, e podem pedir pré-requisito de stats (ex.: FOR 13).
- **Bônus**: somam (ou definem um mínimo, ou limitam) o valor de um stat. Vêm de raça, classe, origem, habilidade ou item.
- **Condições**: estados como Caído, Envenenado, Atordoado, com ícone e efeito.

## Criar um personagem (fluxo do site)

As etapas aparecem conforme o sistema e a campanha:

1. **Tipo**: quem controla e onde o personagem aparece (jogador, NPC, criatura).
2. **Classe**: escolhe a **raça** (quando o sistema tem), a **classe** e o **nível**; dá para combinar mais de uma classe. **Subclasse** é opcional.
3. **Ficha**: quando a campanha tem mais de um modelo de Ficha Universal.
4. **Origem**: a origem traz bônus e o ponto de partida da história.
5. **Atributos**: define atributos, perícias, treino e status. Os bônus de raça, classe e origem aparecem ao lado de cada valor. Pelo chat, vida e mana vêm da evolução automática quando o sistema usa (veja "Progressão por níveis"); nos outros, informe `status` com os máximos pelas regras da classe.
6. **Habilidades**: escolhe as habilidades liberadas pelos níveis somados.
7. **Final**: nome e imagem são obrigatórios; o resto pode ficar para depois.

Na criação, **Animar token** abre o animador: a imagem já começa a se mexer sozinha, e a pessoa escolhe uma animação pronta ou ajusta os detalhes. Animar é no site; o conector só envia imagem parada.

**Ficha de ameaça (Ordem Paranormal):** no site, o mestre escolhe entre **NPC** (a ficha normal, igual à dos agentes) e **Ameaça**, uma ficha própria de criatura. Pelo chat também dá: veja "Ficha de ameaça" abaixo.

Depois de criado, o personagem evolui pela tela de evolução (subir e descer nível), que guarda o histórico de escolhas.

## Tipos de personagem: quem controla e quando usar

| Tipo | `papel` | Quem controla | Quando usar |
|---|---|---|---|
| Personagem de jogador | `jogador` | A pessoa da mesa que é dona dele | O herói de cada participante |
| Personagem do mestre | `npc` ou `criatura` (são o mesmo tipo no site) | O mestre | Aliados, mercadores, vilões e monstros |
| Ficha de ameaça | `criatura` com o campo `ameaca` | O mestre | Monstro ou inimigo, só em Ordem Paranormal com a ficha do sistema |
| Invocação | `invocacao` | A pessoa que invocou, ou quem o mestre escolher | Criatura convocada por um personagem |

Fora de Ordem Paranormal não existe ficha de ameaça: o monstro usa a ficha normal do sistema, ou a Ficha Universal da mesa.

**Quem lê a ficha pelo conector**: o dono da campanha e o assistente leem todas. O jogador lê só as que controla. Se ele perguntar pelos números de um NPC, diga que isso é com o mestre.

**NPC controlado por um jogador**: pode. Crie o NPC com `papel: "npc"` e depois use `transferir_personagem` (veja "Transferir o controle"). O campo `jogador` não serve para NPC na criação. A troca muda só o dono:
- o personagem continua sendo do tipo Personagem do mestre, então as regras de NPC da campanha, como `morte_automatica_npc`, seguem valendo para ele;
- o novo dono passa a ler e alterar a ficha. Se ela guarda um segredo, avise o mestre antes;
- para devolver, transfira de novo para o mestre.

Se a pessoa vai jogar com ele daqui em diante como personagem principal, prefira criar com `papel: "jogador"`. Se não estiver claro, pergunte: "É um aliado que ele controla por um tempo ou o personagem dele?"

**Aliado**: no site, o mestre pode marcar um NPC como **Aliado**, para as ações automáticas não o tratarem como inimigo. O conector não muda essa marca. Colocar o NPC num grupo chamado Aliados só organiza a lista.

## Ficha de ameaça (Ordem Paranormal)

Use para monstros e inimigos em campanha de Ordem Paranormal com a ficha do sistema. Para um aliado ou uma pessoa que joga como agente, use a ficha normal. Só o dono da campanha cria e altera, e os jogadores não recebem os números.

1. Pergunte o que falta, numa mensagem só: conceito da criatura, elemento, quão perigosa ela é para o grupo (quantos agentes e qual NEX) e a imagem. Se a pessoa tem a ficha no livro ou anotada, copie os números dela. Se não tem, proponha os números, diga que são sugestão sua e ajuste com ela. Nunca apresente número inventado como sendo do livro.
2. Prepare com o tipo `personagem`, `papel` criatura e o campo `ameaca`. Atributos, PV, Defesa e tamanho vão dentro de `ameaca`. Não use classe, origem nem `status`.
3. Mostre a prévia inteira. Depois do sim, a criatura entra no grupo do mestre com a ficha pronta, e cada ataque vira um item com ação que rola no chat.
4. Para pôr no mapa, use `posicionar_personagem`. O token já nasce no tamanho certo.

<!-- exemplo:ameaca -->
```json
{
  "nome": "Vigia do Farol",
  "papel": "criatura",
  "descricao": "Um faroleiro que nunca largou o posto, com a lanterna presa no lugar dos olhos.",
  "ameaca": {
    "vd": 40,
    "elemento": "Energia",
    "elementosSecundarios": ["Medo"],
    "tipo": "Criatura",
    "tamanho": "Grande",
    "pv": 90,
    "defesa": 20,
    "deslocamento": 9,
    "percepcaoEspecial": "Percepção às cegas",
    "atributos": { "AGI": 2, "FOR": 3, "INT": 1, "PRE": 2, "VIG": 3 },
    "pericias": {
      "Percepção": { "dados": 2, "bonus": 5 },
      "Iniciativa": { "dados": 2, "bonus": 5 },
      "Fortitude": { "dados": 3, "bonus": 10 },
      "Reflexos": { "dados": 2, "bonus": 5 },
      "Vontade": { "dados": 2, "bonus": 5 }
    },
    "presenca": { "dt": 15, "dano": "2d6", "nex": 40 },
    "resistencias": { "Eletricidade": 10, "Corte": 5 },
    "vulnerabilidades": ["Conhecimento"],
    "imunidades": ["Mental"],
    "acoes": [
      {
        "nome": "Golpe de corrente",
        "tipo": "padrão",
        "descricao": "A corrente da âncora varre o corredor.",
        "ataques": [
          { "nome": "Corrente", "alcance": "Curto", "quantidade": 2, "dados": 3, "bonus": 10, "critico": 19, "multiplicador": 2, "danos": [{ "valor": "2d8+5", "tipo": "Impacto" }, { "valor": "1d6", "tipo": "Eletricidade" }] }
        ]
      },
      { "nome": "Facho cegante", "tipo": "completa", "descricao": "Quem olhar para a luz faz um teste de Reflexos (DT 18) ou fica cego por uma rodada." }
    ],
    "poderes": [{ "nome": "Luz faminta", "descricao": "Lâmpadas e lanternas a até 9 m se apagam quando ela entra na cena." }]
  }
}
```

- `dados` é quantos d20 a criatura rola, ficando com o maior; `bonus` soma ao resultado. Em `danos`, só dados e números, como `2d6+3`: siglas de atributo não entram.
- Uma ação sem `ataques` e cada item de `poderes` viram habilidades da criatura, só com texto. Dano ou teste automático além do ataque sai pelo tipo `acao`.
- **Para mudar depois**, leia com `ler_personagem` (o campo `ameaca` traz a ficha inteira) e prepare `ficha_ameaca` só com o que muda. `atributos` e `pericias` mudam um a um. `acoes`, `poderes`, `resistencias` e as outras listas são trocadas inteiras: devolva a lista completa, com o que já estava lá.
- Não use `ajustar_valores` nem `evoluir_personagem` numa ameaça. Os itens dos ataques são refeitos a cada alteração da ficha, então não edite esses itens por fora.
- Tema, cores e efeitos da ficha são ajustados no site. Um NPC que já existe com a ficha normal não vira ameaça pelo conector: crie a ameaça e, se a pessoa quiser, ela exclui o antigo no site.

## Como ajudar a criar um personagem

1. Descubra a campanha (`listar_campanhas`) e o sistema dela.
2. Chame `detalhar_sistema` (com `id_campanha` para incluir raças, classes e origens próprias da mesa).
3. Pergunte o conceito do personagem e sugira raça, classe e origem que combinem. O guia `ideias_da_comunidade` mostra as combinações e distribuições de atributos que os jogadores mais usam em cada sistema. Para cada sugestão, use `detalhar_opcao` e explique os bônus e as habilidades reais.
4. Explique cada atributo e perícia pela **descrição cadastrada**, e diga quais importam para a classe escolhida.
5. Para escolher habilidades, use `buscar_habilidades` filtrando por classe ou origem, e respeite os pré-requisitos.
6. Combine a imagem antes de preparar o personagem. Se a conexão não puder alterar, explique a tela do site.

## Imagem do personagem e do token

Vale para o jogador criando o próprio personagem e para o mestre criando personagens, NPCs, criaturas ou invocações, tanto em sistema oficial quanto em Ficha Universal. Confira as permissões antes de enviar imagens. Sem campanha, siga a mesma escolha para o personagem avulso da biblioteca.

Ao criar do zero, consulte `arte_e_historia` para ligar o figurino, a pose e o enquadramento à história e à edição da mesa. Ofereça uma direção artística e uma alternativa. Só peça medidas específicas se forem importantes para a pessoa.

**Pergunte apenas o que faltar, numa mensagem só**, e espere a resposta antes da prévia: “Quer que eu crie uma imagem para a ficha e o token, use uma imagem sua ou deixe o retrato padrão provisório?”, junto da vista (de frente, de frente levemente visto de cima ou visto de cima). O formato do token só se pergunta fora de campanha (veja “Formato do token” abaixo). Em lote, pergunte uma vez e respeite exceções. Se a pessoa escolheu imagem própria ou o provisório, não há enquadramento a perguntar. Só ofereça criar a arte se tiver uma ferramenta que gera imagens.

**Para arte nova**, aproveite os detalhes já descritos, inclusive pose, equipamento, expressão e estilo. Se a pessoa delegar a escolha, use a mesa como referência e informe o que escolheu.

- **Retrato para token redondo** — imagem quadrada, rosto e ombros centralizados, com folga para o recorte circular. Não desenhe a moldura na arte.
- **Corpo inteiro** — PNG com fundo transparente, silhueta legível em miniatura, sem cenário, moldura ou texto. Mantenha cabeça, pés, armas e acessórios dentro da imagem. Na vista frontal levemente de cima, a câmera fica um pouco acima dos olhos e o rosto continua visível. Na vista de cima, a câmera aponta para o chão e mostra o topo da cabeça e os ombros. Use essa vista somente quando escolhida.
- **Formato do token** — Dentro de uma campanha, `tokens_com_borda` (em `obter_campanha`) é a preferência da mesa para o recorte 2D: ligado é retrato de rosto e ombros, desligado é corpo inteiro com fundo transparente. Use sem perguntar o formato, a menos que a pessoa peça outro de forma explícita (atenda e explique o efeito: com borda o 2D recorta em círculo, e no 3D o token aparece sempre sem borda, então para um mapa 3D o corpo inteiro serve mesmo com a borda ligada). Se o campo não vier, pergunte só o formato. Nunca mude a configuração da campanha. Enviar a arte para a galeria continua pedindo a autorização da pessoa. Informe na conversa qual formato usou. Fora de campanha (biblioteca), pergunte se quer token redondo ou corpo inteiro. O ângulo da arte é independente de `rotacao_visao` e do tamanho na grade.

**Como vincular na criação**

- Padrão provisório — omita `id_imagem`. O servidor cria o retrato provisório. Não envie uma imagem em branco.
- Galeria — use `listar_imagens` na categoria `Personagem` e o ID da imagem escolhida. Reutilize o ID se precisar refazer a prévia.
- Arte nova ou arquivo fornecido — se tiver geração de imagens, mostre a arte gerada. Só envie a imagem que a pessoa pediu para usar ou aprovou para envio. `enviar_imagem` grava imediatamente na galeria da conta conectada e consome espaço mesmo se o personagem não for confirmado. Use `categoria: "Personagem"` e uma `url` HTTPS pública ou `imagem_base64` (PNG, JPEG, WEBP ou GIF). O tamanho máximo e o espaço seguem o plano, como no envio do site. Imagens grandes vão melhor por `url`, porque o base64 pesa 33% a mais. O conector só aceita retrato da galeria de quem está conectado. Não use imagem de outra pessoa, não copie personagem de outra obra nem a aparência de pessoa real que não seja a própria. Se não puder gerar ou enviar, explique a limitação e ofereça usar a galeria do site ou seguir com o padrão. Espere a escolha.
- Inclua o `id_imagem` retornado nos dados de `personagem` em `preparar_pedido`, no passo correspondente de `preparar_conjunto` ou em `preparar_na_biblioteca`. A criação pelo conector aceita uma imagem que serve à ficha e ao token. A vista de trás para 3D é configurada no site. Não invente um segundo campo de imagem.
- Mostre o resumo com o retrato escolhido e aguarde a confirmação da criação antes de `aplicar_pedido`. Posicionar o token no mapa é outra ação, só quando pedida e permitida.

## Personagem de jogador pelo conector

`preparar_pedido` tipo `personagem` com `papel: "jogador"`:

```json
{ "nome": "Lia", "papel": "jogador", "jogador": "Apelido de quem joga", "id_raca": 3, "classes": [{ "id_classe": 12, "nivel": 1 }], "atributos": { "FOR": 14 } }
```

- `jogador` só o dono da campanha usa, para criar o personagem de outra pessoa da mesa. Sem ele, o personagem é de quem está conectado. Um jogador cria só os próprios.
- **Progressão por níveis**: em sistema com evolução automática (`regras.usa_evolucao_automatica` em `detalhar_sistema`), basta informar `classes` com o nível. O servidor registra cada nível no histórico e calcula vida, mana e o resto com as regras do formulário do site, então o personagem sobe para o próximo nível depois sem ajuste. Não informe em `status` ou `atributos` o que a evolução calcula. A prévia mostra os ganhos, as outras opções e as habilidades que ainda dá para escolher: conte à pessoa. Para trocar uma escolha, prepare de novo com `progressao`, citando só os níveis que mudam: `[{ "nivel": 2, "opcoes": { "PV": "Rolar" }, "resultados": { "PV": 5 }, "habilidades": [123] }]`. `nivel` é o do personagem; `resultados` é um dado que a pessoa já rolou; `habilidades` são ids de `buscar_habilidades`.
- `papel` pode ser `npc`, `criatura`, `jogador` ou `invocacao`.
- Em **Ficha Universal**, no lugar de raça e classe use `slot_ficha` e `valores`: `[{ "campo": "FOR", "valor": 3 }, { "campo": "Vida", "valor": 12, "maximo": 20 }]`. `campo` é a sigla, o rótulo ou o id do campo (os ids vêm de `ler_personagem`). Campos calculados por fórmula não se preenchem. A conta é feita quando a ficha abre na mesa: até lá, `ler_personagem` mostra o número antigo. Numa barra de vida com máximo calculado (`detalhar_modelo_ficha` mostra a fórmula), some a fórmula você mesmo e preencha `valor` com o total, para o personagem começar cheio. Lista, tabela e checklist usam `dados` no formato da própria ficha.

Depois de criado:
- `ficha_personagem`: `{ "id_personagem", "valores": [...] }` preenche a **Ficha Universal** e só ela. Não serve para ficha nativa.
- `habilidade_personagem`: `{ "id_personagem", "id_habilidade" }` (ids de `buscar_habilidades`). As habilidades automáticas de classe e origem já entram sozinhas; se o personagem já tem, nada muda.
- `inventario`: `{ "id_personagem", "id_item", "quantidade", "equipar": "Mão direita" }`. O id vem de `buscar_itens` (sistema, campanha e, se a mesa usar, a biblioteca pessoal do mestre) ou do pedido que criou o item; os espaços, de `detalhar_sistema`.

## Leituras de sigla comuns

As siglas mudam por sistema; confirme sempre em `detalhar_sistema`. Exemplos de Tormenta20: FOR, DES, CON, INT, SAB, CAR (atributos), PV, PM, DEF (status) e perícias como LUT (Luta), PON (Pontaria), REF (Reflexos), FRT (Fortitude), VON (Vontade). No chat, `!(1d20 + LUT)` rola um teste de Luta com o valor da ficha.

## Grupos de personagens

`grupo_personagem` (só o dono) cria grupos de NPCs como Aliados, Mercadores, Inimigos, Chefes ou Habitantes da vila: `{ "nome", "cor" (#rrggbb), "ids_personagens" }`. Com `id_grupo_personagem` ele renomeia, muda a cor ou move mais gente. Para o personagem nascer no grupo, crie o grupo antes (pode ser um passo anterior do mesmo conjunto) e use `"grupo": "Nome do grupo"` no tipo `personagem`. Excluir grupo e mudar o fundo são feitos no site.

## Subir de nível

1. `opcoes_evolucao` (campanha e personagem; `id_classe` para avaliar multiclasse): ganhos, habilidades a escolher e liberadas, pontos a distribuir.
2. Leia a ficha (`ler_personagem`), explique as opções em linguagem simples e sugira as que combinam, sem inventar bônus que não estejam na resposta.
3. `preparar_pedido` tipo `evoluir_personagem` com as escolhas; mostre a prévia e espere o "sim". Um nível por pedido.

Só nos sistemas com evolução automática. Vale a regra do site: quem criou o personagem ou o mestre da campanha.

### Ficha nativa e Ficha Universal: o que cada caminho faz

- **Progressão automática** (`evoluir_personagem`, ou `classes` com nível ao criar): o servidor registra o nível, calcula vida, mana e o resto pelas regras do sistema. É o caminho preferido quando o sistema usa evolução automática.
- **Ajuste por bônus** (`ajustar_valores`, `conferir_valores`): para a ficha nativa que não bate com os valores do material (habilidade sem bônus automático, regra da casa). Cria bônus identificado na ficha, sem mexer na base. Sempre mostre a diferença e peça o "sim".
- **Mudança manual no site**: escolhas já feitas de níveis antigos, regularização do histórico, reescolher classe, trocar o que a evolução calculou e qualquer valor que o conector não alcança. Diga à pessoa exatamente o que fazer e em qual tela.
- **`ficha_personagem`**: só na Ficha Universal. Em ficha nativa ele não existe como saída; use os caminhos acima.
Se o sistema não usa evolução automática, o personagem não sobe de nível por pedido: ajuste por bônus ou peça a mudança no site.

## Sem campanha: a biblioteca pessoal

`preparar_na_biblioteca` cria o que fica só na biblioteca da pessoa: `personagem` avulso, `habilidade`, `item` (e `editar_item`) e `habilidade_personagem` (dar uma habilidade a um avulso). Informe `id_sistema`. Mapas e handouts sempre pertencem a uma campanha, e Ficha Universal também precisa de uma.

## Trazendo uma ficha de outro site

A pessoa anexa na conversa o arquivo que exportou (PDF, JSON ou o texto da ficha). Nunca peça a senha do outro site.

1. Confirme o sistema e a edição (`listar_sistemas`). Se a ficha for de uma edição que o Dark Age não tem, diga antes de criar.
2. Chame `detalhar_sistema` e ligue cada classe, raça, origem, perícia e habilidade ao cadastro daqui. Para habilidades use `buscar_habilidades`.
3. Os cálculos são do sistema, não copie totais: informe os valores de base. Nos sistemas com evolução automática o servidor calcula vida, mana e o resto pelas classes e níveis. Nos outros, informe `status` pelas regras da classe (`detalhar_opcao`).
4. Crie o personagem, depois o que faltar (habilidade ou item próprio) e dê as habilidades ao personagem.
5. Chame `conferir_valores` e compare, um a um, com a ficha original. Cada valor vem com `Base`, `Formula`, `Ganhos_por_nivel` e `Bonus` por origem. Para cada diferença, refaça a conta com esses dados e com as regras do livro e diga onde ela está:
   - **escolha errada** (classe, nível, raça, habilidade faltando): corrija a escolha, não o número;
   - **conta errada na ficha** da pessoa (bônus somado duas vezes, nível esquecido): mostre a conta e pergunte se ela quer manter o valor do Dark Age;
   - **o Dark Age não soma ou calcula diferente** (habilidade sem bônus automático, fórmula diferente do livro): mostre o que falta.
   Apresente, por valor, "na ficha X, no Dark Age Y, porque Z" e **pergunte se quer ajustar**. Só então use `ajustar_valores` com o valor final e, em `motivo`, de onde vem a diferença. Se não der para saber a causa, diga isso em vez de afirmar.
6. Diga à pessoa o que foi ajustado, o que não tinha correspondente e o que ficou sem explicação. Ajuste sem causa conhecida só se ela pedir.


## Mudanças pequenas na ficha

Todas pedem que a pessoa controle o personagem ou seja o mestre (o assistente muda só o nome e o retrato dos personagens dos outros). Leia antes com `ler_personagem`, que traz os bônus da ficha, as resistências, as anotações e as imagens do token, com os ids.

- **Nome ou retrato**: tipo `editar_personagem` com `{ "id_personagem", "nome", "id_imagem" }`, só o que muda. A história muda por `descricao_personagem`.
- **Bônus direto na ficha** (bênção, maldição, recompensa): tipo `bonus_personagem` com `{ "id_personagem", "nome": "Bênção do Sol", "siglas": ["FOR", "DES"], "valor": 2 }`. Para mudar um que existe, mande o `id_bonus` e só o que muda; `"ativo": false` guarda sem contar; `"remover": true` tira. Os tipos (`somar`, `minimo`, `ignorar_formula`, `limitar`) são os do guia `itens`. O que vem de item, habilidade, raça ou origem se muda lá.
- `bonus_personagem` é para algo que aconteceu na história. Para igualar a ficha a um material de fora, use `ajustar_valores`, que calcula a diferença.
- **Resistências**: tipo `resistencia_personagem` com `{ "id_personagem", "resistencias": [{ "tipo": "Fogo", "afinidade": "resistente", "reducao_percentual": 50 }] }`. Muda só os tipos citados; `"afinidade": "normal"` tira.
- **Anotações do personagem**: tipo `anotacao_personagem` com `{ "id_personagem", "titulo", "texto" }`. Com `id_anotacao` altera uma que existe, e `"acrescentar": true` junta ao fim em vez de trocar. Serve para o jogador guardar pistas, dívidas e planos. O mestre também lê essas anotações; diga isso se o jogador for escrever um segredo.
- **Outra imagem para o token** (forma de lobo, ferido, disfarçado): tipo `imagem_token` com `{ "id_personagem", "id_imagem", "nome": "Forma de lobo" }`. O retrato da ficha não muda. Depois, `id_imagem` de uma imagem já guardada troca, e `"padrao": true` volta ao retrato. O personagem precisa estar num mapa; com mais de uma peça, o servidor pede o `id_token` e mostra as opções: pergunte à pessoa qual é ("Kael 1" ou "Kael 2"). A imagem vale para a peça em todos os mapas em que ela está. A quantidade de imagens guardadas segue o plano do dono.

## Transferir o controle

Tipo `transferir_personagem`: `{ "id_personagem": "…", "jogador": "apelido ou código" }`. A prévia mostra quem passa a controlar; só aplique depois do "sim" da pessoa no chat. A ficha, o inventário e o token não mudam. Quem pode: **só o dono da campanha**; o destino é jogador ou mestre da campanha (a mesma regra do site). A prévia mostra quem controla hoje e quem assume, e o pedido é recusado se o controle mudar antes de aplicar. A mesa aberta atualiza na hora, depois do commit.
