# Cloud-agnostic Secrets Demo

Quick start:
1. Download and unzip this repo.
2. Commit it to GitHub (new repo).
3. Pick your cloud (AWS/Azure/GCP). Create a demo secret:
   - AWS: Secrets Manager key `demo/api-key` (value `abc123`)
   - Azure: Key Vault secret `demo--api-key` (value `abc123`)
   - GCP: Secret Manager secret `demo-api-key` (value `abc123`)
4. Wire GitHub OIDC for your cloud (replace placeholders in workflow).
5. Run the GitHub Action (Actions tab). It will fetch the secret at runtime and run k6.
6. (Optional) Install External Secrets Operator and apply the K8s manifests to sync the cloud secret into your cluster.
