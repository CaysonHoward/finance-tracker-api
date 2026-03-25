FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
USER $APP_UID
WORKDIR /app
EXPOSE 8080
EXPOSE 8081

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["finance-tracker-api/finance-tracker-api.csproj", "finance-tracker-api/"]
RUN dotnet restore "finance-tracker-api/finance-tracker-api.csproj"
COPY . .
WORKDIR "/src/finance-tracker-api"
RUN dotnet build "./finance-tracker-api.csproj" -c $BUILD_CONFIGURATION -o /app/build

FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "./finance-tracker-api.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "finance-tracker-api.dll"]
