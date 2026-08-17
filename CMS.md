      CMS

       Gekozen CMS: WordPress
Voor deze opdracht heb ik WordPress gekozen. Het is één van de bekendste 
CMS-systemen, er is een officiële Docker-image voor beschikbaar, en er is 
heel veel documentatie/hulp online te vinden als er iets misloopt. 
WordPress is geschreven in PHP en wordt door heel veel websites gebruikt, 
van kleine blogs tot grote nieuwssites.

           Opstarten via Docker
WordPress heeft altijd een database nodig om te kunnen werken. Daarom heb 
ik via Docker Compose twee containers opgezet: één voor WordPress zelf, 
en één met MySQL als database erachter.

​```
yaml
version: '3.8'
services:
  wordpress:
    image: wordpress:latest
    container_name: wordpress
    ports:
      - "8000:80"
    environment:
      WORDPRESS_DB_HOST: wordpress-db
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wpwachtwoord123
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress-data:/var/www/html
    depends_on:
      - wordpress-db

  wordpress-db:
    image: mysql:8.0
    container_name: wordpress-db
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wpwachtwoord123
      MYSQL_ROOT_PASSWORD: rootwachtwoord123
    volumes:
      - wordpress-db-data:/var/lib/mysql

volumes:
  wordpress-data:
  wordpress-db-data:
​```

Om dit op te starten heb ik `docker compose -f docker-compose-wordpress.yml up -d` 
uitgevoerd. Daarna was WordPress bereikbaar via `localhost:8000`:

<img width="1465" height="729" alt="image" src="https://github.com/user-attachments/assets/a3279fd1-5ade-4e67-892a-4fb0ee426705" />


Het WordPress-installatiescherm verscheen meteen correct:

<img width="2042" height="1171" alt="image" src="https://github.com/user-attachments/assets/4d3c9f68-01bc-4252-a55d-357104f58cd1" />


Als ik ergens vastzat, kon ik terecht bij de officiële Docker-pagina van 
WordPress: https://hub.docker.com/_/wordpress

           