  Docker

     Wat is Docker?
Docker laat toe om een applicatie te verpakken in een container, samen met 
alles wat ze nodig heeft om te draaien. Zo werkt de app overal hetzelfde, 
ongeacht de machine. Docker bestaat sinds 2013 en wordt vandaag veel gebruikt 
om applicaties te bouwen, testen en deployen.

      Installatie
Docker Desktop had ik al 

<img width="2012" height="1028" alt="image" src="https://github.com/user-attachments/assets/ee7d76a0-6447-4c45-ab8c-0cdeeed77375" />



         Belangrijkste commando's
- docker build  – bouwt een image vanaf de Dockerfile
- docker run <image> – start een container
- docker ps – toont draaiende containers
- docker images – toont lokale images

<img width="1480" height="748" alt="commando docker" src="https://github.com/user-attachments/assets/ca735804-c5a7-4bb1-9a9f-dfcb5defb254" />


         Dockerfile
Een Dockerfile bevat instructies om een image te bouwen.

Dus hieronder is  mijn eigen dockerfile, met uitleg per regel:




FROM node:18-alpine
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "index.js"]
EXPOSE 3000
--------------------------------------

- `FROM node:18-alpine` – start van een lichte basis-image met Node.js versie 18 erop
- `WORKDIR /app` – maakt een map `/app` aan in de container en zet die als werkmap
- `COPY . .` – kopieert alle bestanden van mijn project naar die werkmap in de container
- `RUN npm install` – installeert alle dependencies die in package.json staan
- `CMD ["node", "index.js"]` – het commando dat uitgevoerd wordt zodra de container start, in dit geval de app opstarten
- `EXPOSE 3000` – geeft aan dat de app luistert op poort 3000


     Docker Compose
Docker Compose laat toe om meerdere containers (bv. app + database) samen 
op te starten via één configuratiebestand.



​```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - mongo
  mongo:
    image: mongo:7
    ports:
      - "27017:27017"
​```

Dit bestand start twee containers tegelijk: mijn applicatie (gebouwd vanaf mijn eigen dockerfile) en een MongoDB-database. De `depends_on` zorgt ervoor dat de database opstart vóór de app. Zo hoef ik niet elke container apart te starten.

