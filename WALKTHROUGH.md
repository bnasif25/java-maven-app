# walkthrough: how I set this whole thing up

this is basically my notes from building the pipeline end to end on my homelab. rough order of what I did and the stuff that tripped me up.

## 0. what I was going for

push code -> jenkins notices -> builds the jar with maven -> builds a docker image -> pushes it to a private nexus registry -> deploys to a local kubernetes cluster (k3d) -> checks the rollout actually worked. no manual steps after the push.

everything runs in docker on one machine, so its a homelab setup not anything production grade.

## 1. nexus (private docker registry)

ran nexus 3 as a container:

```bash
docker run -d -p 8081:8081 -p 8082:8082 --name nexus sonatype/nexus3
```

- 8081 is the nexus web ui
- 8082 is for the docker registry

inside the nexus ui I created a **docker (hosted)** repository and put it on port 8082. one thing to know: nexus only serves the registry over http unless you set up TLS, so its an "insecure registry" as far as docker is concerned. fine on my LAN, and it caused problems later with k3d (see below).

admin password is in the container the first time:

```bash
docker exec nexus cat /nexus-data/admin.password
```

## 2. jenkins

also just a container:

```bash
docker run -d -p 8080:8080 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --name jenkins jenkins/jenkins:lts
```

the important bit is mounting the docker socket, so jenkins can run docker builds on the host. this caused the most annoying bug of the whole project: the socket permissions reset whenever docker restarts, so builds randomly fail with `permission denied` on `/var/run/docker.sock`. fix is re-applying perms on the socket (or running the container with the host docker group).

inside the container I also needed the docker CLI and kubectl installed, since the image doesnt ship with them.

then in the jenkins ui:

- installed the usual plugins (pipeline, docker pipeline, git, and **Ignore Committer Strategy** — more on why below)
- added credentials:
  - `nexus` (username/password) — for docker login to the registry
  - `gitlab` (username/password) — so the pipeline can push version bump commits back to the repo
- added maven as a tool

## 3. k3d cluster

```bash
k3d cluster create ci
```

this gives you a local k3s cluster in docker. the catch: the cluster nodes couldnt pull images from nexus because nexus is plain http. fixed by telling k3d about the insecure registry when creating the cluster (registries config with the nexus address marked insecure).

after that `kubectl` works against the cluster from the jenkins container.

## 4. the app

the app itself is a tiny spring boot app (java 17) with a `/hello` endpoint. nothing special, its just there to have something to build and deploy. maven packages it into a jar, the Dockerfile copies the jar into an amazoncorretto image and runs it.

fun fact: at one point `/hello` returned 404 because I had never actually committed the controller file. that was a dumb hour.

## 5. shared library

instead of putting all the build logic in the Jenkinsfile I made a second repo with reusable groovy steps in `vars/`:

- `buildJar()` — mvn clean package
- `buildImage(name, tag)` — docker build
- `pushToNexus(registry, name, tag)` — docker login + tag + push

registered it in manage jenkins -> system -> global pipeline libraries as `my-cookbook`, pointing at the repo. then any Jenkinsfile can do `@Library('my-cookbook') _` and use the steps.

one lesson here: I originally had the nexus password hardcoded in the library, which means it sat in git history. moved it to a jenkins credential (`withCredentials`) instead. if you ever hardcode a secret like that, treat it as compromised and rotate it.

## 6. the Jenkinsfile

stage by stage:

1. **Increment Version** — uses `mvn build-helper:parse-version versions:set` to bump the patch version in pom.xml, then reads the new version back out of the pom with a regex and stores it in `env.VERSION`
2. **Build JAR** — `buildJar()` from the library
3. **Build Image** — `buildImage(name, version)`, tag = the new version
4. **Push to Nexus** — `pushToNexus(...)`, creds injected by jenkins
5. **Commit Version to Git** — commits the pom change back as user `jenkins` with message "CI: version bump"
6. **Deploy to Kubernetes** — replaces `IMAGE_PLACEHOLDER` in `k8s/deployment.yaml` with the real image tag using sed, then `kubectl apply` and `kubectl rollout status` to wait for it
7. **Verify** — shows pods/services and curls the nodeport as a smoke test

### the infinite loop

every stage is wrapped in:

```groovy
when {
    not {
        changelog '^CI: version bump.*'
    }
}
```

reason: stage 5 pushes a commit, and jenkins polls the repo every 2 minutes (pollSCM). without this, jenkins sees its own commit, triggers a build, bumps the version, commits again... forever. I only noticed when the version was at like 1.1.40. the changelog condition skips the build when the commit message is the bump one, and I also set up the Ignore Committer Strategy plugin on the multibranch job to ignore commits by `jenkins` as a second layer of protection.

### the weird escaping

```bash
-DnewVersion=\\${parsedVersion.majorVersion}...
```

this looks odd but its on purpose — the `\\` stops groovy from interpolating `${...}` itself, and the shell passes it through so maven sees the literal `${parsedVersion...}` placeholders, which the build-helper plugin then resolves.

## 7. kubernetes manifests

kept deliberately simple, in `k8s/`:

**deployment.yaml** — 1 replica, the container image is just `IMAGE_PLACEHOLDER` in git because the pipeline seds in the real tag at deploy time. that way the repo never has a stale hardcoded version.

**service.yaml** — NodePort 30080 -> 8080, so the app is reachable on `localhost:30080` from the host.

## 8. testing the whole thing

pushed a commit and watched it go: version bump -> jar -> image -> nexus -> git commit -> deploy. then:

```bash
kubectl get pods          # pod running, image = new version
curl localhost:30080/hello
# Hello from Kubernetes! Deployed via Jenkins -> Nexus -> k8s
```

## 9. what I'd do differently

- webhooks instead of polling — gitlab cant reach my local jenkins, but on a public server webhooks would make builds instant instead of up to 2 min late
- TLS on the nexus registry
- a staging namespace at least, right now the pipeline deploys straight to the only cluster
- argocd or flux would be the more "proper" way to do the deploy step instead of kubectl apply from jenkins
