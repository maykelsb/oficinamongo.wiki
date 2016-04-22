colocar junto da instalação do MongoDB
# workdir
Para facilitar, vamos criar um diretório de trabalho chamado `oficinamongo^, esse será nosso diretório de trabalho e, sempre que estivermos falando do servidor de dados, utilizaremos esse como o diretório raiz. O servidor do mongo (mongod) sempre deverá ser invocado à partir deste diretório.

# datadir
Para iniciar o serviço do MongoDB, precisamos de um diretório de armazenamento de dados. Ele deve seguir a estrutura `data/db` e deve ser criado dentro do diretório `oficinamongo`.

PS: Criar arquivo de configuração para chamada o serviço, informando o workdir

# dsvuser
Depois de inicializar o mongod (executando o comando `mongod` à partir do workdir), abra um novo e execute o comando `mongo`para iniciar o console do MongoDB.
[[https://github.com/maykelsb/oficinamongo/blob/master/wiki/imagens/console.png|alt=console]]

Agora vamos criar um usuário para utilizarmos na nossa aplicação PHP. Os comandos são os seguintes:

`db.createUser({ user:"devuser", pwd:"devpass", roles: ["readWrite"] })`

Para uma descrição completa do `db.createUser()` veja a [documentação oficial](https://docs.mongodb.org/manual/reference/method/db.createUser/).

use blog;
db.createCollection('about');
db.about.save({info:'oficinamongodb'});




