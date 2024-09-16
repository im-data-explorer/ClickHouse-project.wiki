1. Настроить конфигурационных файл (listen_host)
...
Listen specified address.
...

<listen_host>0.0.0.0</listen_host>

<!-- Same for hosts without support for IPv6: -->
<listen_host>0.0.0.0</listen_host>

<!-- Default values - try listen localhost on IPv4 and IPv6. -->

2. Установить докер
docker

### Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl



sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

### Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin


sudo docker pull apache/superset
sudo docker run -d -p 8080:8088 -e "SUPERSET_SECRET_KEY=your_secret_key_here" --name superset apache/superset

openssl rand -base64 42

sudo docker exec -it superset superset fab create-admin \
          --username admin \
          --firstname Superset \
          --lastname Admin \
          --email admin@superset.com \
          --password admin

sudo docker exec -it superset superset db upgrade
sudo docker exec -it superset superset load_examples
sudo docker exec -it superset superset init


![image](https://github.com/user-attachments/assets/5dc097df-37b6-469d-a3e4-71eba9ddfe13)