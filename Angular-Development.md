## Proxy 
This is the webpack dev server proxy - configuration is forwarded to it, which in turn uses `http-proxy-middleware` node package.
See 
* https://webpack.js.org/configuration/dev-server/#devserverproxy
* https://github.com/chimurai/http-proxy-middleware

Use the `--verbose` Angular CLI option to get logging. eg Nx.dev `project.json`:

```
      "options": {
        "browserTarget": "umc-aspects:build:en",
        "proxyConfig": "apps/umc-aspects/proxy.conf.json",
        "verbose": true
      }
```

Note you can also supply JS file.

Eg. proxy.conf.json:

```

{
  "/api": {
    "target": "http://localhost:3333",
    "secure": false,
    "logger": "console",
    "logLevel": "debug"
  }
}

```

Logging will show in terminal serving the UI like:

```
  [webpack-dev-server] [HPM] GET /api/v1/users -> http://localhost:3333
```

NB. Chrome network tab will show the original URLs requested - redirection happens webpack dev server side