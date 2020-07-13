- [Install docker](https://docs.docker.com/install/)
- [Install docker-compose](https://docs.docker.com/compose/install/)

- Add hostnames to your machine
```bash
192.168.132.2 db.helpforhealth.local
192.168.132.3 helpforhealth.local
192.168.132.4 pma.helpforhealth.local
```

- Build / Update dockerized environment
```bash
docker-compose build --no-cache
```

- Start dockerized environment
```bash
docker-compose up -d
```

- Run bash commands inside the web container
```bash
docker exec -it helpforhealth_web bash
```

```cd app```

`php artisan migrate --seed`

`cp .env.example .env`

`php artisan key:generate`

- Run on your machine, in project folder.

`npm install`

`npm run dev`

- Access the application
```http request
http://helpforhealth.local
http://localhost
```

- Access PhpMyAdmin
```http request
http://pma.helpforhealth.local
http://localhost:8080
```

- Stop dockerized environment
```bash
docker-compose down
```

