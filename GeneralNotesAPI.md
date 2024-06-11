# API

Nesta seção, será o diretório da API da aplicação, que engloba todas as classes e funcionalidades relacionadas à exposição de endpoints RESTful e à comunicação entre o cliente e o servidor. A camada da API desempenha um papel central na interação do sistema com o mundo externo, fornecendo interfaces acessíveis e seguras para acesso aos recursos e funcionalidades do aplicativo.

### AuthenticatedUserAttribute

```csharp
using Microsoft.AspNetCore.Mvc;
using MyGeneralNotes.API.Filters;

namespace MyGeneralNotes.API.Attributes;

public class AuthenticatedUserAttribute : TypeFilterAttribute
{
    public AuthenticatedUserAttribute() : base(typeof(AuthenticatedUserFilter))
    {
    }
} 
```

Esta é uma classe que herda de `TypeFilterAttribute`, que é uma classe do ASP.NET Core. Ela é usada para aplicar o filtro `AuthenticatedUserFilter` a uma ação ou controlador. Quando essa classe é usada como um atributo, o filtro `AuthenticatedUserFilter` é aplicado.

---

### StringConverter

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;
using System.Text.RegularExpressions;

namespace MyGeneralNotes.API.Converters;

public partial class StringConverter : JsonConverter<string>
{
    public override string? Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
    {
        var value = reader.GetString()?.Trim();

        if (value is null)
            return null;

        return RemoveExtraWhiteSpaces().Replace(value, " "); ;
    }

    public override void Write(Utf8JsonWriter writer, string value, JsonSerializerOptions options) => writer.WriteStringValue(value);

    [GeneratedRegex(@"\s+")]
    private static partial Regex RemoveExtraWhiteSpaces();
}
```

Esta é uma classe que herda de `JsonConverter<string>`, que é uma classe do System.Text.Json. Ela define como as strings devem ser deserializadas e serializadas no formato JSON. O método `Read` é chamado para deserializar uma string do JSON. Ele lê a string do `Utf8JsonReader`, remove espaços em branco extras e retorna a string. O método `Write` é chamado para serializar uma string para o JSON. Ele escreve a string no `Utf8JsonWriter`. O método `RemoveExtraWhiteSpaces` é um método gerado que retorna uma expressão regular para corresponder a espaços em branco extras.

---

### AuthenticatedUserFilter

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.IdentityModel.Tokens;
using MyGeneralNotes.Communication.Responses;
using MyGeneralNotes.Domain.Extensions;
using MyGeneralNotes.Domain.Repositories.User;
using MyGeneralNotes.Domain.Security.Tokens;
using MyGeneralNotes.Exceptions;
using MyGeneralNotes.Exceptions.ExceptionsBase;
namespace MyGeneralNotes.API.Filters;

public class AuthenticatedUserFilter(IAccessTokenValidator accessTokenValidator, IUserReadOnlyRepository repository) : IAsyncAuthorizationFilter
{
    private readonly IAccessTokenValidator _accessTokenValidator = accessTokenValidator;
    private readonly IUserReadOnlyRepository _repository = repository;

    public async Task OnAuthorizationAsync(AuthorizationFilterContext context)
    {
        try
        {
            var token = TokenOnRequest(context);

            var userIdentifier = _accessTokenValidator.ValidateAndGetUserIdentifier(token);
            var exist = await _repository.ExistActiveUserWitchIdentifier(userIdentifier);

            if (exist.IsFalse())
            {
                throw new MyGeneralNotesExceptions(MessagesException.USER_WITHOUT_PERMISSION);
            }
        }
        catch (SecurityTokenExpiredException)
        {
            context.Result = new UnauthorizedObjectResult(new ResponseError("TokenIsExpired")
            {
                TokenIsExpired = true,
            });
        }
        catch (MyGeneralNotesExceptions ex)
        {
            context.Result = new UnauthorizedObjectResult(new ResponseError(ex.Message));
        }
        catch
        {
            context.Result = new UnauthorizedObjectResult(new ResponseError(MessagesException.USER_WITHOUT_PERMISSION));
        }
    }

    private static string TokenOnRequest(AuthorizationFilterContext context)
    {
        var auth = context.HttpContext.Request.Headers.Authorization.ToString();
        if (string.IsNullOrEmpty(auth))
        {
            throw new MyGeneralNotesExceptions(MessagesException.NO_TOKEN);
        }
        return auth["Bearer ".Length..].Trim();
    }
}
```

