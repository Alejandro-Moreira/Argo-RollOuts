# Argo Rollouts: despliegue progresivo en Kubernetes

Proyecto de la materia **Procesos de Software** (UDLA, Quito). Implementa un despliegue progresivo de una aplicación web con **Argo Rollouts** sobre un clúster local de Kubernetes (Kind), aplicando las estrategias **Canary** y **Blue-Green**, con promoción manual y rollback.

## Qué demuestra el proyecto

| Condición de la actividad | Cómo se resolvió |
|---|---|
| Usar `Rollout` en lugar de `Deployment` | `canary-app` y `bluegreen-app` son recursos `kind: Rollout` (`argoproj.io/v1alpha1`) |
| Canary con incrementos de 20 % | Pesos 20, 40, 60, 80 y 100 sobre 5 réplicas (1 pod = 20 %) |
| Pausas entre etapas | Un `pause` después de 20, 40, 60 y 80 %; 100 % completa el rollout |
| Pausa que permita validar manualmente | `pause: {}` (sin límite de tiempo): la pausa dura hasta que se ejecuta `promote` |
| Imágenes distintas para v1 y v2 | `mi-aplicacion:v1` (fondo azul) y `mi-aplicacion:v2` (fondo verde) |
| Promoción manual | `kubectl argo rollouts promote` en cada etapa; en Blue-Green `autoPromotionEnabled: false` |
| Rollback | `kubectl argo rollouts undo canary-app` |

> **Nota sobre el rollback:** el problema se simuló a nivel de decisión (se asumió que v2 presentaba una falla y se revirtió a v1). No se inyectó un fallo técnico en la imagen.

> **Nota sobre los porcentajes:** no se configuró un *traffic router*, por lo que los pesos de Canary se aplican escalando réplicas. Con 5 réplicas cada pod equivale a un 20 % de la capacidad, pero no a un 20 % exacto de las solicitudes HTTP.

## Estructura del repositorio

```
Argo rollouts/
├── app/
│   ├── Dockerfile          # nginx:alpine + argumento VERSION
│   ├── v1/index.html       # versión 1: fondo azul (#1565c0)
│   └── v2/index.html       # versión 2: fondo verde (#2e7d32)
├── kubernetes/
│   ├── namespace.yaml                  # Namespace app-rollouts
│   ├── kind-config.yaml                # Publica los NodePorts en Windows
│   ├── canary-service.yaml             # Service NodePort canary-service
│   ├── canary-rollout.yaml             # Rollout canary-app
│   ├── blue-green-active-service.yaml  # Service NodePort bluegreen-active
│   ├── blue-green-preview-service.yaml # Service NodePort bluegreen-preview
│   └── blue-green-rollout.yaml         # Rollout bluegreen-app
└── evidencias/             # capturas de pantalla de la ejecución
```

## Requisitos

Versiones con las que se probó (Windows, terminal CMD):

| Herramienta | Versión |
|---|---|
| Docker | 29.6.2 |
| Kind | 0.33.0 (clúster `argocd-cluster`, nodo Kubernetes v1.37.0) |
| kubectl | cliente v1.36.1 |
| Argo Rollouts | v1.10.2 (controlador y plugin `kubectl-argo-rollouts`) |
| Git | 2.51.0 |

## Puesta en marcha

### 1. Seleccionar el clúster

Para que los NodePort funcionen directamente desde Windows, Kind debe crearse
con los mapeos de `kubernetes\kind-config.yaml`. Los mapeos de puertos no se
pueden añadir a un clúster Kind ya creado. **Recrear el clúster elimina todos
sus recursos actuales**; ejecuta estos comandos solo cuando aceptes esa
pérdida:

```cmd
kind delete cluster --name argocd-cluster
kind create cluster --name argocd-cluster --config kubernetes\kind-config.yaml
```

La configuración publica Canary en `localhost:30080`, Active en
`localhost:31081` y Preview en `localhost:31082`.

Si el clúster ya fue creado con esta configuración:

```cmd
kind get clusters
kubectl config use-context kind-argocd-cluster
kubectl get nodes
```

### 2. Instalar Argo Rollouts

Se usa `--server-side` porque con el `apply` normal las CRD `analysisruns` y `rollouts` fallan por el tamaño de la anotación (más de 262144 bytes).

```cmd
kubectl create namespace argo-rollouts
kubectl apply --server-side -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/download/v1.10.2/install.yaml
kubectl get crd rollouts.argoproj.io
kubectl get pods -n argo-rollouts
```

Instalar el plugin de kubectl (descarga el ejecutable en `%USERPROFILE%\bin` y esa carpeta debe estar en el `PATH`):

```cmd
mkdir "%USERPROFILE%\bin"
curl.exe -L -o "%USERPROFILE%\bin\kubectl-argo-rollouts.exe" https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-windows-amd64
set PATH=%PATH%;%USERPROFILE%\bin
kubectl argo rollouts version
```

### 3. Construir las imágenes y cargarlas en Kind

Un solo `Dockerfile` genera ambas versiones mediante el argumento `VERSION`.

```cmd
docker build -t mi-aplicacion:v1 --build-arg VERSION=v1 ./app
docker build -t mi-aplicacion:v2 --build-arg VERSION=v2 ./app

kind load docker-image mi-aplicacion:v1 --name argocd-cluster
kind load docker-image mi-aplicacion:v2 --name argocd-cluster
```

