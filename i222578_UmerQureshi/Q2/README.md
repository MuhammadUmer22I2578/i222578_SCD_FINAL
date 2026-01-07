# MERN Stack Deployment Commands

This document lists the commands used to deploy and manage the MERN stack application on Kubernetes.

## Deployment

1.  **Start Minikube**

    minikube start
    ```
    Starts the local Minikube Kubernetes cluster.

2.  **Apply Manifests**

    kubectl apply -f k8s-manifest.yaml
    ```
    Creates or updates all resources (Namespace, Deployments, Services, PVC) defined in the manifest file.

## Verification

3.  **Check Resources**

    kubectl get all -n i222578-mern-app
    ```
    Lists all Pods, Services, Deployments, and ReplicaSets in the application namespace to verify they are running.

4.  **Get Minikube IP**
  
    minikube ip
    ```
    Retrieves the IP address of the Minikube node, required to access the NodePort service.

5.  **Test Access**
  
    curl -I http://$(minikube ip):30173
    ```
    Verifies that the frontend application is accessible via the exposed NodePort.

## Troubleshooting

6.  **View Logs**

    kubectl logs -n i222578-mern-app <pod-name>
    ```
    Displays the logs for a specific pod (useful for debugging backend connection or frontend errors).

## Cleanup

7.  **Delete Resources**
 
    kubectl delete -f k8s-manifest.yaml
    ```
    Removes all resources created by the manifest file from the cluster.
