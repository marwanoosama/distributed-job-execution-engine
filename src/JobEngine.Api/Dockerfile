FROM mcr.microsoft.com/dotnet/sdk:10.0-alpine AS build
WORKDIR /src

COPY global.json ./
COPY src/JobEngine.Domain/JobEngine.Domain.csproj src/JobEngine.Domain/
COPY src/JobEngine.Application/JobEngine.Application.csproj src/JobEngine.Application/
COPY src/JobEngine.Infrastructure/JobEngine.Infrastructure.csproj src/JobEngine.Infrastructure/
COPY src/JobEngine.SampleJobs/JobEngine.SampleJobs.csproj src/JobEngine.SampleJobs/
COPY src/JobEngine.Api/JobEngine.Api.csproj src/JobEngine.Api/
RUN dotnet restore src/JobEngine.Api/JobEngine.Api.csproj

COPY src/ src/
RUN dotnet publish src/JobEngine.Api/JobEngine.Api.csproj -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:10.0-alpine
WORKDIR /app
COPY --from=build /app/publish .
EXPOSE 8080
ENTRYPOINT ["dotnet", "JobEngine.Api.dll"]
