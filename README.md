# Install flux on ARO

# Setup Github
- [Create Github token](https://github.com/settings/tokens)
- [Create repo](https://github.com/new)

# Setup Github envs
    GITHUB_USER="Scorpiion"
    GITHUB_TOKEN="XXXX"
    GITHUB_REPO="aro-with-flux"

# Init repo
    mkdir -p ${GITHUB_REPO}
    cd ${GITHUB_REPO}
    echo "# Flux on ARO" >> README.md
    git init
    git add README.md
    git commit -m "First commit"
    git branch -M main
    git remote add origin git@github.com:${GITHUB_USER}/${GITHUB_REPO}.git
    git push -u origin main

# Setup flux bootstrap files
    mkdir -p clusters/aro-flux/flux-system
    touch clusters/aro-flux/flux-system/gotk-components.yaml clusters/aro-flux/flux-system/gotk-sync.yaml clusters/aro-flux/flux-system/kustomization.yaml

# Download scc.yaml
    curl -o clusters/aro-flux/flux-system/scc.yaml https://raw.githubusercontent.com/fluxcd/flux2/main/manifests/openshift/scc.yaml

# Add OpenShift flux patch
    cat << 'EOF' > clusters/aro-flux/flux-system/kustomization.yaml
    apiVersion: kustomize.config.k8s.io/v1beta1
    kind: Kustomization
    resources:
      - gotk-components.yaml
      - gotk-sync.yaml
      - scc.yaml
    patches:
      - patch: |
          apiVersion: apps/v1
          kind: Deployment
          metadata:
            name: all
          spec:
            template:
              spec:
                securityContext:
                  $patch: delete
                containers:
                  - name: manager
                    securityContext:
                      runAsUser: 65534
                      seccompProfile:
                        $patch: delete
        target:
          kind: Deployment
          labelSelector: app.kubernetes.io/part-of=flux
      - patch: |-
          - op: remove
            path: /metadata/labels/pod-security.kubernetes.io~1warn
          - op: remove
            path: /metadata/labels/pod-security.kubernetes.io~1warn-version
        target:
          kind: Namespace
          labelSelector: app.kubernetes.io/part-of=flux

    EOF

# Save and push
    git add -A
    git commit -am "Init flux"
    git push

# Bootstrap flux
    flux bootstrap github \
      --owner=$GITHUB_USER \
      --repository=${GITHUB_REPO} \
      --branch=main \
      --path=./clusters/aro-flux \
      --personal

# Continue with flux tutorial

[Continue here](https://fluxcd.io/flux/get-started/#add-podinfo-repository-to-flux), remember to update the cluster paths to match your own. 
