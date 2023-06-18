# 1. Pridobitev projekta

Prenesemo GitHub repository na lokalno napravo z uporabo git clone.

# 2. Namestitev okolja 

Ustvari virtualno okolje:

$ python3 -m venv .venv


Aktiviraj virtualno okolje:

$ source .venv/bin/activate


Namesti potrebne knjižnice:

$ pip install -r ./Project/requirements.txt

# 3. Zagon projekta

Premaknemo se v mapo System:

$ cd System

Začnemo docker z:

$ docker-compose up -d

Potem se premaknemo v mapo Project z:

$ cd ..

$ cd Project






