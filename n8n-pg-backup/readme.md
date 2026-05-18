# n8n + PostgreSQL Docker Stack

## Quick Start

- N8N_ENCRYPTION_KEY=my-super-long-random-key
openssl rand -hex 32

```bash
docker compose up -d
```

## backup
```bash
docker compose down

docker run --rm \
  -v n8n-pg-backup_n8n_volume:/volume \
  -v $(pwd):/backup \
  alpine \
  tar czf backup/n8n_volume_backup.tar.gz -C /volume .

  docker run --rm \
  -v n8n-pg-backup_db_volume:/volume \
  -v $(pwd):/backup \
  alpine \
  tar czf /backup/db_volume_backup.tar.gz -C /volume .

```


## Restore
```bash
docker run --rm \
  -v n8n-pg-backup_n8n_volume:/volume \
  -v $(pwd):/backup \
  alpine \
  sh -c "cd /volume && tar xzf /backup/n8n_volume_backup.tar.gz"

  docker run --rm \
  -v n8n-pg-backup_db_volume:/volume \
  -v $(pwd):/backup \
  alpine \
  sh -c "cd /volume && tar xzf /backup/db_volume_backup.tar.gz"

```



```bash
docker compose up -d
```

