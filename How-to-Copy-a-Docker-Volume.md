`docker volume create --name <new_volume>`
<br/>`docker run --rm -it -v <old_volume>:/from -v <new_volume>:/to alpine ash -c "cd /from ; cp -av . /to"`
<br/>`docker volume rm <old_volume>`