# VProfile Infrastructure

Terraform configuration for provisioning an Amazon EKS cluster and its supporting AWS infrastructure. The configuration creates a VPC with public subnets, IAM roles and policies, an EKS cluster and managed node group, an OIDC provider, and the Amazon EBS CSI driver add-on.

The repository also includes an Argo CD ingress manifest for an AWS Application Load Balancer.

## Prerequisites

- Terraform with AWS provider 5.x support
- AWS CLI credentials configured for an account with permissions to create the resources in this configuration
- `kubectl` configured for the EKS cluster when applying the ingress manifest
- AWS Load Balancer Controller installed in the cluster before applying the ingress

## Terraform

The S3 backend is configured in `backend.tf`. Ensure the configured bucket exists and that your AWS identity can access it before initializing Terraform.

```shell
terraform init
terraform plan
terraform apply
```

By default, the configuration uses the `us-east-1` region, creates a cluster named `vprofile-eks-cluster`, and provisions one `t3.large` worker node (scalable from one to two). Set variable values with a `terraform.tfvars` file or `-var` options as needed. See `variables.tf` for all configurable values.

After provisioning, configure `kubectl` for the cluster:

```shell
aws eks update-kubeconfig --region us-east-1 --name vprofile-eks-cluster
```

The ingress manifest currently targets `argocd.visiforge.tech` and references an ACM certificate. Review and update its host and certificate ARN for your environment, then apply it after Argo CD and the AWS Load Balancer Controller are ready:

```shell
kubectl apply -f argocd-ingress.yaml
```

To remove the AWS resources managed by Terraform:

```shell
terraform destroy
```
