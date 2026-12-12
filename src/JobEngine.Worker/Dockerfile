FROM mcr.microsoft.com/dotnet/sdk:10.0-alpine AS build
WORKDIR /src

COPY global.json ./
COPY src/JobEngine.Domain/JobEngine.Domain.csproj src/JobEngine.Domain/
COPY src/JobEngine.Application/JobEngine.Application.csproj src/JobEngine.Application/
COPY src/JobEngine.Infrastructure/JobEngine.Infrastructure.csproj src/JobEngine.Infrastructure/
COPY src/JobEngine.SampleJobs/JobEngine.SampleJobs.csproj src/JobEngine.SampleJobs/
COPY src/JobEngine.Worker/JobEngine.Worker.csproj src/JobEngine.Worker/
RUN dotnet restore src/JobEngine.Worker/JobEngine.Worker.csproj

COPY src/ src/
RUN dotnet publish src/JobEngine.Worker/JobEngine.Worker.csproj -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/runtime:10.0-alpine
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "JobEngine.Worker.dll"]
