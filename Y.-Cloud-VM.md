1. Сгенерировать SSH-ключ
2. Проверить базовые настройки (имя ноды, ключ, ресурсы, имя хоста)
yc compute instance create \
--name clickhouse-node \
--ssh-key ~/.ssh/id_ed25519.pub \
--create-boot-disk image-folder-id=standard-images,image-family=ubuntu-2004-lts,size=100,auto-delete=true \
--network-interface subnet-name=default-ru-central1-a,nat-ip-version=ipv4 \
--memory 2G \
--cores 2 \
--zone ru-central1-a \
--hostname clickhouse-node
3.Подключение 
sudo su
ssh yc-user@ <публичный ip>

![image](https://github.com/user-attachments/assets/c84671ae-052e-4d7a-a8bb-3a2531408258)


