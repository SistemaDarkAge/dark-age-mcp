# Campanhas no Dark Age

A campanha é a mesa de jogo. Tudo pertence a uma campanha: personagens, tokens, mapas, itens, músicas, anotações e o chat.

## Papéis

- **Mestre**: quem cria a campanha. Prepara mapas, cria NPCs e criaturas, controla a iniciativa, a visão dinâmica, o clima e a música, e vê tudo.
- **Jogador**: entra pelo convite e cria o próprio personagem pelo fluxo de criação do sistema da campanha. Vê só o que o mestre mostra e o que o personagem enxerga.

`listar_campanhas` diz em quais campanhas a pessoa é mestre (`Mestre = true`).

## Criar uma campanha (4 etapas, só o nome é obrigatório)

1. **Nome** da história. O resto pode ficar para depois.
2. **Sistema**: define a ficha, os itens e as habilidades da mesa. Para regras próprias ou homebrew, escolha **Ficha Universal**; nela dá para indicar um **sistema de base** (opcional) que empresta itens, habilidades e classes.
3. **Descrição** (opcional): o clima da mesa; ajuda quem procura campanha a encontrar a sua.
4. **Quem pode entrar**: privada (só por convite) ou pública. Campanha pública exige capa; sem capa ela continua privada. Vagas: zero significa sem limite. Há um bloco avançado com a escala da régua, a guilda da campanha e a data da próxima sessão.

As fichas dos personagens seguem o sistema da campanha, então ajude a pessoa a escolher o sistema antes de os jogadores criarem personagens.

Pelo conector, `preparar_campanha` cria a campanha (privada, com a pessoa como mestre) depois da confirmação. Para um sistema que está no site, informe o `id_sistema`. Para um sistema de livro que não está no site, ou homebrew, use Ficha Universal: copie o modelo pronto mais parecido (`id_modelo_ficha`) ou adapte o JSON de um modelo (`detalhar_modelo_ficha` com `incluir_estrutura`) com os atributos e as fórmulas do livro, sem copiar trechos longos do texto.

Depois de criada, a IA monta o resto pela conversa: personagens de jogador, NPCs e criaturas com ficha, habilidades e itens equipados, mapas 2D, 2.5D e 3D com tokens, pistas e portais, handouts, habilidades e itens da campanha, Ficha Universal, história, anotações do mestre e Espaço da História. Um cadastro usa `preparar_pedido`; uma aventura inteira usa `preparar_conjunto` (guia `montar_campanha`). Cada prévia só é gravada depois do "sim" da pessoa no chat; ela ajusta tudo no site depois, se quiser.

## Convidar jogadores

No painel da campanha, na lista de jogadores, o mestre abre o **convite por link**, ativa o link e envia (Discord, WhatsApp). Quem abre logado entra direto; quem não tem conta cria uma grátis. Qualquer pessoa com o link entra, então trate o link como chave: quando a mesa encher, desative ou gere outro.

Pelo conector, o dono pede o link: tipo `convite_campanha` com `{}` liga o convite e, depois do sim, a resposta traz o endereço para enviar (se já existe, volta o mesmo). `{ "ativo": false }` desliga. Se o link mudar entre a prévia e o sim, o pedido volta como conflito e nada muda: prepare outro e mostre o resumo novo. Num conjunto, use uma vez só. Avise que qualquer pessoa com o link entra e entregue-o só a quem pediu, sem escrevê-lo em handout, história ou outro texto da campanha.

## Planos

Use `meu_plano` para saber o plano da pessoa, quantas campanhas ela ainda pode criar e a tabela completa do que cada plano libera. Resumo:

- **Aldeão** (gratuito): até 3 campanhas ativas como mestre, 1 guilda, até 5 mapas 2.5D por campanha, sem mapas 3D. Ferramentas de mesa com teto por campanha (relógios, contadores, timers, tabelas e travas). Clima com os efeitos básicos.
- **Duque**: campanhas ilimitadas, até 3 guildas, 2.5D ilimitado, 5 mapas 3D por campanha (mais espaços extras comprados com moedas), magias 3D, livro 3D em handouts, clima completo, paredes automáticas, todos os efeitos visuais de token, texturas de dado especiais, banners e prioridade na fila.
- **Arquiduque**: tudo do Duque, mapas 3D sem limite, importação de modelo 3D em handouts e conjuntos de magia personalizados.
- **Escudeiro**: planos à parte com mais armazenamento.
- Para todos: Ficha Universal, visão dinâmica e Fog of War.

O que vale para recursos da campanha (mapas, ferramentas de mesa, handouts 3D) é o plano do **dono da campanha**, não o de quem está jogando. Perder o plano não apaga nada: o que passa do limite fica trancado e volta quando o plano volta. Não ofereça o que o plano não cobre e não prometa preços: indique a tela Planos do site.

## O que mais existe dentro da campanha

