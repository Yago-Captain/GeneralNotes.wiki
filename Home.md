
# 5. Estrutura do Projeto

Primeiramente, devo apresentar a estrutura principal das bibliotecas de classes, diretórios e arquivos da nossa aplicação. Aqui está uma imagem que representa todas elas:

**Figura 2 - Estrutura dos diretórios do projeto**

*Fonte: Autoria própria*

- **src**: Este diretório contém o código-fonte do projeto, bibliotecas de classes, diretórios, etc.
- **back**: Este diretório contém o backend da aplicação. Ele contém vários subdiretórios, que são:

## 5.1. MyGeneralNotes.Domain

Esta biblioteca de classes contém as entidades e enums do seu domínio, bem como interfaces que definem contratos para a lógica do usuário, rotinas de exercícios e questões de segurança. Ela também contém classes de extensão que fornecem funcionalidades adicionais que são usadas em todo o domínio.

### 5.1.1. Entidades e Enums

As entidades e enums trabalham juntos para modelar o domínio do problema. As entidades capturam os objetos principais que o aplicativo precisa gerenciar, enquanto os enums ajudam a restringir os valores que certos atributos das entidades podem ter, tornando o código mais seguro e fácil de manter. Para criar o banco de dados e as tabelas da aplicação, está sendo utilizada uma abordagem code-first, ou seja, o banco de dados e todas as tabelas serão criadas a partir das entidades da aplicação por meio do ORM EntityFrameworkCore.

Logo abaixo, estarão todas as entidades de domínio e enums da aplicação:

### EntityBase
```csharp
namespace MyGeneralNotes.Domain.Entities; 

public class EntityBase 
{ 
    public long Id { get; set; } 
    public bool Active { get; set; } = true; 
    public DateTime CreatedOn { get; set; } = DateTime.UtcNow; 
}
```
Esta é a classe base para todas as suas entidades. Ela contém propriedades que são comuns a todas as entidades no seu domínio.
- **Id**: É a chave primária, um identificador único para cada instância de uma entidade.
- **Active**: É um booleano que indica se a entidade está ativa ou não.
- **CreatedOn**: É a data e hora em que a entidade foi criada.

### User
```csharp
namespace MyGeneralNotes.Domain.Entities; 

public class User : EntityBase 
{ 
    public string Name { get; set; } = string.Empty;     
    public string Email { get; set; } = string.Empty;     
    public string Password { get; set; } = string.Empty;     
    public Guid UserIdentifier { get; set; } 
}
```
Esta classe representa um usuário no seu sistema. Ela herda de EntityBase, então também tem um Id, Active e CreatedOn. Além disso, ela tem propriedades específicas dos usuários, como:
- **Name**: O nome do usuário.
- **Email**: O endereço de email do usuário.
- **Password**: A senha do usuário.
- **UserIdentifier**: Um identificador único para o usuário.

### Routine
```csharp
namespace MyGeneralNotes.Domain.Entities; 

public class Routine : EntityBase 
{ 
    public string Name { get; set; } = string.Empty;     
    public DayOfWeek DayOfWeek { get; set; } 
    public List<Exercise> Exercises { get; set; } = new List<Exercise>();     
    public long UserId { get; set; } 
}
```
Esta classe representa uma rotina de exercícios. Ela está associada a um User através da propriedade UserId. Uma rotina tem um Name, um DayOfWeek e uma lista de Exercises.
- **Name**: O nome da rotina.
- **DayOfWeek**: O dia da semana em que a rotina deve ser realizada.
- **Exercises**: Uma lista de exercícios que fazem parte da rotina.
- **UserId**: A chave estrangeira que liga a rotina a um usuário.

