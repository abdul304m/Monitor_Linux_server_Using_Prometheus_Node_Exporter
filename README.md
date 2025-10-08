# Monitor_Linux_server_Using_Prometheus_Node_Exporter

## Task 1: Install Prometheus Node Exporter

- Update your server packages:
sudo apt update -y && sudo apt upgrade -y

- Create a dedicated user for Node Exporter:
sudo useradd --no-create-home --shell /bin/false node_exporter

- Download the latest Node Exporter binary:
Go to Node Exporter releases or use the command:
cd /tmp
curl -LO https://github.com/prometheus/node_exporter/releases/latest/download/node_exporter-*.linux-amd64.tar.gz

- Extract and install:
tar -xvf node_exporter-*.linux-amd64.tar.gz
cd node_exporter-*.linux-amd64
sudo cp node_exporter /usr/local/bin/

- Set permissions:
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter

## Task 2: Start and Enable Node Exporter

- Create a systemd service file:
sudo nano /etc/systemd/system/node_exporter.service

- Add the following configuration:
[Unit]
Description=Prometheus Node Exporter
After=network.target

[Service]
User=nobody
ExecStart=/usr/local/bin/node_exporter
Restart=always

[Install]
WantedBy=multi-user.target

- Reload systemd and start the service:
sudo systemctl daemon-reload
sudo systemctl start node_exporter

- Enable it to start on boot:
sudo systemctl enable node_exporter

- Verify that it’s running:
sudo systemctl status node_exporter

- Check metrics endpoint:
Open your browser or use curl:
http://<your_server_ip>:9100/metrics

You should see raw Prometheus metrics output.

## Task 3: Configure Prometheus to Scrape Metrics

- Open the Prometheus configuration file:
sudo nano /etc/prometheus/prometheus.yml

- Add Node Exporter to the scrape_configs section:
"scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node_exporter'
    static_configs:
      - targets: ['<your_server_ip>:9100']"

- Save and restart Prometheus:
sudo systemctl restart prometheus
sudo systemctl status prometheus

## Task 4: Verify and Query Node Exporter Metrics in Prometheus

- Open Prometheus UI:
http://<your_server_ip>:9090

- In the “Targets” tab (Status → Targets), confirm that the Node Exporter target is “UP”.

- Test a few queries in the Expression search bar:

node_cpu_seconds_total

node_memory_MemAvailable_bytes

node_filesystem_avail_bytes

node_network_receive_bytes_total

## Task 5: Explore and Analyze Metrics

- Basic Performance Insights:

. CPU Utilization:
rate(node_cpu_seconds_total{mode="user"}[5m])

. Memory Usage (%):
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

. Disk Usage:
100 - (node_filesystem_avail_bytes / node_filesystem_size_bytes * 100)

## Conclusion

By completing this project, you have:

Installed and configured Prometheus Node Exporter

Integrated Node Exporter with Prometheus

Verified live server metrics

Learned to query and analyze system performance

This setup provides a robust foundation for infrastructure monitoring, ensuring early detection of performance issues and efficient troubleshooting.