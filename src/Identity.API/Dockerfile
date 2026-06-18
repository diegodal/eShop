# syntax=docker/dockerfile:1
# =============================================================================
# Stage 1: Build
# =============================================================================
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS builder

# Install .NET 10 SDK and build tools
RUN dnf update -y && \
    dnf install -y dotnet-sdk-10.0 findutils tar gzip && \
    dnf clean all

WORKDIR /build

# Copy solution and central package management files
COPY eShop.slnx ./
COPY Directory.Build.props ./
COPY Directory.Packages.props ./
COPY global.json ./
COPY nuget.config* ./

# Copy all project files needed for restore
COPY src/Identity.API/Identity.API.csproj ./src/Identity.API/
COPY src/eShop.ServiceDefaults/eShop.ServiceDefaults.csproj ./src/eShop.ServiceDefaults/
COPY src/Shared/ ./src/Shared/

# Restore dependencies
RUN dotnet restore src/Identity.API/Identity.API.csproj

# Copy full source for Identity.API and its dependencies
COPY src/Identity.API/ ./src/Identity.API/
COPY src/eShop.ServiceDefaults/ ./src/eShop.ServiceDefaults/

# Install libman CLI tool and restore client-side libraries
RUN dotnet tool install -g Microsoft.Web.LibraryManager.Cli && \
    export PATH="$PATH:/root/.dotnet/tools" && \
    cd src/Identity.API && libman restore

# Publish the application
RUN dotnet publish src/Identity.API/Identity.API.csproj \
    -c Release \
    -o /app/publish \
    --no-restore

# =============================================================================
# Stage 2: Runtime
# =============================================================================
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS runtime

# Install ASP.NET Core 10 runtime and dependencies
RUN dnf update -y && \
    dnf install -y aspnetcore-runtime-10.0 \
        shadow-utils \
        findutils \
        tar \
        gzip && \
    dnf clean all

# Create non-root user
RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

# Copy published output
COPY --chown=appuser:appuser --from=builder /app/publish ./

# Expose HTTP port
EXPOSE 8080

USER appuser

ENTRYPOINT ["dotnet", "Identity.API.dll"]
