# Stage 1: Build
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS builder

RUN dnf update -y && \
    dnf install -y findutils tar gzip libicu && \
    dnf clean all

# Install .NET 10 SDK via Microsoft install script
RUN curl -sSL https://dot.net/v1/dotnet-install.sh -o dotnet-install.sh && \
    chmod +x dotnet-install.sh && \
    ./dotnet-install.sh --channel 10.0 --install-dir /usr/local/dotnet && \
    rm dotnet-install.sh

ENV PATH="/usr/local/dotnet:$PATH"
ENV DOTNET_ROOT="/usr/local/dotnet"

WORKDIR /build

# Copy solution-level config files
COPY Directory.Build.props ./
COPY Directory.Build.targets ./
COPY Directory.Packages.props ./
COPY nuget.config ./
COPY global.json ./

# Copy project files for dependency restore
COPY src/EventBus/EventBus.csproj src/EventBus/
COPY src/EventBusRabbitMQ/EventBusRabbitMQ.csproj src/EventBusRabbitMQ/
COPY src/eShop.ServiceDefaults/eShop.ServiceDefaults.csproj src/eShop.ServiceDefaults/
COPY src/Shared/ActivityExtensions.cs src/Shared/
COPY src/OrderProcessor/OrderProcessor.csproj src/OrderProcessor/

# Restore dependencies
RUN dotnet restore src/OrderProcessor/OrderProcessor.csproj

# Copy source code
COPY src/EventBus/ src/EventBus/
COPY src/EventBusRabbitMQ/ src/EventBusRabbitMQ/
COPY src/eShop.ServiceDefaults/ src/eShop.ServiceDefaults/
COPY src/Shared/ src/Shared/
COPY src/OrderProcessor/ src/OrderProcessor/

# Build and publish
RUN dotnet publish src/OrderProcessor/OrderProcessor.csproj \
    -c Release \
    -o /app/publish \
    --no-restore

# Stage 2: Runtime
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS runtime

RUN dnf update -y && \
    dnf install -y findutils shadow-utils tar gzip libicu openssl-libs krb5-libs zlib && \
    dnf clean all

# Install .NET 10 ASP.NET Core runtime via Microsoft install script
RUN curl -sSL https://dot.net/v1/dotnet-install.sh -o dotnet-install.sh && \
    chmod +x dotnet-install.sh && \
    ./dotnet-install.sh --channel 10.0 --runtime aspnetcore --install-dir /usr/local/dotnet && \
    rm dotnet-install.sh

ENV PATH="/usr/local/dotnet:$PATH"
ENV DOTNET_ROOT="/usr/local/dotnet"

RUN dnf install -y shadow-utils && \
    groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

COPY --chown=appuser:appuser --from=builder /app/publish ./

USER appuser

ENTRYPOINT ["dotnet", "OrderProcessor.dll"]
