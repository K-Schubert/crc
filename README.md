## CRC

### CRC Setup
```
crc setup
crc start
```

### CRC Console
```
# Get developer + admin credentials and console URL
crc console --credentials
crc console --url # https://console-openshift-console.apps-crc.testing

# Login
oc login -u developer https://api.crc.testing:6443
oc login -u kubeadmin https://api.crc.testing:6443
````

### Podman
```
podman machine stop
podman machine rm
podman machine init
podman machine start
podman machine info

podman login -u kubeadmin -p $(oc whoami -t) default-route-openshift-image-registry.apps-crc.testing --tls-verify=false
```

### New project
```
oc new-project vllm-dev
```

### Create image
```
# vllm nightly apple silicon

```

### Pull with podman
```
podman pull
```