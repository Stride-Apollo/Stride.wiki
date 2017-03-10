Doorheen het proces houden we een multimap bij van leeftijd --> personen.

# Stap 1: Families

1. We bepalen eerst de families mét kinderen (afgekort fmk). De leeftijden worden uit de algemene leeftijd distributie gehaald, zolang ze voldoen aan de voorwaarden.

2. Daarna bepalen we de families zonder kinderen (afgekort fzk). Voor dat we dit doen, bepalen we hoeveel de tot nu toe bekomen leeftijdverdeling afwijkt van de voorgeschreven leeftijdsverdeling. Die gegevens gebruiken we dan om leeftijden te genereren. Dit kan ook mislopen:
  * Als er te weinig kinderen zijn, kunnen we hiervoor niet corrigeren.
  * Als er te weinig volwassenen zijn maar niet genoeg personen in de fzk's kunnen we ook niet (genoeg) corrigeren.
We geven hiervoor een melding, maar gaan niet stoppen. Het kan namelijk moeilijk zijn om een perfect consistente configuratie te maken.

# Stap 2: Scholen

1. Op basis van het nodig aantal scholen per leeftijdsgroep en het gemiddeld aantal leerlingen per school, definieren we het aantal scholen per leeftijdsgroep.

2. Daarna vullen we deze scholen at random op. Het gemiddelde aantal leerlingen per school zal natuurlijk zoals gewenst zijn. De verwachte variatie in de aantallen is hetzelfde als het gemiddelde. (TODO: bewijs of zo, heb het even nagekeken met een experiment)

# Stap 3: Werk

De werkplaatsen hebben geen gemiddelde grootte, dus hiervoor gebruiken we een andere, simpelere methode. In pseudo-python:

```python
werkzoekenden = set(p for p in populatie if p.zoekt_werk)  # zoekt_werk gedefinieerd volgens config
werkplaats = 1
while len(werkzoekenden) > 0:
    # ietsje meer kans op kleine werkplaatsen, geen groot probleem
    werkplaats_grootte = random.randint(min_grootte, min(max_grootte, len(werkzoekenden)) 
    for i in range(werkplaats_grootte):
        p = werkzoekende.pop()
        p.werkplaats = werkplaats
    werkplaats += 1

```

# Stap 4: Communities

Vergelijkbaar aan de scholen. Op basis van de gemiddelde grootte en het gemiddeld aantal clusters per persoon (tussen 0 en 2) worden er een aantal clusters gemaakt, die dan random gevuld worden.
