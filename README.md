# Shopizer Administration (shopizer-admin) Angular web app

## Tested with node v12.22.7

Requires Angular cli installed (npm install -g @angular/cli@13.3.x)

# Set backend api



## Run locally

npm install --legacy-peer-deps

ng serve -o

http://localhost:4200

## Build app
ng build 

## Run docker images

Assumes your backend runs on http://localhost:8080/api

```
docker run \
-e "APP_BASE_URL=http://localhost:9090/api" \
-it --rm -p 4200:80 shopizerecomm/shopizer-admin
```

Username: admin@shopizer.com

Password: password

## Dev container

`.devcontainer/` provides Node 12 and Claude Code (use `npx ng ...` or the npm scripts for the Angular CLI).
Open the folder in VS Code ("Reopen in Container") or IntelliJ/WebStorm (open `.devcontainer/devcontainer.json` → "Create Dev Container and Mount Sources").
`npm install` runs automatically on first create.

```
./admin start     # dev server in the background on http://localhost:4200, prints the login
./admin logs      # follow the compile/dev server output
./admin stop      # also: restart | status | install | help
claude            # Claude Code; log in once, the login persists in a Docker volume
```

The backend is expected at http://localhost:8080/api (reached from your browser, i.e. the host).
