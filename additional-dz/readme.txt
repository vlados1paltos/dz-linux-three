Создал поддиректорию в папке my_website(например, subdir)
и разместил там файл about.html:
mkdir ~/my_website/subdir
echo "<h1>О нас</h1>" > ~/my_website/subdir/about.html

Настроил Nginx, чтобы файлы в поддиректориях также открывались корректно:
chmod -R o+rX ~/my_website




