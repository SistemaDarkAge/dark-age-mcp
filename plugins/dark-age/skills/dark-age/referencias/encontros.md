# Preparar um encontro (sem iniciar o combate)

O conector **prepara** a cena; **quem inicia o combate, revela segredos e rola iniciativa é o mestre, no site**. Nenhuma ferramenta do conector inicia combate, rola iniciativa, transmite aos jogadores ou gasta recursos de personagem.

## Receita com o que existe hoje

Monte tudo num `preparar_conjunto` (um passo depende do anterior pelo `ref`) e só depois peça a confirmação da pessoa:

1. Grupo dos inimigos: tipo `grupo_personagem` (`{ "nome": "Encontro: Sótão", "cor": "#ef5350" }`).
2. Criaturas (em Ordem Paranormal, a ficha de **Ameaça** só se cria no site; veja `personagens_e_sistemas`): `personagem` com `"grupo": "Encontro: Sótão"` (ou `clonar_personagem` de um modelo, `copias` até 10). Ajuste a ficha com `habilidade_personagem` e `inventario` (e `ficha_personagem`, que só vale em campanha de **Ficha Universal**; em sistema nativo use `ajustar_valores`) (a recompensa pode ser um item no inventário da criatura).
3. Posição: `posicionar_personagem` em um mapa existente (`ler_mapa` mostra tokens, pontos de interesse, portais, lugares e a observação do mapa; paredes e portas de cena não vêm na resposta, então confira o ponto com o mestre ou pelo mapa no site) ou `posicao_inicial`. Confira antes se o ponto não cai em parede nem fora do mapa.
4. Pistas e portas: `ponto_interesse` (com handouts ligados) e `portal`; trancas por `ferramenta_mesa` tipo `cadeado`. Mantenha tudo **oculto** até o mestre revelar.
5. Anote no Espaço da História (`espaco_historia`, categoria `conflito`) o que o grupo precisa saber: CD, resistências, recompensa, condição de fuga. Segredos só aí e nas anotações do mestre.
6. Conferência: `conferir_campanha` (fichas sem atributos, portais sem volta) e `ler_mapa`.

## O que o conector NÃO faz

- Iniciar combate, rolar iniciativa, avançar turno, transmitir cena ou mensagem aos jogadores: tudo isso o mestre faz no site, na hora certa.
- Simular ataques e magias gastando ou não recursos: não existe simulação no servidor. Para estimar, use `listar_acoes_de_cadastro` e `conferir_valores` e faça a conta com a pessoa, sem aplicar nada.
- Iluminação, clima, câmera 2.5D/3D e cópias de token com borda e rotação por pedido: configure no site (guia `mapas`).
- Lojas da campanha, receitas, baralhos, músicas e fundos: ainda não têm pedido no conector.

## Tesouro e Palco

- Tesouro: tipo `distribuir_tesouro` (entradas repetidas do mesmo personagem e moeda são somadas na prévia; moedas somam ao saldo). Mostre a prévia e só aplique depois do "sim".
- Palco: `listar_entidades_personagem` (id_entidade e tokens), `listar_roteiros_palco`, `ler_roteiro_palco` e o tipo `roteiro_palco` gravam o roteiro; ele só toca quando o mestre clica no site.

## Antes de dizer que está pronto

Liste para a pessoa: o que foi criado (ids), o que ficou oculto, o que ela ainda precisa revisar no site e que **nada foi iniciado nem revelado**.
