# spring-router

Service estável para blue/green. Ele seleciona pods pelo
`app.kubernetes.io/name` da aplicação e pelo label `track`, ambos definidos nos
values do chart `spring-app`.

```sh
# a partir deste diretório; Helm 4 usa --rollback-on-failure (Helm 3: --atomic)
helm upgrade --install spring-router . \
  --namespace apps --create-namespace \
  --set appName=spring-app \
  --set activeTrack=green \
  --wait --rollback-on-failure

helm test spring-router -n apps
```

| Chave | Default | Uso |
| --- | --- | --- |
| `appName` | `spring-app` | valor de `app.kubernetes.io/name` no `spring-app`. |
| `activeTrack` | `blue` | `blue` ou `green`. |
| `service.type` | `ClusterIP` | `NodePort` p/ expor no nó (ver AGENTS.md do `home-server`). |
| `service.nodePort` | `""` | porta fixa, só com `type=NodePort`. |
| `service.port` | `80` | porta do Service. |
| `service.targetPort` | `8080` | porta do container. |
| `tests.enabled` | `true` | `helm test` no Service. |

Promover/rollback é só um `helm upgrade` com outro `activeTrack`.
