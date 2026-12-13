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

## Publicar como chart OCI no Zot

Via `spring-pipeline-lab/scripts/08-publish-charts.sh` (lint + package + push
para `oci://localhost:5000/charts` + leitura de volta com `helm show chart`;
Zot é HTTP puro, por isso `--plain-http`). Validado: `spring-app:0.2.0` e
`spring-router:0.2.0` publicados e deploy da green consumindo a ref OCI.

```sh
CHARTS_DIR=~/Documentos/spring-charts-lab bash scripts/08-publish-charts.sh
# deploy consumindo OCI:
HELM_CHART=oci://localhost:5000/charts/spring-app HELM_CHART_VERSION=0.2.0 bash scripts/05-deploy.sh
```

Os `.tgz` gerados estão no `.gitignore` — publicar é sempre explícito.

`spring-app` 0.2.0 adiciona `networkPolicy.enabled` (default off; ingress
same-namespace -> containerPort — o flannel padrão do k3s não impõe, é o
contrato p/ CNI com enforcement) e mantém `pdb.enabled` (default off no chart;
ligado nas values blue/green da app). Imagens podem ser assinadas com cosign
(no publish do CI, `sign_image=true` no reusable `build.yml`).
