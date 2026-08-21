# Week 11: Amazon EKS

Page: <https://cosc2767-systems-deployment-and-opertations-guide.pages.dev/sub_pages/week-11-eks-aws-lab.html>

## Concise description

Move from local Kubernetes to AWS EKS: create a managed control plane and two-node managed group, configure Learner Lab IAM access, administer it from a management EC2 instance, deploy the voting app with Deployments/Services, obtain AWS load balancers, inspect imperative/declarative resources, and clean up safely.

## Challenges

There are no explicitly titled challenges on the Week 11 page. Least-privilege, context, and reachability checkpoints plus Nginx bonuses are guided activities.

## Essential guided solution and lessons

Create `devops-eks-cluster` with EKS Auto Mode off, public endpoint, default VPC subnets in `us-east-1a/b/c`, and the Learner Lab `LabRole`. Add a `devops-workers-group` of two `t3.medium` Amazon Linux 2023 nodes, then a `t3.micro` `eksctl_kubectl_server` with the lab instance profile.

The page reuses `LabRole` for control plane, workers, management host, and cluster administration and grants several overlapping EKS access policies. This works within Learner Lab constraints but violates least privilege. Its `Anywhere` security rules are also too broad; restrict SSH/API sources and prefer security-group references or SSM.

On the management host, install a `kubectl` version compatible with the cluster and `eksctl`, then:

```bash
aws sts get-caller-identity
aws eks update-kubeconfig --name devops-eks-cluster --region us-east-1
kubectl config get-contexts
kubectl config current-context
kubectl cluster-info
kubectl auth can-i '*' '*' --all-namespaces
kubectl get nodes
```

The argument is AWS region `us-east-1`, not an availability zone. Kubeconfig contains sensitive cluster/context data, but EKS access also requires valid authorized AWS credentials.

Deploy:

```bash
sudo dnf install -y git
git clone https://github.com/TomHuynhSG/Simple-Voting-Application-Docker
cd Simple-Voting-Application-Docker/aws-eks-example/k8s-specifications
kubectl apply -f .
kubectl wait --for=condition=Available deployment --all --timeout=300s
kubectl get deployments,pods,svc,endpoints
kubectl get svc voting-service result-service --watch
```

The directory defines five Deployments (Vote, Redis, PostgreSQL, Worker, Result), internal Redis/DB Services, and public `LoadBalancer` Services for Vote/Result. `EXTERNAL-IP` may be an AWS DNS hostname. Verify endpoint selectors, load-balancer events, target health, security groups, DNS, then HTTP:

```bash
kubectl describe svc <service>
kubectl get endpoints <service>
kubectl get events --sort-by=.metadata.creationTimestamp
curl -v http://<load-balancer-dns>
```

Costs accumulate quickly from EKS, two nodes, management EC2, load balancers, and volumes. Delete in dependency order: manifest/`LoadBalancer` Services, wait for AWS LBs/target groups to disappear, node group, cluster, management EC2, then verify EC2/ASG/volume cleanup. `kubectl delete all --all` is broad yet still does not include every resource type.

## Alternatives

- `eksctl create cluster`, Terraform, or CloudFormation is preferable for repeatable infrastructure, but console creation accommodates Learner Lab restrictions and screenshots.
- Separate IAM roles are correct production least privilege; the course's single `LabRole` is constrained convenience.
- Private endpoints and SSM reduce exposure but require routing/policy setup.
- Fargate, Spot, Karpenter, or Cluster Autoscaler optimize operations/cost at scale but complicate this fixed two-node introduction.
- Ingress/AWS Load Balancer Controller consolidates HTTP routing, but two plain `LoadBalancer` Services expose service-to-AWS mapping more directly.
