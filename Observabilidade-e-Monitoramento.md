Esta página detalha como monitoramos a saúde, a performance e a experiência do usuário no ecossistema SADT, garantindo uma operação proativa.

---

## Infraestrutura e Backend (Prometheus & Grafana)

Utilizamos o **Prometheus** para coletar métricas e o **Grafana** para visualização. Abaixo, a configuração de *scrape* dos serviços:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "academic-service"
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["if-performance-academic-service:8085"]

  - job_name: "import-and-report-service"
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["if-performance-import-and-report-service:8082"]

  - job_name: "redis"
    static_configs:
      - targets: ["if-performance-redis-exporter:9121"]

  - job_name: 'rabbitmq'
    static_configs:
      - targets: ['if-performance-rabbitmq:15692']

  - job_name: 'postgres_metrics'
    static_configs:
      - targets: ['postgres-exporter:9187']

```

### Dashboards de Infraestrutura

Para cada serviço, utilizamos templates da comunidade Grafana para acelerar a análise:

### JVM (Spring Boot)
* **JVM (Spring Boot):** Monitora a memória Heap, Non-Heap e threads.
* *Template sugerido:* **JVM (Micrometer) ID: 4701**.
<img width="1674" height="781" alt="Captura de tela 2026-02-05 214806" src="https://github.com/user-attachments/assets/ad7b55ef-31d1-473d-85e2-4a52c82bdfd6" />

### RabbitMQ
* **RabbitMQ:** Visualiza mensagens prontas e taxa de consumo.
* *Template sugerido:* **RabbitMQ-Overview ID: 10991**
<img width="1655" height="844" alt="Captura de tela 2026-02-05 214716" src="https://github.com/user-attachments/assets/1c3e986a-aca6-40aa-a738-db1e271156ea" />

### Redis
* **Redis:** Visualiza métricas de acessos ao redis.
* *Template sugerido:* **Redis Dashboard: 10991**
<img width="1701" height="788" alt="Captura de tela 2026-02-05 214554" src="https://github.com/user-attachments/assets/612bec81-647b-4ddf-b52c-51964151a465" />



---

## Monitoramento de Frontend (Grafana Faro)

Para o frontend, integramos o **Grafana Faro (RUM)**. Ele envia dados diretamente para o Grafana Cloud, permitindo enxergar a experiência real do aluno no navegador.

### Principais Métricas Monitoradas:

* **Core Web Vitals:** Tempo para a página se tornar interativa (LCP, FID, CLS).
* **Console Logs & Errors:** Captura automática de erros de JavaScript que não aparecem no backend
* **User Sessions:** Fluxo do usuário para identificar gargalos em telas específicas.

<img width="1753" height="807" alt="Captura de tela 2026-02-05 215104" src="https://github.com/user-attachments/assets/624e16f5-00eb-41ec-a3f4-dad0d1502cef" />


---