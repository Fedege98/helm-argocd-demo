# helm-argocd-demo

Repo demo per deployare più applicazioni su Kubernetes con **Helm** e **Argo CD**.
Un solo ambiente: ogni applicazione ha il proprio namespace.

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

- **apps/<nome-app>/**: un chart Helm per applicazione.
- **Chart.yaml**: nome e versione del chart. Il nome del file deve essere esattamente `Chart.yaml` (C maiuscola).
- **values.yaml**: valori configurabili (repliche, immagine, tag).
- **templates/**: manifest Kubernetes con i placeholder `{{ .Values.* }}` e `{{ .Release.Name }}`.

## Aggiungere una nuova applicazione

1. Crea `apps/<nome-app>/` con la stessa struttura di `apps/httpd/`.
2. `git commit` + `git push`.
3. Crea una nuova Application in Argo CD (vedi sotto).

## Deploy con Argo CD (UI)

1. **+ New App**
2. **General**: Application Name = nome app (es. `httpd`), Project `default`, Sync Policy `Manual`, spunta **Auto-Create Namespace**.
3. **Source**: Repository URL del repo, Revision `HEAD`, Path `apps/<nome-app>`.
4. **Destination**: Cluster URL `https://kubernetes.default.svc`, Namespace = nome app (es. `httpd`).
5. **Helm** → Values Files: `values.yaml`.
6. **Create**, poi **Sync** → **Synchronize**.

Il nome della release Helm è il nome dell'Application, quindi la Deployment prende quel nome.

## Modificare un'applicazione

1. Modifica `values.yaml` (es. `replicas`, `image.tag`).
2. `git commit` + `git push`.
3. In Argo CD: **Refresh**, poi **Sync**.

## Note

- Su macOS rinominare `chart.yaml` → `Chart.yaml` dall'editor non viene rilevato da Git. Usa:
  ```bash
  git mv apps/<app>/chart.yaml apps/<app>/tmp.yaml
  git mv apps/<app>/tmp.yaml apps/<app>/Chart.yaml
  ```