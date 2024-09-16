Подключение к DBeaver

sudo bash
cd /etc/clickhouse-server/
ls -la
cd config.d
vim ports.xml
i
<?xml version="1.0"?>
<yandex>
<listen_host>::</listen_host>
</yandex>
esc: wq
exit
sudo service clickhouse-server restart
sudo apt install net-tools
sudo netstat -ap | grep clickhouse


nano /etc/clickhouse-server/config.d/config.xml
проверить, что порт раскомментирован <http_port>8123</http_port>
sudo service clickhouse-server restart

Сконфигурировать DBeaver на свой хост:порт

![image](https://github.com/user-attachments/assets/1f49003c-36f8-4580-afdf-aee269a1c318)
