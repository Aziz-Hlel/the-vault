---
tags:
  - tips-tricks
  - infra/docker
  - one-liners
---

```bash
docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}" | sed -E 's/, :::[0-9-]+->[0-9-]+\/(tcp|udp)//g; s/0\.0\.0\.0://g'
```
