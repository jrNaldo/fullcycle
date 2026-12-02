# Full Cycle Rocks!!

Desafio proposto pela Full Cycle: desenvolver uma aplicação em Go e criar uma imagem Docker extremamente otimizada, com menos de 2 MB.

## Tecnologias utilizadas

- Go (Golang)
- Docker
- Docker Multi-stage Build
- Scratch

## Otimização da imagem

Foi utilizado Multi-stage Build para separar o ambiente de compilação do ambiente de execução.

A imagem final utiliza `scratch`, contendo somente o executável compilado da aplicação.

**Tamanho final da imagem: 1,44 MB.**

## Docker Hub

Imagem pública disponível em:

https://hub.docker.com/r/naldomelo/fullcycle

## Como executar

Para baixar e executar a aplicação:

```bash
docker run --rm naldomelo/fullcycle
```

## Resultado esperado

```text
Full Cycle Rocks!!
```
