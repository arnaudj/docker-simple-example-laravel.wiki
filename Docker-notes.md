## Running mysql+phpmyadmin dockerized for local testing

- `docker pull mysql:8.0.1`
- `docker run --name mql -e MYSQL_ROOT_PASSWORD=passwd -p 33060:3306 -d mysql:8.0.1`
  - or, with volume share:  `docker run --name mql -v /absolute-path-here/mysql-data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=passwd -d mysql:8.0.1 -p 3306:3306`
- `docker logs mql`


- `docker pull phpmyadmin/phpmyadmin:latest`
- `docker run --name my-own-phpmyadmin -d --link mql:db -p 8081:80 phpmyadmin/phpmyadmin`

In laravel `.env`:
`DATABASE_URL=mysql://root:passwd@localhost:33060/myappdb`