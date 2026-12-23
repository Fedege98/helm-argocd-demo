# helm-argocd-demo

Repo demo per deployare più applicazioni su Kubernetes con **Helm** e **Argo CD** in modalità GitOps:
Git è la fonte di verità, Argo CD legge i chart da questo repo e li applica al cluster.

- Un solo ambiente (un solo cluster).
- Ogni applicazione è un chart Helm in `apps/<nome-app>/` e vive nel proprio namespace.

## Prerequisiti

- Un cluster Kubernetes (es. kind, minikube, Docker Desktop) e `kubectl` configurato.
- [Argo CD](https://argo-cd.readthedocs.io/en/stable/getting_started/) installato nel cluster (namespace `argocd`).
- [Helm 3](https://helm.sh/docs/intro/install/) in locale, solo per verificare i chart prima del push.
- Questo repo pubblicato su un Git remoto raggiungibile da Argo CD.

## Struttura

```
helm-argocd-demo/
└── apps/
    └── httpd/
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
            └── deplyment.yaml
```

| File | Scopo |
|------|-------|
| `apps/<nome-app>/` | Un chart Helm per applicazione. |
| `Chart.yaml` | Nome e versione del chart. Il file deve chiamarsi esattamente `Chart.yaml` (C maiuscola). |
| `values.yaml` | Valori configurabili (repliche, immagine, tag). |
| `templates/` | Manifest Kubernetes con i placeholder `{{ .Values.* }}` e `{{ .Release.Name }}`. |

### App incluse

| App | Immagine | Repliche | Risorse create |
|-----|----------|----------|----------------|
| `httpd` | `httpd:2.4` | 1 | Deployment |

## Verificare un chart in locale

Prima di fare push, controlla che il chart sia valido e che i manifest generati siano corretti:

```bash
helm lint apps/httpd
helm template httpd apps/httpd            # stampa i manifest renderizzati
helm template httpd apps/httpd --set replicas=3   # prova un override
```

## Deploy con Argo CD

Il nome della release Helm è il nome dell'Application, quindi la Deployment prende quel nome.

### Opzione A: UI

1. **+ New App**
2. **General**: Application Name = nome app (es. `httpd`), Project `default`, Sync Policy `Manual`, spunta **Auto-Create Namespace**.
3. **Source**: Repository URL del repo, Revision `HEAD`, Path `apps/<nome-app>`.
4. **Destination**: Cluster URL `https://kubernetes.default.svc`, Namespace = nome app (es. `httpd`).
5. **Helm** → Values Files: `values.yaml`.
6. **Create**, poi **Sync** → **Synchronize**.

### Opzione B: manifest dichiarativo

Equivalente alla configurazione della UI. Sostituisci `<REPO_URL>` con l'URL del repo:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: httpd
  namespace: argocd
spec:
  project: default
  source:
    repoURL: <REPO_URL>
    targetRevision: HEAD
    path: apps/httpd
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: httpd
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
```

```bash
kubectl apply -f httpd-app.yaml
argocd app sync httpd        # oppure Sync dalla UI
```

Per la sincronizzazione automatica a ogni push, aggiungi `automated: {}` sotto `syncPolicy`.

## Verificare il deploy

```bash
kubectl get deploy,pods -n httpd
```

L'app non espone un Service: per raggiungerla in locale usa un port-forward e apri http://localhost:8080 (dovresti vedere "It works!").

```bash
kubectl port-forward -n httpd deploy/httpd 8080:80
```

## Aggiungere una nuova applicazione

1. Copia `apps/httpd/` in `apps/<nome-app>/`.
2. Aggiorna `name` in `Chart.yaml` e i valori in `values.yaml`.
3. Verifica con `helm lint` / `helm template` (vedi sopra).
4. `git commit` + `git push`.
5. Crea una nuova Application in Argo CD con Path `apps/<nome-app>` e Namespace `<nome-app>`.

## Modificare un'applicazione

1. Modifica `values.yaml` (es. `replicas`, `image.tag`).
2. Se cambi i template, incrementa `version` in `Chart.yaml`.
3. `git commit` + `git push`.
4. In Argo CD: **Refresh**, poi **Sync** (non serve con il sync automatico).

## Rimuovere un'applicazione

Elimina l'Application da Argo CD (**Delete** dalla UI, oppure `argocd app delete <nome-app>`), poi rimuovi la cartella `apps/<nome-app>/` dal repo.
Il namespace creato con Auto-Create Namespace non viene eliminato: se non serve più, cancellalo con `kubectl delete namespace <nome-app>`.

## Troubleshooting

- **Argo CD non trova il chart / "Chart.yaml file is missing"**: il file probabilmente si chiama `chart.yaml`. Su macOS, rinominarlo solo cambiando le maiuscole dall'editor non viene rilevato da Git (filesystem case-insensitive). Usa un passaggio intermedio:
  ```bash
  git mv apps/<app>/chart.yaml apps/<app>/tmp.yaml
  git mv apps/<app>/tmp.yaml apps/<app>/Chart.yaml
  ```
- **L'app resta `OutOfSync` dopo un push**: premi **Refresh** (Argo CD controlla il repo ogni ~3 minuti), poi **Sync**.
- **Errore "namespaces not found"**: manca l'opzione **Auto-Create Namespace** (`CreateNamespace=true`).