### Exercise
```csharp
using MyGeneralNotes.Domain.Enum; 

namespace MyGeneralNotes.Domain.Entities; 

public class Exercise : EntityBase 
{ 
    public string Name { get; set; } = string.Empty;     
    public ExerciseLocation Location { get; set; }     
    public double Charge { get; set; }      
    public int Repetitions { get; set; }      
    public int RestTime { get; set; }      
    public string Equipment { get; set; } = string.Empty;     
    public string Details { get; set; } = string.Empty;     
    public long RoutineId { get; set; } 
}
```
Esta classe representa um exercício individual em uma rotina. Ela está associada a uma Routine através da propriedade RoutineId. Um exercício tem várias propriedades, como:
- **Name**: O nome do exercício.
- **Location**: A localização do exercício (Ginásio ou Casa).
- **Charge**: A carga do exercício em quilogramas.
- **Repetitions**: O número total de repetições do exercício.
- **RestTime**: O tempo de descanso entre as séries do exercício.
- **Equipment**: O equipamento necessário para o exercício.
- **Details**: Detalhes adicionais sobre o exercício.
- **RoutineId**: A chave estrangeira que liga o exercício a uma rotina.

### DayOfWeek
```csharp
namespace MyGeneralNotes.Domain.Enum; 

public enum DayOfWeek 
{ 
    Sunday = 1, 
    Monday = 2,     
    Tuesday = 3, 
    Wednesday = 4, 
    Thursday = 5, 
    Friday = 6, 
    Saturday = 7 
}
```
Este é um enum que representa os dias da semana. Ele é usado na classe Routine para indicar em que dia da semana a rotina deve ser realizada.

### ExerciseLocation
```csharp
namespace MyGeneralNotes.Domain.Enum; 

public enum ExerciseLocation 
{ 
    Gym = 1, 
    Home = 2, 
}
```
Este é um enum que representa a localização de um exercício. Ele é usado na classe Exercise para indicar onde o exercício deve ser realizado.

## Relações entre as Classes
- Um **User** pode ter várias **Routines**.
- Uma **Routine** pertence a um **User**.
- Uma **Routine** pode ter vários **Exercises**.
- Um **Exercise** pertence a uma **Routine**.
```

```markdown
## 5.1.2. Interfaces

### IUserReadOnlyRepository
```csharp
namespace MyGeneralNotes.Domain.Repositories.User;

public interface IUserReadOnlyRepository 
{ 
    public Task<bool> ExistActiveUserWithEmail(string email);     
    public Task<Entities.User?> GetUserByEmailAndPassword(string email, string password); 
    public Task<bool> ExistActiveUserWithIdentifier(Guid userIdentifier); 
    public Task<Entities.User> GetByUserIdentifier(Guid userIdentifier); 
}
```
Esta interface é usada para operações de leitura em um usuário. Ela contém os seguintes métodos:
- **ExistActiveUserWithEmail(string email)**: Este método verifica se existe um usuário ativo com o e-mail fornecido.
- **GetUserByEmailAndPassword(string email, string password)**: Este método retorna um usuário baseado no e-mail e senha fornecidos.
- **ExistActiveUserWithIdentifier(Guid userIdentifier)**: Este método verifica se existe um usuário ativo com o identificador de usuário fornecido.
- **GetByUserIdentifier(Guid userIdentifier)**: Este método retorna um usuário baseado no identificador de usuário fornecido.

### IUserUpdateOnlyRepository
```csharp
namespace MyGeneralNotes.Domain.Repositories.User;

public interface IUserUpdateOnlyRepository 
{ 
    public Task<Entities.User> GetById(long id);     
    public void Update(Entities.User user); 
}
```
Esta interface é usada para operações de atualização em um usuário. Ela contém os seguintes métodos:
- **GetById(long id)**: Este método retorna um usuário baseado no ID fornecido.
- **Update(Entities.User user)**: Este método atualiza um usuário existente.

### IUserWriteOnlyRepository
```csharp
namespace MyGeneralNotes.Domain.Repositories.User;

public interface IUserWriteOnlyRepository 
{ 
    public Task Add(Entities.User user); 
}
```
Esta interface é usada para operações de gravação em um usuário. Ela contém o seguinte método:
- **Add(Entities.User user)**: Este método adiciona um novo usuário.