- **Espaço da História**: um canvas privado do mestre para organizar a trama (notas de Evento, NPC, Local, Conflito, Mistério, Segredo, Ideia; condicionais ligadas por linhas; pastas e vários quadros). Os jogadores não veem.
- **Handouts**: documentos que o mestre entrega aos jogadores; no mapa 3D viram livros ou pergaminhos.
- **Itens e loja**, **habilidades**, **raças, classes e origens próprias**: o mestre pode criar conteúdo só da campanha, além do que o sistema oficial já traz. Em `detalhar_sistema`, passe `id_campanha` para incluir esse conteúdo.
- **Músicas e clima**, **chat**, **iniciativa**: veja o guia `mesa`.

## Dicas para ajudar um mestre a começar

1. Ajude a escolher o sistema (use `listar_sistemas`).
2. Monte uma primeira cena: um mapa 2D simples com grade, os tokens dos jogadores e uma ou duas criaturas.
3. Ensine a convidar por link e peça que cada jogador crie o personagem antes da sessão.
4. Sugira usar o Espaço da História para anotar ganchos e segredos.

## Configurações da campanha

A campanha criada pelo conector já nasce pronta para jogar: o passo a passo inicial do site (ajustes, tokens, ficha) não aparece para o mestre. Quase tudo tem um padrão bom; **não pergunte à pessoa o que ela não precisa decidir**. Pergunte só o que muda o jeito de jogar:

- automação das jogadas (0 nenhuma, 1 parcial, 2 completa) e quem aplica o dano;
- o que os jogadores podem criar (itens, habilidades) e se a campanha é aberta;
- visão e névoa de guerra, portas, nome dos tokens, escala da régua (ex.: 1,5 m por quadrado).

`configuracoes_campanha` lista todas as opções (chave, tipo, limites, padrão do site) e, com `id_campanha`, o valor atual. Para definir já na criação, use o parâmetro `configuracoes` de `preparar_campanha`; depois de criada, `preparar_pedido` tipo `configuracao_campanha` com `{ "valores": { "automacao": 1, "campanha_aberta": false } }` (só o dono). Ficam só no site: recursos de combate, status acima dos tokens, câmera 3D e o link de transmissão.

## Condições (buffs e debuffs)

`listar_condicoes` traz as condições do sistema (Envenenado, Caído...) e as criadas na campanha, com seus modificadores. O mestre cria as dele com `preparar_pedido` tipo `condicao`:

```json
{ "nome": "Bênção do Sol", "icone": "fa-sun", "descricao": "Luz dourada protege o alvo.",
  "modificadores": [{ "sigla": "FOR", "valor": 2 }, { "sigla": "DES", "valor": -1 }] }
```

Valor positivo é buff, negativo é debuff. As siglas são as do sistema (`detalhar_sistema`) ou, na Ficha Universal, os identificadores numéricos da ficha. Para alterar uma condição da campanha, informe `id_condicao`; as do sistema não mudam. Quem recebe a condição (e por quantos turnos) é decidido na mesa.


## Raças, classes e origens próprias

O mestre cria opções que só existem na campanha dele. Tipos `raca_campanha`, `classe_campanha` e `origem_campanha`:

```json
{ "nome": "Draconato", "descricao": "Sangue de dragão corre nas veias.", "id_imagem": "00000000-0000-0000-0000-000000000001",
  "bonus": [{ "sigla": "FOR", "valor": 2 }, { "sigla": "CAR", "valor": 1 }] }
```

- Raça e classe principais precisam de imagem (`enviar_imagem` ou `listar_imagens`). Sub-raça (`id_raca_pai`) e subclasse (`id_classe_pai`) usam a imagem da principal e podem partir de uma do sistema. Origem não tem imagem.
- `bonus` vale em raça e origem. Classe não tem bônus direto no site: crie uma habilidade com `id_classe`, `nivel` e `bonus` (guia `habilidades`).
- Num conjunto, crie a classe primeiro e as habilidades depois, com `"id_classe": "$classe"`.
- Para alterar, informe `id_raca`, `id_classe` ou `id_origem` e só o que muda (`remover_bonus` tira). As do sistema não mudam.
- Na Ficha Universal os bônus entram por item, habilidade ou direto no personagem.
- Antes de criar, veja em `detalhar_sistema` com `id_campanha` se já existe: o site recusa nome repetido.

## Alterar nome, descrição e capa

Tipo `editar_campanha`: `{ "nome", "descricao", "id_imagem" }`, só o que muda (`id_imagem: null` remove a capa; a imagem vem de `enviar_imagem`). Só o dono da campanha. Se o nome ou a descrição mudaram depois da prévia, o pedido é recusado. Sistema, mestres e permissões não mudam por aqui.

## Calendário e crônica

Leia com `ler_calendario_e_cronica` (participantes leem; só o dono grava). Os dois vêm como texto JSON do site. Para mudar, use o tipo `calendario_campanha` (`{ "eventos": {"2026-12-20": [...]}, "tema": "..." }`) ou `cronica_campanha` (`{ "cronica": [...] }`), sempre com o conteúdo inteiro que você leu mais a mudança: o pedido substitui tudo. Se o calendário ou a crônica mudar no site depois da prévia, o pedido é recusado. O site recalcula a próxima sessão e a mesa aberta é atualizada só depois de gravar. A crônica segue a proteção do site: não aceita trocar várias entradas por uma lista vazia, e uma única entrada nova é acrescentada às existentes.
