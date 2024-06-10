## Infraestrutura

Nesta seção, exploraremos o diretório de Infraestrutura da nossa aplicação. Aqui estão todas as implementações das interfaces definidas no domínio, bem como a camada de acesso a dados da aplicação. A infraestrutura é responsável por fornecer suporte técnico para a execução da lógica de negócios da aplicação, incluindo acesso a bancos de dados, serviços externos e outros recursos.

### Implementações das Interfaces do Domínio

As interfaces definidas no diretório de Domínio são implementadas na camada de Infraestrutura. Cada interface define um contrato que especifica as operações que devem ser realizadas, enquanto as implementações fornecem a lógica concreta para executar essas operações.

Por exemplo, as interfaces `IUserReadOnlyRepository`, `IRoutineWriteOnlyRepository`, entre outras, têm suas implementações correspondentes neste diretório. Essas implementações interagem diretamente com o banco de dados ou outros sistemas externos para realizar as operações necessárias.

### Camada de Acesso a Dados

A camada de Infraestrutura inclui também os componentes responsáveis pelo acesso a dados da aplicação. Isso inclui classes de contexto de banco de dados, repositórios migrations, serviços de persistência, entre outros.

Esses componentes são essenciais para garantir que os dados sejam armazenados e recuperados de maneira eficiente e segura. Eles são projetados para encapsular a complexidade do acesso a dados e fornecer uma interface limpa para a camada de negócios da aplicação.

Exploraremos em detalhes as diferentes partes da infraestrutura da nossa aplicação, incluindo como elas se integram com o restante do sistema e como são utilizadas para garantir o funcionamento adequado da aplicação.
