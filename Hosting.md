You should not trust that I keep my website up indefinitely. If I were to take it down someday you could lose access to your accounts.

## Github Pages
Because the site is static, it can easily be hosted on [Github Pages](https://pages.github.com/). Clone the repository, and go to Settings > Pages and deploy from `/docs`. 

## Docker
The [nginx](https://www.nginx.com/) Docker image can be found [here](https://hub.docker.com/_/nginx). Use it with

```docker run --name passbirb -v ./docs/:/usr/share/nginx/html:ro -d -p 8080:80 nginx```

And then navigate to `http://localhost:8080` to see the service. Alternatively, you can use docker-compose with a file like

```yaml
version: "3"

services:
    passbirb:
        image: nginx
        ports:
            - 8080:80
        volumes:
            - ./docs:/usr/share/nginx/html
```