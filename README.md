# Go GitOps Deployment Pipeline

A small Go web service deployed to Kubernetes with Jenkins, Argo CD, and Argo Rollouts. Jenkins tests the service, builds and publishes a container image, then updates the image tag in the manifests. Argo CD watches those manifests and applies the rollout; Argo Rollouts controls the canary progression.

## Repository layout

- `go-app/` contains the Go HTTP service, tests, static page, and container build.
- `jenkins/Jenkinsfile` contains the CI pipeline.
- `manifests/` contains the Rollout and Service resources watched by Argo CD.

## Run locally

```sh
cd go-app
go test ./...
go run .
```

Open `http://localhost:8081/`, or check `http://localhost:8081/healthz` and `http://localhost:8081/api`.

## Configure Jenkins

Use a Linux Jenkins agent with Go, Git, Docker CLI, and access to a Docker daemon. Install the Jenkins Pipeline, Git, Docker Pipeline, and Credentials Binding plugins. Configure the pipeline job to load `jenkins/Jenkinsfile` from this repository and enable a push webhook for the branch being built.

Create these Jenkins credentials; never put tokens or passwords in this repository:

- `dockerhub`: username/password credentials for the image registry.
- `github-https`: username/password credentials that can push to this repository.

Replace `YOUR_DOCKERHUB_USERNAME` in the Jenkinsfile and the initial image in `manifests/rollout.yaml` with your registry namespace. Change `TARGET_BRANCH` if your default branch is not `main`. The CI commit marker prevents the manifest update push from starting another image build.

## Configure Kubernetes and Argo CD

Install Kubernetes, Argo CD, and the Argo Rollouts controller in your cluster using their official installation instructions. Create an Argo CD application that tracks this repository's `manifests/` directory and enable automated sync. The image repository must be accessible to the cluster; configure registry pull credentials in Kubernetes if it is private.

The canary strategy pauses after the first 10% step for manual promotion, then advances through 25%, 50%, and 100%. The Service exposes the rollout on port 80. For a local cluster, access it with:

```sh
kubectl port-forward service/go-gitops-app 9999:80
```

Then open `http://localhost:9999/`.

## Remove the Kubernetes resources

```sh
kubectl delete -f manifests/service.yaml
kubectl delete -f manifests/rollout.yaml
```