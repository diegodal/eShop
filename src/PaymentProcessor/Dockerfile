# Stage 1: Build
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS builder

RUN dnf update -y && \
    dnf install -y dotnet-sdk-10.0 findutils tar gzip && \
    dnf clean all

WORKDIR /build

# Copy solution and central package management files
COPY eShop.slnx ./
COPY Directory.Build.props ./
COPY Directory.Packages.props ./
COPY global.json ./

# Copy shared/dependency projects
COPY src/Shared/ src/Shared/
COPY src/eShop.ServiceDefaults/ src/eShop.ServiceDefaults/
COPY src/EventBus/ src/EventBus/
COPY src/EventBusRabbitMQ/ src/EventBusRabbitMQ/

# Copy the PaymentProcessor project
COPY src/PaymentProcessor/ src/PaymentProcessor/

# Restore dependencies
RUN dotnet restore src/PaymentProcessor/PaymentProcessor.csproj

# Publish the application
RUN dotnet publish src/PaymentProcessor/PaymentProcessor.csproj \
    -c Release \
    -o /app/publish \
    --no-restore

# Stage 2: Runtime
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS runtime

RUN dnf update -y && \
    dnf install -y aspnetcore-runtime-10.0 findutils shadow-utils && \
    dnf clean all

# Create non-root user
RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

COPY --chown=appuser:appuser --from=builder /app/publish ./

USER appuser

EXPOSE 8080

ENTRYPOINT ["dotnet", "PaymentProcessor.dll"]
