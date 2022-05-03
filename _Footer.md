intaxe básica de escrita e formatação no GitHub
Neste artigo
Títulos
Estilizar texto
Citar texto
Citar código
Links
Links de seção
Links relativos
Imagens
Listas
Listas de tarefas
Mencionar pessoas e equipes
Fazer referências a problemas e pull requests
Fazer referência a recursos externos
Fazer upload de ativos
Usar emoji
Parágrafos
Notas de rodapé
Ocultando o conteúdo com comentários
Ignorar formatação markdown
Desabilitando a interpretação do Markdown
Leia mais
Crie formatação sofisticada para narração e código no GitHub com sintaxe simples.

Títulos
Para criar um título, adicione de um a seis símbolos # antes do texto do título. O número de # que você usa determinará o tamanho do título.

# O título maior
## O segundo maior título
###### O título menor
Títulos H1, H2 e H6 renderizados

Ao usar dois ou mais cabeçalhos, o GitHub gera automaticamente uma tabela de conteúdo que você pode acessar clicando em  dentro do cabeçalho do arquivo. Cada título do cabeçalho está listado na tabela de conteúdo e você pode clicar em um título para acessar a seção selecionada.

Captura de tela que destaca o ícone da tabela de conteúdo

Estilizar texto
Você pode indicar ênfase com texto em negrito, itálico ou riscado em campos de comentários e arquivos de .md.

Estilo	Sintaxe	Atalho	Exemplo	Resultado
Negrito	** ** ou __ __	Command+B (Mac) ou Ctrl+B (Windows/Linux)	**Esse texto está em negrito**	Esse texto está em negrito
Itálico	* * ou _ _     	Command+I (Mac) ou Ctrl+I (Windows/Linux)	*Esse texto está em itálico*	Esse texto está em itálico
Tachado	~~ ~~		~~Esse texto estava errado~~	Esse texto estava errado
Negrito e itálico aninhado	** ** e _ _		**Esse texto é _extremamente_ importante**	Esse texto é extremamente importante
Todo em negrito e itálico	*** ***		***Todo esse texto é importante***	Todo esse texto é importante
Citar texto
Você pode citar um texto com >.

Texto que não é uma citação

> Texto que é uma citação
Texto citado renderizado

Dica: Ao exibir uma conversa, você pode citar textos automaticamente em um comentário destacando o texto e digitando R. É possível citar um comentário inteiro clicando em  e em Quote reply (Resposta à citação). Para obter mais informações sobre atalhos de teclado, consulte "Atalhos de teclado".

Citar código
Você pode chamar código ou um comando em uma frase com aspas simples. O texto entre aspas simples não será formatado. Além disso, você pode pressionar o atalho no teclado Command+E (Mac) ou Ctrl+E (Windows/Linux) para inserir as aspas simples para bloqueio de código dentro de uma linha do markdown.

Use 'git status' para listar todos os arquivos novos ou modificados que ainda não receberam commit.
Bloco de código inline renderizado

Para formatar código ou texto no próprio bloco distinto, use aspas triplas.

Alguns comandos Git básicos são:
```
git status
git add
git commit
```
Bloco de código renderizado

Para obter mais informações, consulte "Criar e destacar blocos de código".

If you are frequently editing code snippets and tables, you may benefit from enabling a fixed-width font in all comment fields on GitHub. For more information, see "Enabling fixed-width fonts in the editor."

Links
Você pode criar um link inline colocando o texto do link entre colchetes [ ] e, em seguida, o URL entre parênteses ( ). Você também pode usar o atalho de teclado Command+K para criar um link. Quando você tiver selecionado texto, você poderá colar um URL da sua área de transferência para criar automaticamente um link a partir da seleção.