Los manifiestos usan `imagePullPolicy: IfNotPresent` para que Kubernetes tome las imágenes ya cargadas en el nodo.

## Estrategia Canary

Rollout `canary-app`, 5 réplicas, Service `canary-service` (puerto 80).

```yaml
strategy:
  canary:
    stableService: canary-service
    steps:
      - setWeight: 20
      - pause: {}
      - setWeight: 40
      - pause: {}
      - setWeight: 60
      - pause: {}
      - setWeight: 80
      - pause: {}
      - setWeight: 100
```

### Desplegar v1

```cmd
kubectl apply -f kubernetes\namespace.yaml
kubectl apply -f kubernetes\canary-service.yaml
kubectl apply -f kubernetes\canary-rollout.yaml
kubectl argo rollouts get rollout canary-app -n app-rollouts
```

Estado esperado: `Healthy`, paso 9/9, `mi-aplicacion:v1 (stable)` y 5 pods en ejecución.

### Actualizar a v2

```cmd
kubectl argo rollouts set image canary-app aplicacion=mi-aplicacion:v2 -n app-rollouts
kubectl argo rollouts get rollout canary-app -n app-rollouts
```

El Rollout queda en `Paused` (`CanaryPauseStep`) en el paso 1/9 con peso 20: 1 pod de v2 y 4 de v1.

### Promoción manual

Cada vez que se valide la etapa, se avanza con:

```cmd
kubectl argo rollouts promote canary-app -n app-rollouts
kubectl argo rollouts get rollout canary-app -n app-rollouts
```

Se promueve cuatro veces para avanzar desde 20 % hasta 100 %. Al alcanzar 100 %, el rollout completa y v2 pasa a `stable`; no hay una pausa final que deje el Service sin endpoints.

### Validar visualmente

El clúster Kind de esta guía publica el NodePort Canary `30080` en Windows.
Abre `http://localhost:30080`: la página azul es v1 ("Aplicación funcionando
correctamente") y la verde es v2 ("VERSIÓN 2 - ACTUALIZADA"). Durante Canary,
recarga la página para ver la versión que esté activa; el NodePort permanece
disponible aunque se reemplacen pods.

### Rollback

```cmd
kubectl argo rollouts undo canary-app -n app-rollouts
kubectl argo rollouts get rollout canary-app -n app-rollouts
```

`undo` crea una nueva revisión con la plantilla anterior (reutiliza el ReplicaSet original de v1) y la despliega con la misma estrategia, por lo que también avanza por etapas con `promote` hasta que v1 vuelve a ser `stable` y el Rollout queda `Healthy`.

## Estrategia Blue-Green

Rollout `bluegreen-app`, 3 réplicas, con dos servicios:

- `bluegreen-active`: apunta a la versión que atiende a los usuarios.
- `bluegreen-preview`: apunta a la versión nueva, para revisarla antes de promoverla.

Configuración relevante:

- `autoPromotionEnabled: false`: la nueva versión espera en preview hasta la promoción manual.
- `scaleDownDelaySeconds: 30`: los pods anteriores se conservan 30 s tras el cambio antes de reducirlos.

```cmd
kubectl apply -f kubernetes\blue-green-active-service.yaml
kubectl apply -f kubernetes\blue-green-preview-service.yaml
kubectl apply -f kubernetes\blue-green-rollout.yaml
kubectl argo rollouts get rollout bluegreen-app -n app-rollouts

kubectl argo rollouts set image bluegreen-app aplicacion=mi-aplicacion:v2 -n app-rollouts
kubectl argo rollouts get rollout bluegreen-app -n app-rollouts
```

Tras `set image` el Rollout queda `Paused` (`BlueGreenPause`): v1 sigue como `stable, active`, v2 aparece como `preview` y hay 6 pods (3 + 3). Se revisa v2 por `bluegreen-preview` y se promueve:

```cmd
kubectl argo rollouts promote bluegreen-app -n app-rollouts
kubectl argo rollouts get rollout bluegreen-app -n app-rollouts
kubectl get pods -n app-rollouts -l app=bluegreen-app
```

Después de promover, v2 pasa a `stable, active`, la revisión anterior muestra una cuenta regresiva (`delay:…s`) y luego queda `ScaledDown`; solo permanecen los 3 pods de v2.

Los NodePort Blue-Green están publicados directamente por Kind:

- Active: `http://localhost:31081`
- Preview: `http://localhost:31082`

## Resultados

| Prueba | Resultado |
|---|---|
| Canary 20 → 100 % | v2 pasó de 1 a 5 pods con cuatro pausas intermedias y promoción manual; el Rollout terminó `Healthy` con v2 `stable` |
| Rollback con `undo` | Se recuperó v1 y el Rollout terminó `Healthy` con 5 pods de v1 |
| Blue-Green | v2 se validó en preview, se promovió y quedó como versión activa; v1 se redujo a los 30 s |

## Limitaciones y mejoras posibles

- Integrar un *traffic router* (controlador de ingreso o malla de servicios) para repartir tráfico con porcentajes exactos.
- Usar una duración explícita en las pausas, por ejemplo `pause: {duration: 2m}`.
- Simular un fallo real (por ejemplo una v3 con imagen inexistente) para demostrar el aborto y la reversión.
- Añadir métricas y `AnalysisTemplate` para automatizar la promoción o el rollback.
