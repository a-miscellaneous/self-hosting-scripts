# Traefik

A simple reverse proxy setup to automatically manage SSL using `httpchallenge` and easily create and route to subdomains for other docker-compose stacks.

## Setup
1. Clone the repository and navigate to the `traefik` directory.
2. Create a `.env` file in the `traefik` directory with the following content, replacing the values with your own:
```
MAIN_DOMAIN=your_domain_name
USER_AUTH=your_username:your_password
```
`USER_AUTH` is used for basic authentication on the Traefik dashboard, you can choose any username and password you like and then generate the token using `htpasswd` from `apache2-utils`: 

`htpasswd -nb username "password" | sed -e 's/\$/\$\$/g'`

3. Run `docker-compose up --build -d` to start the Traefik container.


### Accessing the Dashboard
You can access the Traefik dashboard at `http://dashboard.MAIN_DOMAIN` using the username and password you set in the `.env` file.

## Implementation Details
- Traefik is configured to use `httpchallenge` for automatic SSL certificate management. Feel free to change this to use a DNS challenge if needed.
- The Traefik dashboard is protected with basic authentication to prevent unauthorized access.
- Each application has a choice of using either HTTPS (`websecure`) or HTTP (`web`) entrypoints, depending on your needs.
- Optionally you can add default security headers as a middleware.



## Adding New Applications
Traefik handles requests by intercepting them and forwarding them through the docker network (`traefik_proxy` in our case). 

When adding new applications, make sure to label them correctly. Here is an example of how to label a new service in its `docker-compose.yml` file:

```yaml
services:
  whoami:
    image: traefik/whoami
    container_name: whoami
    restart: unless-stopped
    
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.whoami.entrypoints=websecure"
      - "traefik.http.routers.whoami.rule=Host(`whoami.${MAIN_DOMAIN}`)"

    networks:
      - traefik_proxy

networks:
  traefik_proxy:
    external: true
```

Of note:
- Enable Traefik for the service with `traefik.enable=true`.
- Ensure that the service is connected to the `traefik_proxy` network.
- Adjust the `Host` rule to match the desired subdomain for your application.
- Choose the appropriate entrypoint (`websecure` for HTTPS or `web` for HTTP) based on your requirements.
- If your service interacts with more than one port, define the exact port you want to route to with `"traefik.http.services.portainer.loadbalancer.server.port=YOUT_PORT"`


## Detaching from the Traefik Network
If you do not want a service to route through Traefik, simply omit the `traefik_proxy` network from the service definition and do not add any Traefik labels. The service will then run independently without being accessible via Traefik. Optionally expose the ports you need directly using:
```yaml
service_name:
    ports:
        - 8080:80
```
