[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/dbehelitate/flyte-repo?quickstart=1)
>**4-core** recommended — the devbox runs a Kubernetes cluster in Docker
---  
### Codespace
```bash
#kubectl installed, so feel free to use the scripts with KinD in local or KIllercoda or a real Cluster with GPU and S3 store if you don't want to use github codespaces.
 
flyte start devbox #Docker In Docker and ML Dashboard     

flyte run <nome-script.py> --local #Python local CPU Threads
```
