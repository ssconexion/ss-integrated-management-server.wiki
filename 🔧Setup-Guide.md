# Prerequisites

- **.NET 9.0 SDK** (or later)
    
- **PostgreSQL** Server (v13+) (I used v18)
    
- Valid `.env` configuration (Refer to `.env.example`).

- Valid database schema (empty .sql file ready for deployment [here](https://gist.github.com/Angarn/ddd9cf693aaeeb9407cc46b750fce3e5))

# How to actually get it running

## For release

- `dotnet restore`

- `dotnet publish -c Release -o out --no-restore`

- `dotnet ss.Integrated.Management.Server.dll`

## For development

- Open the `.sln` file with your IDE of prefere (it should do the rest for you)

- In order to not have to deal with databases, add features and write tests for them

## Dockerfile?

- This is the dockerfile included in the repo if for whatever reason you need it
```Dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS builder

WORKDIR /app

COPY ./ss-integrated-management-server/ss.Integrated.Management.Server/*.csproj ./
RUN dotnet restore

COPY ./ss-integrated-management-server/ss.Integrated.Management.Server/ ./
RUN dotnet publish -c Release -o out --no-restore

FROM mcr.microsoft.com/dotnet/runtime:9.0 AS runtime
WORKDIR /app

RUN apt-get update && apt-get install -y libgssapi-krb5-2 && rm -rf /var/lib/apt/lists/*

COPY --from=builder /app/out .

ENTRYPOINT ["dotnet", "ss.Integrated.Management.Server.dll"]
```

# How to use?

Head over to commands for a list