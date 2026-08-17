                   CI/CD

                         Wat is CI/CD?
CI/CD staat voor Continuous Integration en Continuous Deployment. Het komt 
erop neer dat je code automatisch getest en/of gepubliceerd wordt zodra er 
iets verandert in je repository, zonder dat je dat zelf manueel moet doen.

- Continuous Integration (CI): elke wijziging wordt automatisch gebouwd/gecontroleerd, 
  zo merk je fouten sneller op.
- Continuous Deployment (CD): als alles in orde is, wordt de nieuwe versie 
  automatisch gepubliceerd.

## Waarom is dit handig?
- Je moet niet telkens zelf dezelfde stappen herhalen
- Minder kans dat je iets vergeet of fout doet
- Je merkt snel of iets breekt
- Elke build gebeurt op dezelfde, consistente manier

## Hoe ik dit heb aangepakt
Voor dit project heb ik een GitHub Actions workflow gemaakt die automatisch 
mijn Docker image bouwt en publiceert naar GitHub Packages, telkens als ik 
iets push naar main.

Kort samengevat doet de workflow dit:
1. Haalt mijn code op
2. Logt in bij GitHub Container Registry
3. Bouwt de image op basis van mijn dockerfile
4. Publiceert de image naar GitHub Packages

<img width="1026" height="785" alt="image" src="https://github.com/user-attachments/assets/041f3279-a7cd-4d91-a350-4e41e0618550" />


Hieronder zie je dat de workflow succesvol gelopen heeft:

<img width="2047" height="924" alt="image" src="https://github.com/user-attachments/assets/016d708f-e1d7-449f-ba91-5530b144cb49" />


En het eindresultaat, de gepubliceerde package:

<img width="2028" height="1055" alt="image" src="https://github.com/user-attachments/assets/d8bd1d59-7d11-40fc-8b84-2288568ff00a" />
