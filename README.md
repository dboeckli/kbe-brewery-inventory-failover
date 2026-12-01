# kbe-brewery-inventory-failover

[![Maven Build](https://github.com/dboeckli/kbe-brewery-inventory-failover/actions/workflows/maven-build.yml/badge.svg)](https://github.com/dboeckli/kbe-brewery-inventory-failover/actions/workflows/maven-build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_kbe-brewery-inventory-failover&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=dboeckli_kbe-brewery-inventory-failover)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_kbe-brewery-inventory-failover&metric=coverage)](https://sonarcloud.io/summary/new_code?id=dboeckli_kbe-brewery-inventory-failover)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_kbe-brewery-inventory-failover&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_kbe-brewery-inventory-failover)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_kbe-brewery-inventory-failover&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_kbe-brewery-inventory-failover)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_kbe-brewery-inventory-failover&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_kbe-brewery-inventory-failover)

Spring Boot 4 (4.1.1) / Spring Framework 6 reactive **WebFlux** failover service for the brewery
inventory microservices (KBE) on **Java 25**. It exposes a functional endpoint
(`/inventory-failover`, `RouterFunction`/`Handler`) that returns a static `BeerInventoryDto` list
(from `kbe-brewery-lib`) and is packaged as a Docker image and a Helm chart.

Original git repository: https://github.com/springframeworkguru/kbe-sb-microservices.git

## Architecture Overview

```mermaid
graph LR
    Beer["Beer Microservice :8080"]

    subgraph Failover ["kbe-brewery-inventory-failover :8083"]
        Route["RouterFunction\nGET /inventory-failover"]
        Handler["InventoryHandler"]
        DTO["static BeerInventoryDto\nquantityOnHand: 999"]
    end

    Beer -.->|"fallback on failure"| Route
    Route --> Handler
    Handler --> DTO
```

### Role of the services

**kbe-brewery-inventory-failover** (:8083) — a stateless dummy fallback for the beer inventory.
It is a reactive WebFlux service that exposes a single functional endpoint
`GET /inventory-failover` (`InventoryHandlerRouterFunction`). The `InventoryHandler` always returns
a hardcoded list with a single `BeerInventoryDto` (`quantityOnHand: 999`, no real beer reference).
It uses neither a database nor queues, so it is always available.

The beer microservice (`kbe-brewery-beer-micro-service`) only calls it when the primary inventory
service is unreachable (`BeerInventoryServiceImpl` catch block), so the order process stays
functional even when the real inventory is down.

## Build

```bash
./mvnw clean verify
```

- Runs unit (`*Test`) + IT (`*IT`) tests, Helm lint/template and format checks
  (spring-javaformat + spotless).
- `./mvnw clean install` additionally builds the Docker image and packages the Helm chart into
  `target/helm/repo/`. Skip the Docker build with `-Dskip.docker.build=true` /
  `-Dskip.start.stop.springboot=true`.
- Start locally: `./mvnw spring-boot:run` (app on `:8083`).

## Deployment with Helm

The chart is deployed into the namespace `kbe-brewery-inventory-failover` and exposed via
NodePort `30083`.

Build and package the chart:

```bash
./mvnw clean install -Dskip.start.stop.springboot=true -Dskip.docker.build=true
```

Go to the directory where the tgz file has been created:

```powershell
cd target/helm/repo
```

Unpack:

```powershell
$file = Get-ChildItem -Filter kbe-brewery-inventory-failover-chart-*.tgz | Select-Object -First 1
tar -xvf $file.Name
```

Install:

```powershell
$APPLICATION_NAME = Get-ChildItem -Directory | Where-Object { $_.LastWriteTime -ge $file.LastWriteTime } | Select-Object -ExpandProperty Name
helm upgrade --install $APPLICATION_NAME ./$APPLICATION_NAME --namespace kbe-brewery-inventory-failover --create-namespace --wait --timeout 8m --debug --render-subchart-notes
```

Show logs (replace `$POD` with the pods from the command below):

```powershell
kubectl get pods -l app.kubernetes.io/name=kbe-brewery-inventory-failover -n kbe-brewery-inventory-failover
kubectl logs $POD -n kbe-brewery-inventory-failover --all-containers
```

Test:

```powershell
helm test $APPLICATION_NAME --namespace kbe-brewery-inventory-failover --logs
```

Uninstall:

```powershell
helm uninstall $APPLICATION_NAME --namespace kbe-brewery-inventory-failover
```

Delete all:

```powershell
kubectl delete all --all -n kbe-brewery-inventory-failover
```

Create a busybox sidecar:

```powershell
kubectl run busybox-test --rm -it --image=busybox:1.37.0 --namespace=kbe-brewery-inventory-failover --command -- sh
```

Verify the actuator and the endpoint via NodePort `30083`:

```bash
curl http://localhost:30083/actuator/health
curl http://localhost:30083/inventory-failover
```

The IntelliJ run configurations in `.run/` (`deploy-k8s`, `test-k8s`, `uninstall-k8s`,
`clear-docker`) wrap the scripts in `.run/scripts/` for the same workflow.

## Sandbox (local dev environment)

The sandbox is provisioned by the opencode-sandbox-kit and runs as a Docker container. It mounts this
repo, starts opencode, and connects the IntelliJ MCP server. The app runs standalone (no upstream
services, no `compose.yaml`) on port 8083.

Allow the kit source (GitHub without cloning):

```powershell
sbx settings set kit.allowedSources --% "[\"docker.io/\",\"github.com/dboeckli/\",\"codeberg.org/dboeckli/\"]"
```

Start a new sandbox:

```powershell
sbx run docker.io/domboeckli/sbx-opencode:latest `
    --skills=off `
    --static-mcp idea,k8s,docker `
    . `
    "C:\development\maven-repo:ro"
```

## Contributing

Contributions to improve this template are welcome. Please follow the standard GitHub flow:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a new Pull Request

## Credits

Many thanks to **John Thompson** ([@springframeworkguru](https://github.com/springframeworkguru), [springframework.guru](https://springframework.guru))
for his excellent Spring Framework / Spring Boot courses on Udemy.
