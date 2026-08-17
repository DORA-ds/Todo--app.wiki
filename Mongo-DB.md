            MongoDB    


 Wat is  eigenlijk Mongo DB?
MongoDB is een NoSQL-database. Het grote verschil met een "gewone" database 
is dat je hier niet werkt met tabellen en rijen, maar met documenten die 
eruitzien als JSON. Je moet dus niet op voorhand exact vastleggen welke 
velden elke rij moet hebben, wat het net iets flexibeler maakt.

            Voordelen van NoSQL/MongoDB:
- Flexibel: geen vast schema nodig
- Kan makkelijk meegroeien als het project groter wordt
- Goed geschikt voor grote hoeveelheden data die niet altijd dezelfde structuur hebben

MongoDB wordt vaak gebruikt bij webapplicaties, content management systemen, 
en overal waar data niet altijd op dezelfde manier is opgebouwd.

   Hoe ik MongoDB heb opgezet????
In plaats van MongoDB apart te installeren, heb ik het via Docker Compose 
opgezet, samen met mongo-express (een tool om de database te beheren). Dit 
staat in mijn `docker-compose.yml`:

​    yaml
version: '3.8'
services:
  mongodb:
    image: mongo:7
    container_name: mongodb
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: wachtwoord123
    volumes:
      - mongo-data:/data/db

  mongo-express:
    image: mongo-express
    container_name: mongo-express
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: wachtwoord123
      ME_CONFIG_MONGODB_SERVER: mongodb
    depends_on:
      - mongodb

volumes:
  mongo-data:

​```


Om dit te starten heb ik in mijn projectmap `docker compose up -d` uitgevoerd:

<img width="1442" height="322" alt="image" src="https://github.com/user-attachments/assets/b1165626-05d3-4f48-8f01-29c2f3370e3c" />


Ik kwam trouwens een foutmelding tegen omdat er al containers met dezelfde 
naam bestonden van eerder testen. Dat heb ik opgelost met `docker rm -f`, 
waarna het wel lukte.

          Commando's die ik  hier heb gebruikt 
- `docker ps` – checken of de containers draaien
- `docker compose up -d` – alles opstarten op de achtergrond
- `docker compose down` – alles weer stoppen
- `docker rm -f <naam>` – een container verwijderen (had ik nodig door het naamconflict)


<img width="1442" height="322" alt="image" src="https://github.com/user-attachments/assets/eca532b9-3c7f-415c-94fc-821ebf97bdc1" />


           Mongo-express als beheertool
Ik heb mongo-express gebruikt als extra tool om mijn database te beheren. 
Dat is een webinterface waarmee je kan zien wat er in je database zit, 
zonder dat je zelf commando's moet typen. Na het opstarten is die te 
bereiken via `localhost:8081`, waar je moet inloggen met de gebruikersnaam 
en wachtwoord die ik in de docker-compose.yml had ingesteld.

<img width="2047" height="1160" alt="image" src="https://github.com/user-attachments/assets/1b612b05-a909-4bf3-a1b7-786a59c3b54c" />


     Back-ups en schaalbaarheid
Om een back-up te maken van een MongoDB-database gebruik je het commando 
`mongodump`, en om die terug te zetten `mongorestore`. Als een project veel 
groter zou worden, kan MongoDB ook verspreid worden over meerdere servers 
(sharding), of werken met meerdere kopieën van dezelfde data voor 
betrouwbaarheid (replica set). Voor dit project was dat niet nodig, maar 
het toont wel dat MongoDB hiervoor geschikt is.

     Waarom heb ik eigenlijk een volume gebruik???
In mijn docker-compose.yml staat een volume (`mongo-data`) gekoppeld aan 
`/data/db`. Zonder dat zou alle data verdwijnen zodra ik de container stop, 
want een container onthoudt normaal niks blijvend. Door dit volume te 
gebruiken, blijft mijn data bewaard, ook als de container herstart of 
verwijderd wordt.