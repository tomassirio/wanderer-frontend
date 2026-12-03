# Wanderer Frontend Helm Chart

Helm chart for deploying the Wanderer Frontend with nginx reverse proxy to internal backend services.

## Quick Deploy

### Development
```bash
helm upgrade --install wanderer-frontend-dev ./chart \
  --namespace wanderer-dev \
  --set nameSuffix=-dev
```

### Production
```bash
helm upgrade --install wanderer-frontend ./chart \
  --namespace wanderer
```

The Google Maps key (`GOOGLE_MAPS_API_KEY`) comes from Secret `wanderer-frontend<suffix>-env`, which
turing-pi-server's cluster-secrets chart makes from sops (`apps.<namespace>` in config/secrets/secrets.yaml).

## Architecture

The frontend uses **nginx as a reverse proxy** to connect to internal Kubernetes services:

- Browser requests `/api/query/trips/public` 
- Nginx proxies to `http://wanderer-query-dev.wanderer-dev.svc.cluster.local:32002/api/1/trips/public`
- Backend services use **internal service names** (no ingress needed for backend-to-frontend communication)

This approach:
- ✅ Uses internal Kubernetes service discovery
- ✅ No need for external backend URLs
- ✅ Single domain for frontend and API
- ✅ Better security (backends don't need public ingress)
