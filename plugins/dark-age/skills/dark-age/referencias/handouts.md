# Handouts

Handouts são os documentos da campanha que o mestre entrega aos jogadores: cartas, bilhetes, mapas do tesouro, fotos, livros. Ficam na aba Handouts da mesa e podem aparecer num ponto do mapa.

## Como funcionam no site

- Tipos: **carta**, **documento**, **bilhete**, **livro**, **mapa**, **objeto**, **foto** e **outro**. Nas mesas do Dark Age, cartas são as mais usadas, seguidas de "outro", fotos e documentos.
- Cada handout nasce **oculto**: só o mestre e os assistentes veem. Revelar mostra para todos os jogadores na hora.
- Quase todos os handouts têm uma imagem. O texto costuma ser curto (uma carta, uma pista); o detalhe fica no que o mestre narra.
- O **Livro 3D** (folhear páginas) exige o plano Duque, e importar um modelo 3D exige o Arquiduque. Isso é feito no site.

## Cópias no inventário

- No menu de contexto do handout, o mestre usa **Entregar cópias**, marca um ou mais personagens e define a quantidade por pessoa. O original continua na biblioteca. Entregar um documento oculto permite a leitura por quem recebeu sem revelá-lo à mesa inteira.
- Quando o personagem tem cópias, o painel **Handouts** aparece abaixo dos itens no **Inventário**. Clique na miniatura para abrir o documento. Para passar cópias adiante, use o ícone de transferência no canto da miniatura, escolha o personagem e a quantidade e confirme em **Transferir**.
- **Com o grupo** mostra quem guarda os documentos revelados. A consulta fica no painel e também na biblioteca de handouts da mesa, mesmo para quem não tem cópias. Só o mestre vê todas as posses de documentos ocultos.
- No mapa, um handout novo colocado como peça ganha uma cópia. No 3D, salve a cena. Em **Documentos** de um ponto ou baú, selecione o handout em **Escolher documento**. Ele entra na lista com uma cópia. Ajuste a quantidade se precisar. Zero mantém só a consulta, inclusive nos anexos antigos. Para jogadores pegarem, revele o documento e o ponto ou libere o baú. **Pegar** leva uma cópia e retira o vínculo quando acaba. A imagem ou modelo que representa o ponto permanece no mapa.
- Posse, entrega, transferência, estoque de cópias e baús de objetos são configurados no site. O conector não faz essas operações nem lista os donos. Quem recebeu cópia de um documento oculto lê o texto no **Inventário** do site: pelo conector o jogador só lê os revelados.

## Pelo conector

Ler: `indice_handouts` (paginado, com `busca` no nome e no texto inteiro, e `Proximo_inicio` quando há mais) e `ler_handout` (texto completo, imagem e pistas em que aparece). `listar_handouts` serve só para uma visão rápida (até 200 registros, resumos curtos). `listar_handouts` (o jogador recebe só os revelados, com a figura deles; `id_imagem` mostra a imagem de cada documento e vem vazio quando não tem).

Criar: `preparar_pedido` tipo `handout`:

```json
{ "nome": "Carta do barão", "texto": "Caro amigo...", "tipo": "carta", "oculto": true }
```

Alterar: tipo `editar_handout`, informando só o que muda:

```json
{ "id_handout": 42, "texto": "P.S.: queime esta carta.", "acrescentar": true }
```

- `acrescentar: true` junta ao fim; sem ele, o texto é **substituído** (avise a pessoa).
- `oculto: false` revela aos jogadores na hora. Só faça isso quando o mestre pedir.
- A **imagem** do handout vai em `id_imagem` (de `enviar_imagem` ou `listar_imagens`), na criação ou na edição. Para **trocar só a imagem**, mande `{ "id_handout": 42, "id_imagem": "…" }`: texto, nome e visibilidade ficam como estão. Confira depois com `listar_handouts`. Livro 3D e posição no mapa são ajustados no site.
- Material de livro com muitos documentos: crie **um handout por documento**, com o texto fiel ao original resumido e a imagem correspondente, tudo oculto. Não pule os handouts: eles são parte da aventura.
- Se alguém editar o handout no site entre a prévia e o "sim", o pedido volta como conflito: leia de novo e prepare outra versão.

## Boas práticas

- Um handout por pista. Prefira textos curtos, na voz de quem escreveu.
- Crie oculto e diga ao mestre quando revelar ("revele quando abrirem o baú").
- Para segredos que os jogadores nunca devem ver, use o Espaço da História ou as anotações do mestre, não um handout.
