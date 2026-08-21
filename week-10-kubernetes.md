# Week 10: Kubernetes

Page: <https://cosc2767-systems-deployment-and-opertations-guide.pages.dev/sub_pages/week-10-kubernetes-lab.html>

## Concise description

Run Minikube on a `t3.medium` EC2 instance; learn image -> container -> Pod, Deployment/ReplicaSet desired state, Service networking, labels/selectors, events, port forwarding, Dashboard access, and deployment/troubleshooting of the five-part voting app.

## Challenges

There are no explicitly titled challenges on the Week 10 page. Its checkpoints, investigation, questions, Dashboard, and bonus labs are guided activities.

## Essential guided solution and lessons

Install architecture-matching `kubectl`, Docker, and Minikube, then:

```bash
minikube start --force
minikube status
kubectl get pods -A
kubectl run todolistapp --image=tomhuynhsg/react-todo-list-app
kubectl wait --for=condition=Ready pod/todolistapp --timeout=180s
kubectl expose pod todolistapp --type=NodePort --port=80 --name=todolistapp-service
minikube service todolistapp-service --url
kubectl port-forward svc/todolistapp-service 3000:80 --address 0.0.0.0 &
```

Minikube's node network is nested inside EC2, so direct EC2-public-IP NodePort access may fail; port forwarding works. The `&` permits later commands to continue; record the process ID and stop it afterward, or run the forward in a separate terminal. `LoadBalancer` Services normally remain `<pending>` without a cloud provider. Prefer an SSH tunnel over exposing Dashboard/API proxy publicly.

For the voting app:

```bash
sudo dnf install -y git
git clone https://github.com/TomHuynhSG/simple-voting-application.git
cd simple-voting-application/kubernetes
kubectl apply -f .
kubectl get pods,svc,endpoints
kubectl port-forward svc/voting-service 3001:80 --address 0.0.0.0 &
kubectl port-forward svc/result-service 3002:80 --address 0.0.0.0 &
```

The `&` runs both forwards in the background; alternatively run each foreground command in its own terminal. Record their process IDs and stop them after the lab.

The guided incremental path deliberately shows voting failing before Redis exists. Service selectors must match Pod labels; a Service object with no endpoints cannot route. Diagnose with:

```bash
kubectl get pods --show-labels
kubectl get endpoints
kubectl describe pod <pod>
kubectl logs <pod>
kubectl get events --sort-by=.metadata.creationTimestamp
```

Raw Pods do not self-heal like Deployment-managed Pods. The sample also lacks persistent database storage and uses obsolete/mutable images and trust authentication. Clean only lab resources with `kubectl delete -f .`, then `minikube stop`/`delete`; avoid broad deletion when unrelated resources exist.

## Alternatives

- `kind`/`k3d` are excellent disposable local/CI clusters but differ from the supplied Minikube workflow.
- Deployments are the correct real-workload abstraction, but raw Pods make the first Pod/Service mechanics visible.
- Ingress avoids a separate external endpoint per HTTP service but adds a controller and routing concepts.
- Helm/Kustomize support reusable environments but hide fundamentals too early in this lab.
