Откройте конфигурационный файл Nginx для редактирования:
sudo nano /etc/nginx/nginx.conf

Нашел и изменил блок server, чтобы он указывал на мою новую папку:
location / {
        root   /home/vs/my_website;
        index  index.html;
}





