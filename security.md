# Security

Security rules for this repository. Marked blocks are maintained by Harness remediation. Text outside those blocks is left as written.


<!-- harness-remediation:sec-k8s-container-securitycontext -->
### sec-k8s-container-securitycontext — Harden Kubernetes pods and containers

Container specs under k8s/base set allowPrivilegeEscalation: false, and the pod runs as a numeric non-root user (runAsNonRoot with uid/gid 10001) matching a numeric USER in the Dockerfile. Keep the app on unprivileged ports (>=1024) unless capabilities are added deliberately.
<!-- /harness-remediation -->
