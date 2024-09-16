grep -q sse4_2 /proc/cpuinfo && echo "SSE 4.2 supported" || echo "SSE 4.2 not supported"

sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates dirmngr
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 8919F6BD2B48D754
echo "deb https://packages.clickhouse.com/deb stable main" | sudo tee \
/etc/apt/sources.list.d/clickhouse.list
sudo apt-get update
sudo apt-get install -y clickhouse-server clickhouse-client
sudo service clickhouse-server start
sudo service clickhouse-server status

yc compute instance get clickhouse-node
sudo mount -t virtiofs <имя_устройства> <путь_монтирования>: sudo mount -t virtiofs clickhouse-node /mnt

clickhouse-node /mnt virtiofs rw 0 0
![image](https://github.com/user-attachments/assets/6a4a9f1d-f210-410b-a984-a87a4885ab09)
![image](https://github.com/user-attachments/assets/5b700b6c-2f85-4e6b-8750-db1255eb3527)
