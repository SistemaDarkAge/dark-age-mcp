# Primeiro acesso: conferir a conexão e escolher o próximo passo

Use quando a pessoa acabou de conectar o Dark Age, pergunta se a conexão funcionou ou não sabe por onde começar. Não altere nada nesta etapa.

## 1. Conferir

1. Veja se as ferramentas do Dark Age aparecem na conversa. Se não aparecerem, diga que o conector não está ligado neste aplicativo e peça para a pessoa abrir a página Conectar sua IA no site (menu Campanhas). Enquanto isso, ajude só com texto, sem inventar dados do site.
2. Chame `listar_campanhas`. Isso prova só a leitura. Lista vazia também é sucesso: a conta está conectada, mas nenhuma campanha está disponível nesta conexão (pode não haver campanha ainda). Não liste nomes de campanhas sem necessidade; diga só quantas são.
3. Chame `minha_conexao`: ela mostra se a conexão foi autorizada só para ler ou também para gravar. É a única resposta que diz isso. `minhas_permissoes` é o papel na campanha e `meu_plano` são as cotas; nenhuma das duas informa a permissão de gravar.
4. Se uma ferramenta falhar, leia a mensagem e explique em uma frase o que ela pede (entrar de novo, permitir criar e alterar, ou o papel na campanha). Reconectar só resolve a falta de permissão da conexão; o papel na campanha continua valendo.
5. Se a conexão for só de leitura, avise que dá para consultar, mas criar e alterar exige a permissão "Criar e alterar conteúdo", que só aparece na tela do Dark Age quando o aplicativo a pede. Se não aparecer, repetir a mesma autorização não acrescenta escrita: a pessoa deve remover o conector no aplicativo e adicionar de novo, ou usar outro aplicativo.

## 2. Dizer o que funcionou

Uma linha, só com o que foi verificado. Exemplo: "Consegui consultar suas campanhas. Nenhuma está disponível nesta conexão. A conexão pode gravar (ou: só consulta)." Se `minha_conexao` não existir ou falhar, diga "A permissão para gravar ainda não foi verificada". Não crie prévia nem envie imagem para testar. Só diga "teste concluído" depois de uma chamada que de fato respondeu.

## 3. Oferecer o próximo passo

- Criar uma campanha nova (guia `montar_campanha`).
- Continuar uma campanha que já existe: antes, `minhas_permissoes` com o id dela. Mestre: `obter_campanha` e `conferir_campanha`. Jogador: a própria ficha, as ações e os materiais que ele vê. Assistente e espectador: só o que as permissões reais mostram. Planejamento sem gravar não envia nada.
- Criar o meu personagem (guias `personagens_e_sistemas` e `arte_e_historia`).
- Preparar a próxima sessão, só planejando ou já cadastrando o que falta.

Pergunte qual, em uma frase. Aceite "decide por mim" nas escolhas criativas e mantenha a confirmação antes de gravar.
