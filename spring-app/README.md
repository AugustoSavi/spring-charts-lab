# spring-app

Chart Helm genérico para aplicações Spring Boot. Funciona para qualquer
aplicação que exponha um endpoint HTTP de health check (o default é `/ping`).

## Recursos

- Deployment com strategy configurável e `revisionHistoryLimit`.
- Service `ClusterIP`/`NodePort`/`LoadBalancer` (opcional).
- ServiceAccount com `automount` configurável.
- ConfigMap e Secret opcionais (ou referência a objetos existentes).
- `env` e `envFrom` livres.
- Startup/readiness/liveness probes configuráveis.
- Requests/limits e `JAVA_OPTS` com default enxuto para o A50.
- `readOnlyRootFilesystem` com `emptyDir` em `/tmp`.
- `podSecurityContext`/`securityContext` restritivos.
- HPA e PDB opcionais.
- `helm test` com `busybox` batendo no Service.
- Label `track` para blue/green.

## Uso standalone

```sh
# a partir da raiz do repo spring-charts-lab; Helm 4 usa --rollback-on-failure
# (Helm 3: --atomic). O script 05-deploy.sh do repo pipeline detecta a versão.
helm upgrade --install meu-app ./spring-app \
  --namespace apps --create-namespace \
  --set image.repository=localhost:5000/meu-app \
  --set image.tag=<sha> \
  --values meu-app/values.yaml \
  --wait --rollback-on-failure

helm test meu-app -n apps
```

## Blue/Green

O chart não cria duas versões sozinho. O padrão é instalar duas releases com o
mesmo `app.kubernetes.io/name` e `track` diferentes, desligando o Service de
cada trilha. O chart `spring-router` cria o Service estável.

```sh
# trilha blue
helm upgrade --install spring-app-blue ./spring-app -n apps \
  --set image.repository=localhost:5000/spring-app \
  --set image.tag=<sha-blue> \
  --set track=blue --set service.enabled=false \
  --wait --rollback-on-failure

# trilha green
helm upgrade --install spring-app-green ./spring-app -n apps \
  --set image.repository=localhost:5000/spring-app \
  --set image.tag=<sha-green> \
  --set track=green --set service.enabled=false \
  --wait --rollback-on-failure

# tráfego estável (router é o chart irmão, neste mesmo repo)
helm upgrade --install spring-router ./spring-router -n apps \
  --set appName=spring-app --set activeTrack=green \
  --wait --rollback-on-failure
```

O `track` faz parte do selector do Deployment/Service. Trocar o `track` de uma
release existente exige reinstalação; para promover, troque o `activeTrack` do
router.

## Valores principais

| Chave | Default | Observação |
| --- | --- | --- |
| `image.repository` | `localhost:5000/spring-app` | registry/imagem. |
| `image.tag` | `.Chart.AppVersion` | prefira SHA imutável. |
| `image.digest` | `""` | vence o `tag` quando definido. |
| `service.enabled` | `true` | desligue em blue/green. |
| `track` | `""` | `blue`/`green` para blue/green. |
| `containerPort` | `8080` | porta do container. |
| `probes.*.httpGet.path` | `/ping` | health check. |
| `resources.requests` | `100m/192Mi` | ajuste ao A50. |
| `resources.limits` | `1000m/512Mi` | ajuste ao A50. |
| `probes.startup` | 60 x 5s | cold start do Spring no A50. |
| `tmpDir.enabled` | `true` | `emptyDir` em `/tmp`. |
| `tests.enabled` | `true` | `helm test`. |

O schema em `values.schema.json` rejeita chaves desconhecidas e valores
inválidos (`helm lint`/`helm template` falham cedo).

## Validação

```sh
helm lint .
helm template app . -f ci/standalone-values.yaml
helm template spring-app-blue . -f ci/blue-values.yaml --set image.tag=test
helm template spring-app-green . -f ci/green-values.yaml --set image.tag=test
```
