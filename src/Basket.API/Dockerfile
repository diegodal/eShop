# Stage 1: Build
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS builder

# Install build tools and libicu (required by .NET)
RUN dnf update -y && \
    dnf install -y tar gzip findutils libicu && \
    dnf clean all

# Install .NET 10 SDK
RUN curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel 10.0 --install-dir /usr/share/dotnet && \
    ln -s /usr/share/dotnet/dotnet /usr/local/bin/dotnet

ENV DOTNET_ROOT=/usr/share/dotnet
ENV PATH="$PATH:/usr/share/dotnet"
ENV DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1
ENV DOTNET_NOLOGO=1
ENV NUGET_XMLDOC_MODE=skip

WORKDIR /build

# Copy global build configuration (required for ImplicitUsings, UseArtifactsOutput, etc.)
COPY Directory.Build.props ./
COPY Directory.Packages.props ./
COPY global.json ./

# Copy project files for restore
COPY src/Basket.API/Basket.API.csproj ./src/Basket.API/
COPY src/eShop.ServiceDefaults/eShop.ServiceDefaults.csproj ./src/eShop.ServiceDefaults/
COPY src/EventBusRabbitMQ/EventBusRabbitMQ.csproj ./src/EventBusRabbitMQ/
COPY src/EventBus/EventBus.csproj ./src/EventBus/

# Copy shared source needed at restore/build time
COPY src/Shared/ ./src/Shared/

# Restore dependencies
RUN dotnet restore src/Basket.API/Basket.API.csproj

# Copy remaining source
COPY src/Basket.API/ ./src/Basket.API/
COPY src/eShop.ServiceDefaults/ ./src/eShop.ServiceDefaults/
COPY src/EventBusRabbitMQ/ ./src/EventBusRabbitMQ/
COPY src/EventBus/ ./src/EventBus/

# Build and publish (UseArtifactsOutput is disabled for publish to use explicit -o path)
RUN dotnet publish src/Basket.API/Basket.API.csproj \
    -c Release \
    -o /app/publish \
    -p:UseArtifactsOutput=false

# Stage 2: Runtime
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS runtime

# Install runtime dependencies
RUN dnf update -y && \
    dnf install -y tar gzip findutils libicu shadow-utils && \
    dnf clean all

# Install .NET 10 ASP.NET Core runtime
RUN curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel 10.0 --runtime aspnetcore --install-dir /usr/share/dotnet && \
    ln -s /usr/share/dotnet/dotnet /usr/local/bin/dotnet

ENV DOTNET_ROOT=/usr/share/dotnet
ENV PATH="$PATH:/usr/share/dotnet"
ENV DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1
ENV DOTNET_NOLOGO=1
ENV ASPNETCORE_URLS=http://+:8080

# Create non-root user
RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

COPY --chown=appuser:appuser --from=builder /app/publish ./

USER appuser

EXPOSE 8080

ENTRYPOINT ["dotnet", "Basket.API.dll"]
