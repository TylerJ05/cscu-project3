# ---------- Stage 1: build & publish with the .NET SDK ----------
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Restore dependencies first (cached unless the .csproj changes)
COPY dotnet-api.csproj .
RUN dotnet restore

# Copy the rest of the source and publish a Release build
COPY . .
RUN dotnet publish -c Release -o /app/publish --no-restore

# ---------- Stage 2: run with the smaller ASP.NET runtime ----------
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app/publish .

EXPOSE 8080
ENTRYPOINT ["dotnet", "dotnet-api.dll"]
