## Welcome to Kubernetes commands 
**To login to a pod**
Syntax:  
``` shell
kubectl exec <nginx-pod> -n <namespace> -it -- /bin/bash
```  
Example:    
``` shell
kubectl exec nginx-7f456874f4-vdmxm -n anvesh -it -- /bin/bash
```  
**To forward the traffic**  
Syntax: 
``` shell
k port-forward service/<service-name> -n <namespace> <ourexposingport>:<podport> 
```
Example:  
```
k port-forward service/ngnix-service -n anvesh 8080:80 
```