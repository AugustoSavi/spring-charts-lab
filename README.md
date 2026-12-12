# Charts Helm

Repositório próprio (`spring-charts-lab`,
https://github.com/AugustoSavi/spring-charts-lab) com dois charts independentes entre si,
mantidos juntos porque o segundo só faz sentido com o primeiro:

- [`spring-app/`](spring-app/): chart genérico para aplicações Spring Boot.
- [`spring-router/`](spring-router/): Service estável para blue/green.

O `spring-app` pode ser usado sozinho (standalone); o `spring-router` só é
necessário quando há duas trilhas (`blue`/`green`) com o Service de cada
trilha desligado.

## Consumo

Repositórios de aplicação consomem estes charts por checkout do workflow
(variáveis `CHART_REPO`/`CHART_REF`/`CHART_APP_PATH`/`CHART_ROUTER_PATH` do
repo app) ou por clone local. Outra máquina também pode instalar direto:

```sh
helm upgrade --install minha-app ./spring-app -n apps --create-namespace \
  --set image.repository=localhost:5000/minha-app --set image.tag=<sha>
```

## Validação rápida

```sh
helm lint spring-app spring-router

helm template app spring-app -f spring-app/ci/standalone-values.yaml
helm template spring-app-blue spring-app -f spring-app/ci/blue-values.yaml --set image.tag=test
helm template spring-app-green spring-app -f spring-app/ci/green-values.yaml --set image.tag=test
helm template spring-router spring-router -f spring-router/ci/values.yaml
```

## Publicar como chart OCI no Zot (opcional)

```sh
helm package spring-app spring-router
helm push spring-app-0.1.0.tgz oci://localhost:5000/charts --plain-http
helm push spring-router-0.1.0.tgz oci://localhost:5000/charts --plain-http
```

Os `.tgz` gerados estão no `.gitignore` — publicar é sempre explícito.
