# IBM DevOps Coursera – Guestbook Application

This repository contains my implementation of the Guestbook final project from the IBM DevOps course on Coursera.

The project follows the official IBM reference repository:
https://github.com/ibm-developer-skills-network/guestbook

## Project objectives

- Build a simple Guestbook web application.
- Package the application using Docker.
- Push versioned images to IBM Cloud Container Registry.
- Deploy the application to Kubernetes.
- Configure Horizontal Pod Autoscaling (HPA).
- Perform rolling updates and rollbacks.

## Project layout

```
v1/
  guestbook/
    Dockerfile
    main.go
    public/
      index.html
      script.js
      style.css
      jquery.min.js
    deployment.yml
v2/
  guestbook/
    Dockerfile
    main.go
    public/
      index.html
      script.js
      style.css
      jquery.min.js
  redis-master-deployment.yaml
  redis-master-service.yaml
  redis-slave-deployment.yaml
  redis-slave-service.yaml
  analyzer/
  analyzer-deployment.yaml
  analyzer-service.yaml
```

## Status

The source layout is being assembled from the official IBM reference. Cloud-side tasks (image pushes, Kubernetes deployments, autoscaling, rollout and rollback) must be executed in an authenticated IBM Cloud/Kubernetes environment and their actual outputs recorded.

## Reference

IBM Developer Skills Network – Guestbook:
https://github.com/ibm-developer-skills-network/guestbook
