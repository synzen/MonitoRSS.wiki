These are general instructions on how to get the web UI up and running. Steps may vary depending on what other tools you may want to use. If you're using a reverse proxy, **make sure it's not decoding request URIs**. For apache, see [here](https://stackoverflow.com/questions/4390436/need-to-allow-encoded-slashes-on-apache). For nginx, see [here](https://serverfault.com/questions/459369/disabling-url-decoding-in-nginx-proxy).

Note that MongoDB and Redis are **required**.

Note that **dev branch does not currently work with the web interface since it is a major rewrite - see https://github.com/synzen/Discord.RSS/projects/6 for progress**

# Setup

1. Run `cd web && npm install`. This shouldn't be necessary since it should be automatically done after using `npm install`, but if it complains about missing dependencies, be sure to do this.
2. Install Redis, and if it's not installed locally, set `config.database.redis` to your Redis URI. More instructions on how to install Redis can be found [here](https://github.com/synzen/Discord.RSS/issues/95) if you choose not to install it locally.

## HTTP
3. Set `config.web.enabled` to `true`.
4. Set `config.web.sessionSecret` to a random string. See [here](https://martinfowler.com/articles/session-secret.html#WhatIsASessionSecret) for the importance of your session secret.
5. Set `config.web.port` to whatever number for your HTTP port.
6. Set `config.web.redirectUri` to your domain with `/authorize` appended. For example, `http://www.website.com/authorize`.
    * If you don't have a domain, set to `http://local_ip:port`, replacing `local_ip` with your local ip and `port` with what you set `config.web.port` to.
    * Exchange `http` for `https` if you want (only if you're using HTTPS). 
7. Add the same `config.web.redirectUri` to your bot application at [Discord Developers](https://discordapp.com/developers/applications/) in the OAuth 2 section.
8. Set `config.web.clientId` to your application ID retrieved from [Discord Developers](https://discordapp.com/developers/applications/).
9. Set `config.web.clientSecret` to your application secret retrieved from [Discord Developers](https://discordapp.com/developers/applications/).

## HTTPS (Optional)
10. Set `config.web.https.enabled` to `true`.
11. Set your `config.web.https.privateKey`, `config.web.https.certificate` and `config.web.https.chain` paths to the relevant files.

# Access

Go to `http://localhost:port` where `port` is what you set `config.web.port` to. If HTTPS is enabled, all requests are redirected to `https://`.