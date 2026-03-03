# influxDB
##Proxmox Monitoring in InfluxDB und Grafana

Befehle:

Setup InfluxDB:

 // apt update && apt upgrade

wget -q https://repos.influxdata.com/influxdata-archive_compat.key

echo 'deb [signed-by=/etc/apt/trusted.gpg.d/influxdata-archive_compat.gpg] https://repos.influxdata.com/debian stable main' | tee /etc/apt/sources.list.d/influxdata.list

cat influxdata-archive_compat.key | gpg --dearmor | tee /etc/apt/trusted.gpg.d/influxdata-archive_compat.gpg > /dev/null

apt update && apt install influxdb2

service influxdb start

service influxdb status 

influx setup

Setup Grafana:

apt-get install -y apt-transport-https

apt-get install -y software-properties-common wget

wget -q -O /usr/share/keyrings/grafana.key https://apt.grafana.com/gpg.key

echo "deb [signed-by=/usr/share/keyrings/grafana.key] https://apt.grafana.com stable main" | tee -a /etc/apt/sources.list.d/grafana.list

apt update

apt install grafana

systemctl daemon-reload

systemctl start grafana-server

systemctl status grafana-server

systemctl enable grafana-server.service

