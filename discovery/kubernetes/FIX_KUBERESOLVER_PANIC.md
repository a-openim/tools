# Fix for kuberesolver Panic Error

## Problem

The msg-rpc-server was experiencing a panic error from the kuberesolver library:

```
runtime error: index out of range [0] with length 0
```

This occurred in `github.com/sercand/kuberesolver/v6.(*kResolver).makeAddresses` when trying to access `e.Ports[0]` on an empty ports slice.

## Root Cause

The kuberesolver library has a bug where it doesn't check if the ports slice is empty before accessing the first element:

```go
if len(port) == 0 {
    port = strconv.Itoa(e.Ports[0].Port)  // PANIC if e.Ports is empty!
}
```

## Solution

Instead of using kuberesolver to resolve individual Pod IPs, we now use Kubernetes service DNS names directly:

### Before (using kuberesolver):
```go
target := k.buildAddr(serviceName)  // Returns "kubernetes:///" + serviceName
// This triggers kuberesolver to resolve Pod IPs, which can panic
```

### After (using service DNS):
```go
svcPort, err := k.getServicePort(serviceName)
if err != nil {
    return nil, errs.WrapMsg(err, "failed to get service port", "serviceName", serviceName)
}

target := fmt.Sprintf("%s.%s.svc.cluster.local:%d", serviceName, k.namespace, svcPort)
// Uses standard Kubernetes DNS: msg-rpc-service.openim.svc.cluster.local:10280
```

## Why Service Name is Better

Using Kubernetes service DNS names instead of resolving individual Pod IPs has several advantages:

### 1. **Simplicity**
- No need for complex service discovery logic
- No need to watch endpoint changes
- No need to maintain connection pools

### 2. **Reliability**
- Service names are stable and don't change
- Pod IPs can change when pods are restarted
- Kubernetes automatically handles load balancing

### 3. **Automatic Load Balancing**
- Kubernetes service distributes traffic across all healthy pods
- No need to implement client-side load balancing
- Failed pods are automatically removed from rotation

### 4. **Fewer Dependencies**
- Removed dependency on kuberesolver library
- Reduced complexity and potential bugs
- Uses standard Kubernetes DNS resolution

### 5. **Better Error Handling**
- Service DNS resolution is handled by Kubernetes
- More predictable error messages
- No panics from third-party libraries

## Changes Made

1. **Modified `tools/discovery/kubernetes/kubernetes.go`**:
   - Removed `kuberesolver.RegisterInCluster()` call
   - Removed kuberesolver import
   - Changed `GetConn()` to use service DNS names instead of kuberesolver
   - Removed unused `buildAddr()` function

2. **Benefits**:
   - Eliminates the panic error
   - Simpler and more maintainable code
   - Better performance (no need to watch endpoints)
   - More reliable service discovery

## Testing

After applying this fix:
1. Rebuild the msg-rpc-server image
2. Redeploy the pod
3. Verify that the panic error no longer occurs
4. Confirm that services can communicate properly

## Example Service DNS Format

```
<service-name>.<namespace>.svc.cluster.local:<port>
```

Examples:
- `msg-rpc-service.openim.svc.cluster.local:10280`
- `user-rpc-service.openim.svc.cluster.local:10320`
- `auth-rpc-service.openim.svc.cluster.local:10200`