### IRoutineReadOnlyRepository
```csharp
namespace MyGeneralNotes.Domain.Repositories.Routine;

public interface IRoutineReadOnlyRepository 
{ 
    Task<IList<Entities.Routine>> GetAllUserRoutines(long userId); 
    Task<Entities.Routine?> GetRoutine(long routineId); 
}
```
Esta interface é usada para operações de leitura em uma rotina. Ela contém os seguintes métodos:
- **GetAllUserRoutines(long userId)**: Este método retorna todas as rotinas de um usuário baseado no ID do usuário fornecido.
- **GetRoutine(long routineId)**: Este método retorna uma rotina baseada no ID da rotina fornecida.

### IRoutineUpdateOnlyRepository
```csharp
namespace MyGeneralNotes.Domain.Repositories.Routine;

public interface IRoutineUpdateOnlyRepository 
{ 
    Task<Entities.Routine?> GetById(long routineId);     
    void Update(Entities.Routine routine); 
}
```
Esta interface é usada para operações de atualização em uma rotina. Ela contém os seguintes métodos:
- **GetById(long routineId)**: Este método retorna uma rotina baseada no ID da rotina fornecida.
- **Update(Entities.Routine routine)**: Este método atualiza uma rotina existente.

### IRoutineWriteOnlyRepository
```csharp
namespace MyGeneralNotes.Domain.Repositories.Routine;

public interface IRoutineWriteOnlyRepository 
{ 
    Task Register(Entities.Routine routine); 
    Task Delete(long routineId); 
}
```
Esta interface é usada para operações de gravação em uma rotina. Ela contém os seguintes métodos:
- **Register(Entities.Routine routine)**: Este método registra uma nova rotina.
- **Delete(long routineId)**: Este método deleta uma rotina baseada no ID da rotina fornecida.

### IPasswordEncrypter
```csharp
namespace MyGeneralNotes.Domain.Security.Cryptography;

public interface IPasswordEncrypter 
{ 
    public string Encrypt(string password); 
}
```
Esta interface é usada para operações de criptografia de senha. Ela contém o seguinte método:
- **Encrypt(string password)**: Este método criptografa uma senha fornecida e retorna a senha criptografada.

### IAccessTokenGenerator
```csharp
namespace MyGeneralNotes.Domain.Security.Tokens;

public interface IAccessTokenGenerator 
{ 
    public string Generate(Guid userIdentifier); 
}
```
Esta interface é usada para gerar tokens de acesso. Ela contém o seguinte método:
- **Generate(Guid userIdentifier)**: Este método gera um token de acesso para um identificador de usuário fornecido e retorna o token de acesso.

### IAccessTokenValidator
```csharp
namespace MyGeneralNotes.Domain.Security.Tokens;

public interface IAccessTokenValidator 
{ 
    public Guid ValidateAndGetUserIdentifier(string token); 
}
```
Esta interface é usada para validar tokens de acesso. Ela contém o seguinte método:
- **ValidateAndGetUserIdentifier(string token)**: Este método valida um token de acesso fornecido e retorna o identificador do usuário associado a esse token.

### ITokenProvider
```csharp
namespace MyGeneralNotes.Domain.Security.Tokens;

public interface ITokenProvider 
{ 
    public string Value(); 
}
```
Esta interface é usada para fornecer tokens de acesso. Ela contém o seguinte método:
- **Value()**: Este método retorna o valor do token de acesso atual.

### ILoggedUser
```csharp
using MyGeneralNotes.Domain.Entities;

namespace MyGeneralNotes.Domain.Services.LoggedUser;

public interface ILoggedUser 
{ 
    public Task<User> User(); 
}
```
Esta interface é usada para operações relacionadas ao usuário logado. Ela contém o seguinte método:
- **User()**: Este método retorna um objeto User que representa o usuário atualmente logado. Ele permite recuperar as informações do usuário que está atualmente autenticado no sistema.
```
```