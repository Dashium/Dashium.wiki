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

```bash```