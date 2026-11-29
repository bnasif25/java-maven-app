# java-maven-app

small java + spring boot app I used to build out a full CI/CD pipeline with Jenkins on my homelab. every push gets built with maven, packaged as a docker image, pushed to my private nexus registry and deployed to a local k3d cluster. no manual steps.

full setup notes from building the whole thing: [WALKTHROUGH.md](WALKTHROUGH.md)

## how it fits together

```
push to gitlab (branch: jenkins-jobs)
    |
    v
jenkins (multibranch pipeline, polls the repo every 2 min)
    |-- shared library "my-cookbook" -> buildJar() / buildImage() / pushToNexus()
    v
maven build (jar) -> docker image -> nexus registry (10.211.55.7:8082)
                                          |
                                          v
                                k3d cluster "ci" (kubectl apply)
                                          |
                                          v
                                app on NodePort :30080/hello
```

## what the pipeline does

1. **Increment Version** - bumps the patch version in pom.xml with `mvn versions:set`
2. **Build JAR** - `mvn clean package` via the shared library
3. **Build Image** - `docker build` with the new version as the tag
4. **Push to Nexus** - tags and pushes the image to my nexus docker registry
5. **Commit Version to Git** - pushes the pom bump back to the repo as user `jenkins` (the `when { not { changelog ... } }` blocks stop this commit from retriggering the pipeline)
6. **Deploy to Kubernetes** - sed the image tag into `k8s/deployment.yaml`, `kubectl apply`, then wait for the rollout
7. **Verify** - `kubectl get pods,svc` and a curl against the nodeport as a smoke test

the actual build steps live in a second repo, [jenkins-shared-library](https://github.com/bnasif25/jenkins-shared-library), and get pulled in with `@Library('my-cookbook')`. keeps the Jenkinsfile short and I can reuse the same steps in other projects.

## stack

- java 17, spring boot 3.5
- maven for the build
- jenkins LTS running in docker (with the docker socket mounted so it can build images)
- nexus 3 in docker as the private registry (port 8082)
- k3d for local kubernetes
- gitlab for source control

## setup notes (rough)

- jenkins and nexus both run as docker containers on my machine
- jenkins container needs access to `/var/run/docker.sock` to build images
- k3d cluster has to allow the nexus registry as insecure since its plain http, otherwise image pulls fail
- credentials in jenkins:
  - `gitlab` (username/password) - for pushing the version bump commits
  - `nexus` (username/password) - for docker login to the registry
- multibranch pipeline job pointed at this repo + the "Ignore Committer Strategy" plugin so jenkins's own version bump commits dont retrigger builds

## stuff that broke while building this

- **infinite build loop** - the "CI: version bump" commits from jenkins kept retriggering pollSCM, versions climbed to like 1.1.40 before I noticed. fixed with the ignore committer strategy plugin
- **docker permission denied** in the build stage - the docker.sock permissions reset whenever the daemon restarts, had to re-apply them
- **k3d couldnt pull images** - nexus serves http not https, needed insecure-registries configured on the k3d nodes
- **/hello returned 404** - turns out I never actually committed the controller 🤦

## run it

once everything is up:

```bash
curl http://localhost:30080/hello
# Hello from Kubernetes! Deployed via Jenkins -> Nexus -> k8s
```

## known limitations

- nexus is http only, fine on my LAN but would need TLS for anything exposed
- pollSCM every 2 min instead of webhooks (gitlab cant reach my local jenkins anyway)
- everything runs on one machine, its a homelab setup not production
