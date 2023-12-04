
- Refs.
  - https://www.youtube.com/watch?v=z9chRlD1tec
  - https://dkswnkk.tistory.com/697


<pre>
root@ip-172-31-25-44:~# docker run -p 3306:3306 --name mdb -v /data/docker/mdb1:/var/lib/mysql:Z -e MARIADB_ROOT_PASSWORD=skits -d mariadb
b4021fc6c961210984afb9b66b34ced0460689f0fdf60a14ff92cfb7f73ec7d3 
root@ip-172-31-25-44:~# (":Z" 옵션: Selinux 관련. chatgpt)
root@ip-172-31-25-44:~# docker exec -it mdb mariadb -uroot -p
Enter password: skits
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 3
Server version: 11.2.2-MariaDB-1:11.2.2+maria~ubu2204 mariadb.org binary distribution

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> 
MariaDB [(none)]> create user 'skits'@'%' identified by 'skits';
Query OK, 0 rows affected (0.001 sec)

MariaDB [(none)]> 
MariaDB [(none)]> grant all privileges on skits.* to 'skits'@'%';
Query OK, 0 rows affected (0.001 sec)

MariaDB [(none)]> flush privileges;
Query OK, 0 rows affected (0.001 sec)

MariaDB [(none)]>
</pre>





