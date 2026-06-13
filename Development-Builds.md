# Development Builds

Development builds are published from the `dev` branch.

## Docker image

```bash
docker pull docker.io/vmhomelabde/printbuddy:dev
```

Use this tag in compose when you explicitly want to test current development work:

```yaml
image: docker.io/vmhomelabde/printbuddy:dev
```

## Build directly from the dev branch

```bash
git clone -b dev https://github.com/vmhomelab/Printbuddy.git
cd Printbuddy
docker compose up -d --build
```

## Branch policy

- `dev`: testing and validation branch
- `main`: approved/stable branch
- `latest`: stable container tag
- `dev`: development container tag
