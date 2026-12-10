Layout Customizável para Live

Tela de espera para lives com contagem regressiva, editor em tempo real e exportação pronta para o OBS Studio. Feito em HTML, CSS e JavaScript puro, em um único arquivo, sem instalação e sem backend.

Demo: https://adrianossantos570-spec.github.io/layout-customizavel/

O que ele faz

Você edita a tela de abertura da sua live direto no navegador, vê o resultado na hora e baixa um arquivo HTML limpo para usar como Fonte de Navegador no OBS.
Recursos

• Editor ao vivo: painel lateral para mudar textos, cores e estilo em tempo real. A tecla H mostra ou oculta o painel.

• Textos editáveis: etiqueta superior, título, subtítulo, rodapé para redes sociais, texto acima do relógio e texto exibido quando a contagem chega a zero.

• Presets de texto: Já vai começar, Carregando jogo, Volto já e Live encerrada.

• Temporizador regressivo: contagem por duração (minutos e segundos) ou até um horário fixo, como 20:00, com iniciar, pausar e zerar.

• Três estilos visuais: Gamer (neon moderno), Retrô (pixel e arcade) e Minimalista.

• Nove temas coloridos: Roxo neon, Oceano, Floresta, Pôr do sol, Rosa choque, Fogo, Ouro, Gelo e Cyberpunk, além de seletores livres de cor de destaque e de fundo.

• Foto de fundo: escolha uma imagem do computador ou cole um link, com controle para escurecer a foto e manter o texto legível.

• Capa do jogo: espaço próprio para a capa, com envio de arquivo ou link e controle de tamanho.

• Fundo transparente: ideal para sobrepor a gameplay no OBS.

• Configurações salvas: o navegador lembra de tudo ao atualizar a página, com botão para restaurar o padrão.

• Exportação para o OBS: baixa um arquivo HTML com as suas configurações embutidas e o editor oculto.

Como usar

1.  Abra a página do projeto no navegador.  

2.  Personalize textos, cores, foto de fundo e capa do jogo no painel lateral.

3.  Clique em Baixar HTML pronto para o OBS.

4.  No OBS Studio, adicione uma nova fonte do tipo Navegador.

5.  Marque a opção de arquivo local e selecione o arquivo baixado (tela_espera_obs.html).

6.  Defina a largura e a altura do canvas, por exemplo 1920 por 1080.

7.  Se quiser, ative a opção de atualizar o navegador quando a cena ficar ativa, para a contagem por duração recomeçar a cada vez que a cena aparecer.

Tecnologias

• HTML5, CSS3 e JavaScript puro

• Google Fonts (Inter, Montserrat, Rajdhani e Press Start 2P)

• Armazenamento local do navegador (localStorage)

• Hospedagem no GitHub Pages

Estrutura do projeto
O projeto inteiro está em um único arquivo, o index.html. O arquivo exportado para o OBS é gerado a partir dele, com as configurações do usuário embutidas.
Rodando localmente

Baixe o repositório e abra o index.html em qualquer navegador moderno. Não há dependências para instalar.

Ideias para o futuro

• Mais temas e estilos de animação
• Opção de música ou som quando a contagem zerar
• Importar e exportar configurações em arquivo

Autor
Desenvolvido por Drizz. Sugestões e feedback são bem-vindos.
