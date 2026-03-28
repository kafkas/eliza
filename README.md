# Eliza

Eliza

## Instructions

SSH into VM

```bash
gcloud compute config-ssh # refresh local SSH config so Cursor Remote SSH sees the VM

gcloud compute ssh openclaw-gateway --zone=us-central1-a # test that the VM is reachable over SSH

ssh-keygen -R compute.9154371375982053036 -f ~/.ssh/google_compute_known_hosts # run this only if you get "REMOTE HOST IDENTIFICATION HAS CHANGED"

exit # to quit
```
