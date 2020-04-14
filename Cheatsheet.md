# Commit0 Cheatsheet

## Kubernetes

#### Getting secrets
```shell
$ kubectl get secret --namespace default <secret-key> -o jsonpath="{.data.password}" | base64 --decode; echo
```

#### Port forward
```shell
$ kubectl port-forward --namespace default $(kubectl get pods --namespace default -l app.kubernetes.io/instance=keycloak -o jsonpath="{.items[0].metadata.name}") 8080
```


## AWS ECR Container Image Hosting

#### 1. Creating an ECR repository
```shell
$ aws ecr describe-repositories --region us-west-2
$ aws ecr create-repository --repository-name [ecr-repo-name] --region us-west-2
```
Describing the ECR repositories will also give you a list of the fully resolved
repository URI.

If you need your AWS account ID, you can use:
```shell
$ aws sts get-caller-identity --query Account --output text
```

#### 2. Authenticate your Docker with AWS ECR
[AWS DOCS: Registry Authentication](https://docs.aws.amazon.com/AmazonECR/latest/userguide/Registries.html#registry_auth)

```shell
$ aws ecr get-login --region <region> --no-include-email
```

This will output a docker command for you to login with the password which you
can evaluate directly or copy-paste into the command line.

#### 3. Push your Docker image to the repository
[AWS Docs: Docker Push ECR Image](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html)

Make sure you have a docker image withe the appropriately named tag that corresponds to an ECR repo.

```shell
$ docker build --tag <aws_account_id>.dkr.ecr.<region>.amazonaws.com/<ecr-repo-name> .
$ # or for an existing image
$ docker tag <image> <aws_account_id>.dkr.ecr.<region>.amazonaws.com/<ecr-repo-name>
$ # then push
$ docker push <aws_account_id>.dkr.ecr.<region>.amazonaws.com/<ecr-repo-name>
```

## Getting Secrets from AWS Secrets Manager
The terraform by default generates random password during for the RDS instance
and stores it in AWS secrets manager
[Using AWS Secretsmanager](https://github.com/aws-samples/aws-workshop-for-kubernetes/tree/master/04-path-security-and-networking/401-configmaps-and-secrets#secrets-using-aws-secrets-manager)
```shell
$ aws secretsmanager list-secrets
$ aws secretsmanager get-secret-value --secret-id <SECRETNAME> --region <REGION>
```

## Setting up RDS

In a Kubernetes cluster you'll need to run bash container to access the RDS in VPC

```shell
$ kubectl run -it --image ubuntu bash
$ kubectl exec -it <bash-pod-id> -- /bin/bash
```

In the container shell
```shell
$ apt-get update -y
$ apt-get install pgcli
$ psql -h <rds-url> -U master_user -d postgres
% CREATE DATABASE <database>;
% create USER <db-user> with password '<db-password>';
% GRANT ALL PRIVILEGES ON DATABASE <database> to <db-user>;
```

### Accessing Database in VPC:
```
kubectl run --restart=Never --image=alpine/socat db-gateway -- -d -d tcp-listen:5432,fork,reuseaddr tcp-connect:<RDS_ADDRESS>:5432
kubectl port-forward db-gateway 5432:5432
```
