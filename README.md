# My DevOps Demo

![Health Monitor](https://github.com/MSPK1267/devops-demo/actions/workflows/monitor.yml/badge.svg)
![CI/CD](https://github.com/MSPK1267/devops-demo/actions/workflows/deploy.yml/badge.svg)

A tiny web page that goes through a real DevOps flow:

1. Changes are made on a branch and proposed with a Pull Request.
2. GitHub Actions runs automatic tests (CI) on the pull request.
3. A Docker container is built and checked.
4. After the pull request is merged, the container is saved to GitHub and the website is published (CD).
5. A health monitor visits the live website every 30 minutes and reports if it is down or wrong.
6. If a release is bad, it can be rolled back with the Revert button.
