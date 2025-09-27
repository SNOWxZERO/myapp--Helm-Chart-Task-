# MyApp Helm Chart

## Lab 6 - Named Templates

### Tasks

#### 0. Setup

1. Navigate to the project directory:

   ```bash
   cd myapp
   ```

2. Create helper file:

   ```bash
   touch templates/_helpers.tpl
   ```

#### 1. Define Template

In **"templates/_helpers.tpl"**

```yaml
{{- define "myapp.containerResources" -}}
resources:
  {{- if .Values.resources.limits }}
  limits:
    {{- toYaml .Values.resources.limits | nindent 4 }}
  {{- end }}
  {{- if .Values.resources.requests }}
  requests:
    {{- toYaml .Values.resources.requests | nindent 4 }}
  {{- end }}
{{- end }}
```

#### 2. Include Template

In **"templates/deployment.yaml"**
we add this at the end

```bash
{{- include "myapp.containerResources" . | nindent 10 }}
```

#### 3. Test (Default)

```bash
helm template .
```

```yaml
PS C:\Users\SNOW\myapp> helm template .
---
# Source: myapp/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
  labels:
    app: my-app
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-app
      tier: backend
  template:
    metadata:
      labels:
        app: my-app
        tier: backend
    spec:
      containers:
        - name: nginx
          image: "nginx:stable"
          imagePullPolicy: IfNotPresent
          resources:
            limits:
              cpu: 100m
            requests:
              cpu: 50m
              memory: 128Mi
```

#### 4. Test (Override)

1. Create an override file `override-resources.yaml`:

   ```yaml
   resources:
     limits:
       memory: 256Mi
     requests:        
       cpu: 75m
   ```

2. Run the template command with override:

   ```bash
   helm template . -f override-values.yaml
   ```

**Verification:**

```yaml
PS C:\Users\SNOW\myapp> helm template . -f .\override-values.yaml
---
# Source: myapp/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
  labels:
    app: my-app
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-app
      tier: backend
  template:
    metadata:
      labels:
        app: my-app
        tier: backend
    spec:
      containers:
        - name: nginx
          image: "nginx:stable"
          imagePullPolicy: IfNotPresent
          resources:
            limits:
              cpu: 100m
              memory: 256Mi
            requests:
              cpu: 75m
              memory: 128Mi
```

Helm doesn’t replace the whole resources: block unless you explicitly override it.

```yaml
resources:
  limits:
    cpu: 100m         # from default
    memory: 256Mi     # from override
  requests:
    cpu: 75m          # from override
    memory: 128Mi     # from default
```
