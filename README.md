# snyk-fitness-single-demo

Fictional demo. Same Spring Boot sample app as snyk-fitness-demo, used by a SINGLE (non-multibranch) Jenkins Pipeline job
(`Jenkinsfile.single`) that runs Snyk Open Source and publishes the SARIF results to CloudBees Unify through the Run API.
No secrets in this repo. Jenkins credentials used: `snyk-token`, `nexus-repo-credentials`, `cloudbees-unify-api-token`.