Esta é uma classe que implementa a interface `IAsyncAuthorizationFilter` do ASP.NET Core. Ela é usada para adicionar lógica de autorização personalizada aos controladores ou ações. Aqui estão os passos principais que ela executa: Obtém o token de autorização do cabeçalho da solicitação. Valida o token e obtém o identificador do usuário usando o `IAccessTokenValidator`. Verifica se o usuário existe e está ativo usando o `IUserReadOnlyRepository`. Se o token estiver expirado, se o usuário não existir ou se ocorrer algum outro erro, ela define o resultado da ação para um objeto de resultado não autorizado.

---

### ExceptionFilters

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using MyGeneralNotes.Communication.Responses;
using MyGeneralNotes.Exceptions;
using MyGeneralNotes.Exceptions.ExceptionsBase;
using System.Net;

namespace MyGeneralNotes.API.Filters;

public class ExceptionFilters : IExceptionFilter
{
    public void OnException(ExceptionContext context)
    {
        if (context.Exception is MyGeneralNotesExceptions)
            HandleProjectException(context);
        else
        {
            ThrowUnknowException(context);
        }
    }

    private static void HandleProjectException(ExceptionContext context)
    {
        if (context.Exception is InvalidLoginException)
        {
            context.HttpContext.Response.StatusCode = (int)HttpStatusCode.Unauthorized;
            context.Result = new UnauthorizedObjectResult(new ResponseError(context.Exception.Message));
        }
        else if (context.Exception is ErrorOnValidationException)
        {
            var exception = context.Exception as ErrorOnValidationException;
            context.HttpContext.Response.StatusCode = (int)HttpStatusCode.BadRequest;
            context.Result = new BadRequestObjectResult(new ResponseError(exception!.ErrorsMessages));
        }
    }

    private static void ThrowUnknowException(ExceptionContext context)
    {
        if (context.Exception is ErrorOnValidationException)
        {
            context.HttpContext.Response.StatusCode = (int)HttpStatusCode.InternalServerError;
            context.Result = new BadRequestObjectResult(new ResponseError(MessagesException.UNKNOWN_ERROR));
        }
    }
}
```

Esta é uma classe que implementa a interface `IExceptionFilter` do ASP.NET Core. Ela é usada para adicionar lógica de tratamento de exceção personalizada aos controladores ou ações. Aqui estão os passos principais que ela executa: Verifica se a exceção é uma `MyGeneralNotesExceptions`. Se for uma `InvalidLoginException` ou `ErrorOnValidationException`, ela define o código de status da resposta e o resultado da ação para um objeto de resultado não autorizado ou de solicitação incorreta, respectivamente. Se a exceção não for uma `MyGeneralNotesExceptions`, ela define o código de status da resposta e o resultado da ação para um objeto de resultado de solicitação incorreta.

---

### CultureMiddleware

```csharp
using MyGeneralNotes.Domain.Extensions;
using System.Globalization;

namespace MyGeneralNotes.API.Middleware;

public class CultureMiddleware(RequestDelegate nextRequest)
{
    private readonly RequestDelegate _nextRequest = nextRequest;

    public async Task Invoke(HttpContext context)
    {
        var supportedLeng = CultureInfo.GetCultures(CultureTypes.AllCultures).ToList();

        var requestedCulture = context.Request.Headers.AcceptLanguage.FirstOrDefault();

        var cultureInfo = new CultureInfo("en");

        if (requestedCulture.NotEmpty()
            && supportedLeng.Exists(c => c.Name.Equals(requestedCulture)))
        {
            cultureInfo = new CultureInfo(requestedCulture);
        }

        CultureInfo.CurrentCulture = cultureInfo;
        CultureInfo.CurrentUICulture = cultureInfo;

        await _nextRequest(context);
    }
}
```

Esta é uma classe de middleware personalizada que configura a cultura atual do thread com base no cabeçalho Accept-Language da solicitação HTTP. Aqui estão os passos principais que ela executa: Obtém a lista de todas as culturas suportadas. Obtém a cultura solicitada do cabeçalho Accept-Language. Se a cultura solicitada estiver vazia ou não for suportada, ela usa a cultura padrão “en” (inglês). Caso contrário, ela usa a cultura solicitada. Define a cultura atual e a cultura da interface do usuário atual para a cultura selecionada. Chama o próximo middleware na cadeia.

---

### HttpContextTokenValue

```csharp
using MyGeneralNotes.Domain.Security.Tokens;

