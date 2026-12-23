
sudo apt update


### nie w dockerze
sudo apt install nginx -y

sudo systemctl status nginx
sudo systemctl enable --now nginx

### tak dla dockera
mkdir -p ~/docker/nginx/conf.d
cd ~/docker/nginx

### utwórz pliczek docker-compose.yml

services:
  nginx:
    image: nginx:alpine
    container_name: nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./conf.d:/etc/nginx/conf.d

sudo docker compose up -d

## przeładuj nginx w dockerze
docker exec nginx nginx -s reload

## sprawdzenie reloada
docker exec nginx nginx -t
