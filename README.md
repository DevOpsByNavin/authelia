# What is Authealia

Authelia is an open-source, lightweight authentication and authorization server that provides multi-factor authentication (MFA) and single sign-on (SSO) for web applications via a web portal.  It acts as a companion to reverse proxies like Traefik, Nginx, enforcing access control policies by allowing, denying, or redirecting requests based on user identity and permissions.


# Configuration

First make sure you create necessary files and folders as show.

```bash
navin@ubuntu-server:~/infra/authelia$ tree
.
├── config
│   ├── configuration.yml
│   ├── notification.txt
│   └── users_database.yaml
├── data
│   └── db.sqlite3
├── docker-compose.yaml
└── secrets
    ├── jwt_secret
    ├── session_secret
    └── storage_encryption_key

4 directories, 8 files
```

Let's go through each file one by one to understand their purpose:

- `config`
    - `configuration.yml`  
        Main configuration file for Authelia.

    - `notificaton.txt`
        Fake email inbox to receive mail triggered on password reset. It is often replace with actual SMTP server to receive mail.

    - `users_database.yaml`  
        It is a local user directory which contains info about users, hashed password, email address, groups, etc. In production grade it is replace with an authentication backend like LDAP, Active Diretory.

- `docker-compose.yaml`  
    It tells Docker how to run Authelia.

- `data`
    - `db.sqlite3`  
        Used for persistant data storage. Authelia use this database to store info like active user session, 2FA, OIDC data, etc.

- `secrets`
    - `jwt_secret`: Used to sign a JSON web token.
    - `session_secret`: Encrypt session cookie stored on users browser.
    - `storage_encryption_key`: used to encrypt data inside `db.sqlite3` like TOTP seeds.

## Secrets 

Authelia needs three random secrets text for security and encryption purpose.

Use given command to generate secrets and place it unders `secrets` directory files.

```bash
docker run --rm authelia/authelia:latest authelia crypto rand --length 64 --charset alphanumeric
```

## Authelia Configuration

We need to configure two main file: `config/configuration.yml` and `config/users_database.yaml`. 

1. **`config/users_database.yaml`**

    Authelia uses hashed Argons2 password for user verification. So genrate it first.

    ```bash
    docker run --rm -it authelia/authelia:latest authelia crypto hash generate argon2
    ```

    Enter your password and it's gonna create a argon2 hashed password.

    Use this template config file to create your own.

    ```bash
    curl https://raw.githubusercontent.com/authelia/authelia/refs/heads/master/internal/authentication/users_database.template.yml
    ```

    ```yaml
    users:
      admin:
        displayName: "Admin User"
        password: "$argon2id$v=19$m=32768,t=1,p=8$eUhVT1dQa082YVk2VUhDMQ$E8QI4jHbUBt3EdsU1NFDu4Bq5jObKNx7nBKSn1EYQxk"  # Password is 'authelia'
        email: contact@email.me
        groups:
          - admins
    ```

2. **`config/configuration.yml`**

    This files defins the core behaviour of Authelia.

    You can get template file to start working on.

    ```bash
    curl https://raw.githubusercontent.com/authelia/authelia/refs/heads/master/examples/compose/local/authelia/configuration.yml
    ```

    ```yaml
    theme: auto

    server: 
      address: 'tcp://:9091'

    log: 
      level: 'info'

    totp:
      issuer: 'authelia.com'

    authentication_backend:
      file:
        path: '/config/users_database.yaml'

    access_control:
      default_policy: 'deny'
      rules:
        - domain: 'pdf.example.com'
          policy: 'one_factor'

    session:
      cookies:
        - name: 'authelia_session'
          domain: 'example.com'
          authelia_url: 'https://auth.example.com'
          expiration: '1 hour'
          inactivity: '10 minutes'
          default_redirection_url:  'https://example.com'

    regulation:
      max_retries: 3
      find_time: '2 minutes'
      ban_time: '5 minutes'

    storage: 
      local: 
        path: '/data/db.sqlite3'

    notifier:
      filesystem:
        filename: '/config/notification.txt'
    ```

    > Note: We have not provided any secrets config, because we gonna later directly attach it through docker volume.

## Docker Authelia service

```yaml
services:
  authelia:
    image: authelia/authelia:4.39.16
    restart: unless-stopped
    volumes:
      - ./config:/config
      - ./secrets:/secrets:ro
      - ./data:/data
    environment:
      AUTHELIA_SESSION_SECRET_FILE: /secrets/session_secret
      AUTHELIA_STORAGE_ENCRYPTION_KEY_FILE: /secrets/storage_encryption_key
      AUTHELIA_IDENTITY_VALIDATION_RESET_PASSWORD_JWT_SECRET_FILE: /secrets/jwt_secret
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.authelia.rule=Host(`auth.${DOMAIN}`)"
      - "traefik.http.routers.authelia.entrypoints=websecure"
      - "traefik.http.services.authelia.loadbalancer.server.port=9091"
      - "traefik.http.middlewares.authelia.forwardauth.address=http://authelia:9091/api/authz/forward-auth"
      - "traefik.http.middlewares.authelia.forwardauth.trustForwardHeader=true"
      - "traefik.http.middlewares.authelia.forwardauth.authResponseHeaders=Remote-User,Remote-Groups,Remote-Name,Remote-Email"

    networks:
      - traefik-proxy

networks:
  traefik-proxy:
    external: true
```

> You must have a subdomain dedicated to Authelia authentication like `auth.example.com`.

## Adding middleware to web service

Now the Authelia middleware service can be injected to any docker containers through a simple label config.

```yaml
- "traefik.http.routers.my-app.middlewares=authelia@docker"
```

Now that container will be protected by Authelia SSO.

![authelia-interface](assets/authelia-interface.png)