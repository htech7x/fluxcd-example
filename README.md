# fluxcd-example

1. Deploy Flux CD, for example:
   * kubectl apply -f https://github.com/fluxcd/flux2/releases/latest/download/install.yaml
2. Connect your Kubernetes Flux installation to GitHub:
   * create a file on your workstation called "flux-sync.yaml" (it does not have to be inside your Git repository)
3. Check whether Flux is working:
   * kubectl get gitrepositories -n flux-system
4. Check reconciliation:
   * kubectl get kustomizations -n flux-system
