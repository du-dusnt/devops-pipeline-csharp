# DevOps Pipeline C#

Projeto de estudo para praticar DevOps com uma aplicação em C#: testes automatizados, Docker e CI/CD com GitHub Actions.

## A aplicação
Programa de console em C# que diz se um número é **par** ou **ímpar**. A aplicação é simples de propósito: o foco do projeto é o pipeline ao redor dela.

## Como rodar
Requisitos: .NET 10 SDK.

```
dotnet run --project src/ParImpar
```

## Roadmap
- [x] Aplicação em C# (console)
- [X] Testes com xUnit
- [X] Dockerfile
- [X] Workflow no GitHub Actions (build + testes)
- [X] Publicação da imagem no GitHub Container Registry
- [X] Deploy em VM Linux
- [X] Monitoramento com Prometheus e Grafana

## Ambiente
Desenvolvido em uma VM Ubuntu 26.04 LTS (VirtualBox).

## Rodar a imagem publicada
```
docker run -it --rm ghcr.io/du-dusnt/devops-pipeline-csharp:latest

## Monitoramento
A API expõe métricas em `/metrics`. O Prometheus coleta e o Grafana exibe.

```
docker compose up -d
```
- API: http://localhost:8080
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (usuário e senha: `admin`)

![Painel do Grafana](docs/grafana.png)

## Rodar a imagem publicada
```
docker run --rm -p 8080:8080 ghcr.io/du-dusnt/devops-pipeline-csharp:latest
```
```
