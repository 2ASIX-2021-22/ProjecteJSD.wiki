### Descargar el repositori del github per instal·lar la app.

Un cop descarregat el projecte del github.
`git clone git@github.com:2ASIX-2021-22/ProjecteJSD.git`

### API Shodan
- Crear un compte en [**Shodan**](https://account.shodan.io/login)
- Un cop creat el compte de shodan, a l'apartat [**Account**](https://account.shodan.io/) està la API de Shodan.
- Al executar el `main.py` i selecciona la opcio del API Shodan ja demana la API del compte creat.

### API TheHarvester

### API Telegram
### Credentials Osintgram


### Automatització de instal·lació de recursos

Tenim un script al projecte anomenat: **scriptexecuciodocker.sh**

Que fa l'script?

* Automatiitza l'actualització del sistema
`sudo apt update`

* Instal·la els tres paquets de docker
`sudo apt install docker docker.io docker-compose`
* Construeix l'App
`sudo docker build -t {name_app} /path/to/Dockerfile`
* Mostra les imatges que tenim
`sudo docker images`
* Arranca l'App
`sudo docker run -it app`

Tenim un fitxer al projecte anomenat: **Dockerfile**

Quan s'executa?
S'executa quant és contruiex l'App
Que fa?
Crea una imatge de Docker que executara les comandes que conte en el Dockerfile.
* Utilitza la imatge python 3. `FROM python:3`
* Crear la carpeta. `RUN mkdir /app`
* Indica el directori de treball del. `WORKDIR /app`
* Copia tot el contingut de la carpeta i el pega a la carpeta indicada de la imatge. ``
* Actualitza els repositoris. `RUN apt update -y`
* Instal·la els seguents packets. 

`RUN apt install sudo -y`

`RUN apt install p7zip-full`

`RUN apt install libncurses5-dev`

`RUN apt install nmap -y`

`RUN apt install python3-nmap -y`
* Instal·la les dependencies de l'App. 

`RUN pip3 install -r requirements.txt`

`RUN pip3 install nmap`

`RUN pip3 install python3-nmap`
* Executa l'App. `CMD [ "python3", "./main.py" ]`





