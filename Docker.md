Pour exécuter des commandes Docker à distance, vous devez configurer Docker pour écouter sur le réseau et autoriser les connexions à distance. Voici les étapes à suivre sur les deux ordinateurs, Linux (Ubuntu) et Windows.

Sur l'ordinateur Linux (Ubuntu) :
Installer Docker sur Ubuntu :

```bash
sudo apt update
sudo apt install docker.io
```
Configurer Docker pour écouter sur le réseau :

Ouvrez le fichier de configuration Docker.
```bash
sudo nano /etc/docker/daemon.json
```
Ajoutez la configuration suivante pour permettre la connexion à distance :
```json
{
  "hosts": ["tcp://0.0.0.0:2375", "unix:///var/run/docker.sock"]
}
```
Enregistrez et fermez le fichier.
Redémarrez le service Docker :

```bash
sudo systemctl restart docker
```