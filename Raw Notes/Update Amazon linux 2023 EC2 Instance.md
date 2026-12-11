---
tags:
  - infra/vps
  - cloud/aws/ec2/AMI/AL2023
---


```bash
# **Apply all updates (including the latest release version):**
sudo dnf upgrade --releasever=latest -y
# **Check if a reboot is required (e.g., for kernel updates):**
sudo needs-restarting -r


# **Update all installed packages:**
sudo yum update -y
sudo reboot
```