namespace MyGeneralNotes.API.Token;

public class HttpContextTokenValue : ITokenProvider
{
    private readonly IHttpContextAccessor _contextAccessor;

    public HttpContextTokenValue(IHttpContextAccessor contextAccessor)
    {
        _contextAccessor = contextAccessor;
    }

    public string Value()
    {
        var auth = _contextAccessor.HttpContext!.Request.Headers.Authorization.ToString();

        return auth["Bearer ".Length..].Trim();
    }
}
```

Esta é uma classe que implementa a interface `ITokenProvider`. Ela obtém o token de autorização do cabeçalho da solicitação HTTP. Aqui estão os passos principais que ela executa: Obtém o cabeçalho de autorização da solicitação HTTP. Remove o prefixo "Bearer " e espaços em branco extras do token. Retorna o token.

---

### Program

```csharp
using Microsoft.OpenApi.Models;
using MyGeneralNotes.API.Converters;
using MyGeneralNotes.API.Filters;
using MyGeneralNotes.API.Middleware;
using MyGeneralNotes.API.Token;
using MyGeneralNotes.Application;
using MyGeneralNotes.Domain.Security.Tokens;
using MyGeneralNotes.Infrastructure;
using MyGeneralNotes.Infrastructure.Extensions;
using MyGeneralNotes.Infrastructure.Migrations;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddCors();

// Add services to the container.
builder.Services.AddControllers().AddJsonOptions(opt => opt.JsonSerializerOptions.Converters.Add(new StringConverter()));
// Learn more about configuring Swagger/OpenAPI at https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(opt =>
{
    opt.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Description = @"JWT Authorization header using Bearer scheme.
                      Enter 'Bearer' [space] and then your token in the text input below.
                      Example: 'Bearer 1123qweqwe'",
        Name = "Authorization",
        In = ParameterLocation.Header,
        Type = SecuritySchemeType.ApiKey,
        Scheme = "Bearer"
    });
    opt.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "Bearer"
                },
                Scheme = "oauth2",
                Name = "Bearer",
                In = ParameterLocation.Header
            },
            new List<string>()
        }
    });
});
builder.Services.AddMvc(options => options.Filters.Add(typeof(ExceptionFilters)));

builder.Services.AddApplication();
builder.Services.AddInfrastructure(builder.Configuration);
builder.Services.AddScoped<ITokenProvider, HttpContextTokenValue>();

builder.Services.AddRouting(opt => opt.LowercaseUrls = true);
builder.Services.AddHttpContextAccessor();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseMiddleware<CultureMiddleware>();

app.UseCors(c => c.AllowAnyHeader().AllowAnyOrigin().AllowAnyMethod());

app.UseHttpsRedirection();

app.UseAuthorization();

app.MapControllers();

MigrateDatabase();

app.Run();

void MigrateDatabase()
{
    var connectionString = builder.Configuration.ConnectionString();
    var serviceScope = app.Services.GetRequiredService<IServiceScopeFactory>().CreateScope();
    DatabaseMigration.Migrate(connectionString, serviceScope.ServiceProvider);
}
```

Este é um exemplo de um arquivo `Program.cs` em um projeto ASP.NET Core. Ele configura e inicia o aplicativo web. Cada parte desse arquivo é explicada em detalhes, incluindo os serviços adicionados, configurações do Swagger, configuração do middleware e migrações de banco de dados.


## Encerramento do Diretório da API

Nesta seção, apresentamos em detalhes o diretório da API da aplicação, abrangendo todas as classes e funcionalidades relacionadas à exposição de endpoints RESTful e à comunicação entre o cliente e o servidor. A camada da API desempenha um papel central na interação do sistema com o mundo externo, fornecendo interfaces acessíveis e seguras para acesso aos recursos e funcionalidades do aplicativo.

As classes e funcionalidades discutidas nesta seção são essenciais para o funcionamento adequado da API, garantindo segurança, controle de acesso e manipulação adequada de exceções e solicitações.