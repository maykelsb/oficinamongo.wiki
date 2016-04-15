colocar junto da instalação do MongoDB
# Workdir
Para facilitar, vamos criar um diretório de trabalho chamado `oficinamongo^, esse será nosso diretório de trabalho e, sempre que estivermos falando do servidor de dados, utilizaremos esse como o diretório raiz. O servidor do mongo (mongod) sempre deverá ser invocado à partir deste diretório.

# Datadir
Para iniciar o serviço do MongoDB, precisamos de um diretório de armazenamento de dados. Ele deve seguir a estrutura `data/db` e deve ser criado dentro do diretório `oficinamongo`.

PS: Criar arquivo de configuração para chamada o serviço, informando o workdir