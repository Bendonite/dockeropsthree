# My containerized dev environment

I used my own project, a simple web page called hello-page (`bendonite/hello` on Docker Hub).

Before, I had to rebuild the image every time I changed the page. Now I use Docker Compose for development:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - 127.0.0.1:8081:80
    volumes:
      - ./site:/usr/share/nginx/html:ro
```

The `site` folder is bind mounted into the nginx container, so I can edit the page and see the changes by refreshing the browser. I don't need nginx installed on my computer, and the port is only open to my own machine.

Start it with `docker compose up -d`, open http://localhost:8081 and stop it with `docker compose down`.

The Dockerfile is still used to build the finished image for Docker Hub.