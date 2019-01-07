# Importação da Coleção de Serviços

Após a geração do arquivo da coleção de serviços com o *emsbuscatalog-2-postman* o próximo passo é importar o que foi gerado dentro do Postman.

## Importação

[[https://raw.githubusercontent.com/wiki/mateusmanuel/emsbuscatalog-2-postman/images/import.gif|alt=Importar Arquivo]]

Note que após subir o arquivo, existe uma demora para o processamento até que a coleção apareça. É algo em torno de 30 segundos, mas varia de acordo com o tamanho do arquivo e o poder computacional de processamento.

## Ambientes

As requisições geradas pelo *emsbuscatalog-2-postman* fazem uso da variável **host**. O uso que mais se adequa é como variável de ambiente, pois neste caso é possível fazer a requisição a diferentes ambientes, como produção, homologação, desenvolvimento e local. Abaixo segue cada arquivo para os ambientes citados. 

[local.postman_environment.json](https://raw.githubusercontent.com/wiki/mateusmanuel/emsbuscatalog-2-postman/envs/local.postman_environment.json)

[desenvolvimento.postman_environment.json](https://raw.githubusercontent.com/wiki/mateusmanuel/emsbuscatalog-2-postman/envs/desenvolvimento.postman_environment.json)

[homologação.postman_environment.json](https://raw.githubusercontent.com/wiki/mateusmanuel/emsbuscatalog-2-postman/envs/homologação.postman_environment.json)

[produção.postman_environment.json](https://raw.githubusercontent.com/wiki/mateusmanuel/emsbuscatalog-2-postman/envs/produção.postman_environment.json)

A seguir é mostrado como é realizada a importação de um ambiente. Note que é importante que um ambiente esteja selecionado para que a variável esteja ativa.

[[https://raw.githubusercontent.com/wiki/mateusmanuel/emsbuscatalog-2-postman/images/envs.gif|alt=Adicionar Ambiente]]

Também é possível criar os ambientes e definir suas variáveis. É um processo bem simples e que sóo necessita ser realizado uma vez

## Autenticação

O *Postman* possui o recurso de as requisições herdarem da coleção a forma de autenticação. Por isso, é necessário a requisição do *token* somente para a coleção, como mostrado na imagem abaixo:

[[https://raw.githubusercontent.com/wiki/mateusmanuel/emsbuscatalog-2-postman/images/auth.gif|alt=Requisitar Token]]

Um lembrete importante é que o *token* tem uma expiração. Então sempre que ao realizar uma requisição a reposta for *access denied* é necessário realizar o processo novamente.