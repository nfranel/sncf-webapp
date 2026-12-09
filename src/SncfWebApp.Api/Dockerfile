FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY global.json ./
COPY src/SncfWebApp.Domain/SncfWebApp.Domain.csproj                 src/SncfWebApp.Domain/
COPY src/SncfWebApp.Application/SncfWebApp.Application.csproj       src/SncfWebApp.Application/
COPY src/SncfWebApp.Infrastructure/SncfWebApp.Infrastructure.csproj src/SncfWebApp.Infrastructure/
COPY src/SncfWebApp.Api/SncfWebApp.Api.csproj                       src/SncfWebApp.Api/
RUN dotnet restore src/SncfWebApp.Api/SncfWebApp.Api.csproj
COPY src/ src/
RUN dotnet publish src/SncfWebApp.Api/SncfWebApp.Api.csproj -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "SncfWebApp.Api.dll"]