Este site foi construído usando [GitHub Pages](https://pages.github.com/).

Link renderizado

Dica: o GitHub cria links automaticamente quando URLs válidos são escritos em um comentário. Para obter mais informações, consulte "Referências e URLs vinculados automaticamente".

Links de seção
Você pode vincular diretamente a uma seção de um arquivo interpretado, passando o mouse sobre o título da seção para expor o link:

Link da seção no arquivo README para o repositório github/scientist

Links relativos
É possível definir links relativos e caminhos de imagens em seus arquivos representados para ajudar os leitores a acessar outros arquivos no repositório.

Um link relativo é um link que é relativo ao arquivo atual. Por exemplo, se você tiver um arquivo README na raiz do seu repositório e tiver outro arquivo em docs/CONTRIBUTING.md, o link relativo para CONTRIBUTING.md no seu README pode se parecer com isso:

[Diretrizes de contribuição para este projeto](docs/CONTRIBUTING.md)
GitHub transformará automaticamente o seu link relativo ou caminho da imagem baseado em qualquer branch em que você estiver no momento para que o link ou caminho sempre funcione. Você pode usar todas as operações de links relativos, como ./ e ../.

Os links relativos são mais fáceis para usuários que clonam o seu repositório. Os links absolutos podem não funcionar em clones do seu repositório - recomendamos usar links relativos para referir-se a outros arquivos no seu repositório.

Imagens
Você pode exibir uma imagem adicionando ! e por o texto alternativo em[ ]. Em seguida, coloque o link da imagem entre parênteses ().

![Isso é uma imagem](https://myoctocat.com/assets/images/base-octocat.svg)

Imagem interpretada

GitHub é compatível com a incorporação de imagens nos seus problemas, pull requests, discussões, comentários e arquivos .md. Você pode exibir uma imagem do seu repositório, adicionar um link para uma imagem on-line ou fazer o upload de uma imagem. Para obter mais informações, consulteFazer o upload de ativos".

Dica: quando você quiser exibir uma imagem que está no seu repositório, você deverá usar links relativos em vez de links absolutos.

Aqui estão alguns exemplos para usar links relativos para exibir uma imagem.

Contexto	Link relativo
Em um arquivo .md no mesmo branch	/assets/images/electrocat.png
Em um arquivo .md em outro branch	/../main/assets/images/electrocat.png
Em problemas, pull requests e comentários do repositório	../blob/main/assets/images/electrocat.png
Em um arquivo .md em outro repositório	/../../../../github/docs/blob/main/assets/images/electrocat.png
Em problemas, pull requests e comentários de outro repositório	../../../github/docs/blob/main/assets/images/electrocat.png?raw=true
Observação: Os dois últimos links relativos na tabela acima funcionarão para imagens em um repositório privado somente se o visualizador tiver pelo menos acesso de leitura ao repositório privado que contém essas imagens.

Para obter mais informações, consulteLinks relativos,."

Especificando o tema para o qual uma imagem será exibida
Você pode especificar o tema para o qual uma imagem é exibida acrescentando #gh-dark-mode-only ou #gh-light-mode-only no final de uma URL da imagem, em Markdown.

Nós distinguimos entre os modos de cores claro e escuro. Portanto, há duas opções disponíveis. Você pode usar essas opções para exibir imagens otimizadas para fundos escuros ou claros. Isso é particularmente útil para imagens PNG transparentes.

Contexto	URL
Tema escuro	![GitHub Light](https://github.com/github-light.png#gh-dark-mode-only)
Tema claro	![GitHub Dark](https://github.com/github-dark.png#gh-light-mode-only)
Listas
Você pode criar uma lista não ordenada precedendo uma ou mais linhas de texto com - ou *.

- George Washington
- John Adams
- Thomas Jefferson
Lista não ordenada renderizada

Para ordenar a lista, coloque um número na frente de cada linha.

1. James Madison
2. James Monroe
3. John Quincy Adams
Lista ordenada renderizada

Listas aninhadas
Você pode criar uma lista aninhada recuando um ou mais itens da lista abaixo de outro item.

Para criar uma lista aninhada usando o editor web do GitHub ou um editor de texto que usa uma fonte monoespaçada, como o Atom, você pode alinhar sua lista visualmente. Digite caracteres de espaço na fonte do item da lista aninhada, até que o caractere de marcador da lista (- ou *) fique diretamente abaixo do primeiro caractere do texto no item acima dele.

1. Primeiro item da lista
   - Primeiro item de lista aninhado
     - Segundo item de lista aninhada
Note: In the web-based editor, you can indent or dedent one or more lines of text by first highlighting the desired lines and then using Tab or Shift+Tab respectively.

Lista aninhada com alinhamento destacado

Lista com dois níveis de itens aninhados

Para criar uma lista aninhada no editor de comentários do GitHub, que não usa uma fonte monoespaçada, você pode observar o item da lista logo acima da lista aninhada e contar o número de caracteres que aparecem antes do conteúdo do item. Em seguida, digite esse número de caracteres de espaço na fonte do item da linha aninhada.

Neste exemplo, você pode adicionar um item de lista aninhada abaixo do item de lista 100. Primeiro item da lista recuando o item da lista aninhada com no mínimo cinco espaços, uma vez que há cinco caracteres (100.) antes de Primeiro item da lista.

100. Primeiro item da lista
     - Primeiro item da lista aninhada
Lista com um item de lista aninhada

Você pode criar vários níveis de listas aninhadas usando o mesmo método. Por exemplo, como o primeiro item da lista aninhada tem sete caracteres (␣␣␣␣␣-␣) antes do conteúdo da lista aninhada Primeiro item da lista aninhada, você precisaria recuar o segundo item da lista aninhada com sete espaços.

100. Primeiro item da lista
     - Primeiro item da lista aninhada
       - Segundo item da lista aninhada
Lista com dois níveis de itens aninhados

Para obter mais exemplos, consulte a Especificação de markdown em estilo GitHub.

Listas de tarefas
To create a task list, preface list items with a hyphen and space followed by [ ]. Para marcar uma tarefa como concluída, use [x].

- [x] #739
- [ ] https://github.com/octo-org/octo-repo/issues/740
- [ ] Add delight to the experience when all tasks are complete :tada:
Lista de tarefas gerada

Se a descrição do item da lista de tarefas começar com parênteses, você deverá ignorar com \:

- [ ] \(Optional) Abrir um problema de acompanhamento

Para obter mais informações, consulte "Sobre listas de tarefas".

Mencionar pessoas e equipes
Você pode mencionar uma pessoa ou equipe no GitHub digitando @ mais o nome de usuário ou nome da equipe. Isto desencadeará uma notificação e chamará a sua atenção para a conversa. As pessoas também receberão uma notificação se você editar um comentário para mencionar o respectivo nome de usuário ou da equipe. Para obter mais informações, sobre notificações, consulte "Sobre notificações."

@github/suporte O que você acha dessas atualizações?

@menção renderizada

Quando você menciona uma equipe principal, os integrantes de suas equipes secundárias também recebem notificações, simplificando a comunicação com vários grupos de pessoas. Para obter mais informações, consulte "Sobre equipes".

Digitar um símbolo @ chamará uma lista de pessoas ou equipes em um projeto. A lista é filtrada à medida que você digita. Portanto, assim que você achar o nome da pessoa ou da equipe que está procurando, use as teclas de seta para selecioná-lo e pressione tab ou enter para completar o nome. Para equipes, digite nome da @organização/equipe e todos os integrantes dessa equipe serão inscritos na conversa.

Os resultados do preenchimento automático são restritos aos colaboradores do repositório e qualquer outro participante no thread.

Fazer referências a problemas e pull requests
Você pode trazer à tona uma lista de problemas e pull requests sugeridos no repositório digitando #. Digite o número ou o título do problema ou da pull request para filtrar a lista e, em seguida, pressione tab ou enter para completar o resultado destacado.

Para obter mais informações, consulte "Referências e URLs vinculados automaticamente".

Fazer referência a recursos externos
Se as referências de link automático personalizado estão configuradas para um repositório, referências a recursos externos, como um problema do JIRA ou um ticket do Zendesk, serão convertidas em links encurtados. Para saber quais links automáticos estão disponíveis no repositório, entre em contato com alguém com permissões de administrador no repositório. Para obter mais informações, consulte "Configurar links automáticos para fazer referência a recursos externos".

Fazer upload de ativos
Você pode fazer upload de ativos como imagens, arrastando e soltando, fazendo a seleção a partir de um navegador de arquivos ou colando. É possível fazer o upload de recursos para problemas, pull requests, comentários e arquivos .md no seu repositório.

Usar emoji
Você pode adicionar emoji à sua escrita digitando :EMOJICODE:.

@octocat :+1: Este PR parece ótimo - está pronto para o merge! :shipit:

Emoji renderizado

Digitar : trará à tona uma lista de emojis sugeridos. A lista será filtrada à medida que você digita. Portanto, assim que encontrar o emoji que estava procurando, pressione Tab ou Enter para completar o resultado destacado.

Para obter uma lista completa dos emojis e códigos disponíveis, confira a lista de emojis.

Parágrafos
Você pode criar um parágrafo deixando uma linha em branco entre as linhas de texto.

Notas de rodapé
Você pode adicionar notas de rodapé ao seu conteúdo usando esta sintaxe entre colchetes:

Essa é uma simples nota de rodapé[^1].

Uma nota de rodapé também pode ter várias linhas[^2].  

Você também pode usar palavras, para se adequar melhor ao seu estilo de escrita[^note].

[^1]: Minha referência.
[^2]: Cada nova linha deve ser precedida de 2 espaços.  
  Isso permite que você tenha uma nota de rodapé com várias linhas.
[^note]:
    Named footnotes will still render with numbers instead of the text but allow easier identification and linking.  
    Essa nota de rodapé também foi feita com uma sintaxe diferente usando 4 espaços para novas linhas.
A nota de rodapé será interpretada da seguinte forma:

Nota de rodapé interpretada

Observação: A posição de uma nota de rodapé no seu Markdown não influencia o lugar onde a nota de rodapé será interpretada. Você pode escrever uma nota de rodapé logo após sua referência à nota de rodapé, e ela continuará sendo interpretada na parte inferior do Markdown.

Notas de rodapé não são compatíveis nos wikis.

Ocultando o conteúdo com comentários
Você pode dizer a GitHub para ocultar o conteúdo do markdown interpretado, colocando o conteúdo em um comentário HTML.

<!-- This content will not appear in the rendered Markdown -->
Ignorar formatação markdown
Você pode dizer a GitHub para ignorar (ou sair) a formatação do Markdown usando \ antes do caractere do Markdown.

Vamos renomear \*our-new-project\* para \*our-old-project\*.

Caractere com escape renderizado

Para obter mais informações, consulte "Sintaxe markdown" de Daring Fireball.

Desabilitando a interpretação do Markdown
When viewing a Markdown file, you can click  at the top of the file to disable Markdown rendering and view the file's source instead.

Display Markdown as source

Disabling Markdown rendering enables you to use source view features, such as line linking, which is not possible when viewing rendered Markdown files.

Leia mais
Especificações de markdown em estilo GitHub
"Sobre escrita e formatação no GitHub"
"Trabalhar com formatação avançada"
"Dominar o markdown"
Esse documento ajudou você?

Política de Privacidade
Ainda precisa de ajuda?
Pergunte à comunidade do GitHub
Entrar em contato com o suporte
© 2022 GitHub, Inc.
Term