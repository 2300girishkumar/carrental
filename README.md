# Carrental Deployment Package (Ansible + Kubernetes)

## What this package contains
- `deploy_crm.yml` - main Ansible playbook: builds Docker images for frontend & backend, pushes them, deploys to Kubernetes, applies services and optional Ingress, and optionally pushes deploy artifacts to a git repo.
- `group_vars/all.yml` - variables (fill secrets here or use Ansible Vault).
- `inventory.ini` - simple inventory using localhost.
- `Dockerfile.frontend` - multi-stage Dockerfile for frontend (includes nginx.conf).
- `Dockerfile.backend` - Dockerfile for Node backend.
- `nginx.conf` - nginx config for SPA routing.
- `templates/` - k8s deployment/service/ingress templates (Jinja2).
- `README.md` - this file.

## How to use (quick)
1. Install requirements:
   ```bash
   pip install ansible ansible-core ansible-galaxy
   ansible-galaxy collection install community.docker community.kubernetes
   pip install kubernetes
   ```

2. Edit `group_vars/all.yml`:
   - Set `dockerhub_username`, `dockerhub_password`, `dockerhub_namespace`
   - Set `kubeconfig_path` to your kubeconfig (default: ~/.kube/config)
   - Set `ingress_host` for the ingress domain (if `enable_ingress: true`)

3. Ensure your frontend and backend repos (the ones in group_vars) have working Dockerfile entrypoints or adapt the Dockerfiles included.

4. Run the playbook:
   ```bash
   ansible-playbook -i inventory.ini deploy_crm.yml
   ```

## Notes
- Secrets should be stored with Ansible Vault in production.
- If your cluster uses a different ingress controller, adjust `ingress.class` and annotations.
- The playbook expects the frontend build command to output to `dist` (Vite) — modify Dockerfile if your project uses `build` output folder `build` or similar.
