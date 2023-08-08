# Linha de comando Linux
## comandos mais usados:
* `ls` :Lista todos os arquivos do diretório
* `df` :Mostra a quantidade de espaço usada no disco rígido
* `top` :Mostra o uso da memória
* `cd` :Acessa uma determinada pasta (diretório)
* `mkdir` :Cria um diretório
* `rm` :Remove um arquivo/diretório
* `cat` :Abre um arquivo
* `vi` :Abre o editor vi (lê-se viai) para editar/criar arquivos

## Comandos Essenciais Para Terminal (Linux)

Para utilizar um sistema linux muitas vezes é nescessário fazer tarefas utilizando o
terminal. Segue abaixo os comandos básicos mais importantes para navegação em
terminal. Mais comandos, ou comandos mais expecíficos, podem ser encontrados com
uma rápida pesquisa online. 

## Exemplos usados:
* Use `cd ..` (com dois pontos seguidos) para subir diretório acima
* Use `cd ~` [username] para acessar o diretório inicial de outro usuário.
* Use `cd–` (com um hífen) para mover para os diretórios anteriores.

* `ls -R` vai listar todos os arquivos nos subdiretórios.
* `ls -a` vai mostrar todos os arquivos ocultos.
* `ls -lh` vai listar todos os tamanhos de arquivos em formatos fáceis, como MB, GB ou TB.

* `cat >` nomedoarquivo.txt cria um novo arquivo
* `cat` nomedoarquivo1.txt nomedoarquivo2.txt > nomedoarquivo3.txt junta dois arquivos (1 e 2) em um novo (3).
* `tac` nomedoarquivo.txt exibe o conteúdo do arquivo em ordem reversa.

* Aqui está a sintaxe básica:

`mkdir [opção] nome_do_diretório`

Por exemplo, você deseja criar um diretório chamado Music:

`mkdir Music`

### Para criar um novo diretório chamado Songs dentro de Music, use este comando:

`mkdir Music/Songs`

O comando `mkdir` aceita muitas opções, como:

* `-p` ou `–parents` cria um diretório entre duas pastas existentes. Por exemplo, `mkdir -p Music/2020/Songs` criará o novo diretório “2020”.
* `-m` define as permissões do arquivo. Por exemplo, para criar um diretório com permissões completas de leitura, gravação e execução para todos os usuários, digite mkdir -m777 nome_do_diretório.
* `-v` imprime uma mensagem para cada diretório criado.


## Aqui está a sintaxe geral:

`rm nome_do_arquivo`

Para remover vários arquivos, digite o seguinte comando:

`rm nome_do_arquivo1 nome_do_arquivo2 nome_do_arquivo3`

Aqui estão algumas opções que você pode adicionar:

* `-i` solicita a confirmação do sistema antes de excluir um arquivo.
* `-f` permite que o sistema faça a remoção sem confirmação.
* `-r` exclui arquivos e diretórios recursivamente.

* `df [opções] [arquivo]`

Por exemplo, digite o seguinte comando se quiser ver quanto espaço o atual diretório ocupa em um formato legível por humanos:

`df -h`
## Essas são algumas opções que você pode usar:

O `df -m` exibe informações sobre o uso do sistema de arquivos em MBs.
`df -k` exibe o uso do sistema de arquivos em KBs.
`df -T` mostra o tipo de sistema de arquivos em uma nova coluna.

* `top`
Equivalente ao gerenciador de tarefas do Windows, o [comando top](https://www.hostinger.com.br/tutoriais/como-gerenciar-processos-no-linux-usando-linha-de-comando/) vai mostrar uma lista de processos que estão em execução e o quanto de CPU cada processo usa. Ele é muito útil para monitorar o uso dos recursos do sistema, especialmente para saber qual processo deve ser encerrado por consumir muitos recursos. Basta digitar top na CLI para executá-lo.

