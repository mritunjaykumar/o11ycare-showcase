# o11ycare showcase

A standalone static showcase for o11ycare, a multi-tenant Kubernetes log pipeline built around Loki and Grafana. Same setup as kubecompass-showcase: plain HTML and CSS, no build step.

## Local preview

```sh
python3 -m http.server 8766
```

Open http://localhost:8766.

## Files

- `index.html`: the story, design, three business cases, how it was built, status
- `style.css`: layout and styling
- `architecture.svg`: the architecture diagram
- `logo.svg`: brand icon
- `.nojekyll`: serve files directly on GitHub Pages

## Deployment

GitHub Pages serves the root of the `main` branch.

## Scope

Only showcase assets belong here. The o11ycare source, configuration and test data are not included. Results quoted on the page come from test runs on a local Kubernetes cluster; the page states their limits.
