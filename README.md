# Basic Auth Proxy 🔐

This is a basic example on how to setup a basic auth reverse proxy for your private services on [Sliplane](https://sliplane.io)

## Setup

The easiest and preferred way to use this proxy is to pull and run the pre-built Docker image:

```
ghcr.io/sliplane/basic-auth-proxy:main
```

Replace the environment variables with your own values:

```
PORT=8080 # dont change this
HTTP_BASIC_AUTH_USER=yourusername
HTTP_BASIC_AUTH_PASSWORD=yourpassword
PRIVATE_WEBSITE_URL=the-url-of-your-private-service, including protocol and port
```

Then deploy the service to Sliplane, as a public HTTP service. Set the health check path to `/health` and the following environment variables (make sure to replace the values with your own):


Deploy your service!

Congratulations! You have now setup a basic auth reverse proxy for your private service :)

After opening the URL of your new auth proxy service you should be prompted to enter your username and password that you defined in the environment variables.

<img src="screenshot.png" width="400">

**If you need any help, feel free to open an issue or through our support chat on [Sliplane](https://sliplane.io).**
