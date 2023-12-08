Deployment:

First, create the volume that Dashium Server will use to store its database:

```bash
docker volume create dashium_data
```

Then, download and install the Dashium Server container:
```bash
docker run -d -p 8000:3000 --name dashium --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v dashium_data:/data taistudio/dashium:latest
```

----------------------------------------

Network:
```bash
docker network create dashium_network
```

Server (React):
```bash
docker run -d --name dashium_server --network dashium_network -p 8000:3000 dashium
```

API:
```bash
docker run -d --name dashium_api --network dashium_network -p 8080:8080 dashium
```

----------------------------------------

Docker Compose:
```bash
git clone https://github.com/Dashium/Dashium_Docker
cd Dashium_Docker
docker-compose up -d
```