# Setup Commands

## Install Datadog Agent

```bash
DD_API_KEY=<YOUR_API_KEY> DD_SITE="datadoghq.com" bash -c "$(curl -L https://s3.amazonaws.com/dd-agent/scripts/install_script_agent7.sh)"--sample link---add yours
```

## Enable Logs

```bash
sudo nano /etc/datadog-agent/datadog.yaml
```

```
logs_enabled: true
```

## Configure NGINX

```bash
sudo nano /etc/datadog-agent/conf.d/nginx.d/conf.yaml
```

```yaml
init_config:

instances:
  - nginx_status_url: http://127.0.0.1/nginx_status

logs:
  - type: file
    path: /var/log/nginx/access.log
    service: nginx
    source: nginx

  - type: file
    path: /var/log/nginx/error.log
    service: nginx
    source: nginx
```

## Restart Agent

```bash
sudo systemctl restart datadog-agent
```

## Agent Status

```bash
sudo datadog-agent status
```

## Generate Test Logs

```bash
curl http://localhost
curl http://localhost/testpage
```