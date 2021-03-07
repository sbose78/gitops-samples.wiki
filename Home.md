# About
GitOps Samples Repository to demonstrate usage of APIs associated with Red Hat products

## Serverless

What does the admin do ?

* Install Serverless Operator ( TODO ) 
* Create a `namespace` and a `rolebinding` for Knative Serving
* Create a `namespace` and a `rolebinding` for Sample Apps
* Create an instance of `Serving`

What does the developer do ?

* Deploy a (Knative) Service
* Traffic splitting by updating the manifest to specify the amount of traffic "latest" would get versus one or more existing revisions.

Notes:

1. The name of the revision is randomly generate.
2. A route created in knative-serving-ingress gets flagged as out-of-sync. There needs to be a configuration in ArgoCD to disable this.
3. Create `ProjectRequest` resource instead of a `namespace`

## Eventing

TODO


