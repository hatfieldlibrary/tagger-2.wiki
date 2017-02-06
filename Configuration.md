
### Environment
 
The `/server/config/environment.js` file defines the configuration for the current NODE run-time environment (development, production or test). Many of the values are defined in a credentials file.  Values defined directly inside `enviroment.js` are:
 
 * The server port.
 * The mysql host and port.
 * The server dialect (mysql or mariadb)
 * Paths to executables (e.g. convert and identify) and working directories (e.g. the image directory)
 * Whether to require OAUTH2 authentication 
 * Whether to force sync the database on startup (this will true for testing only!)
 
   
Here's an example development configuration:

```javascript
  config = {

  development: {
    app: {
      name: 'tagger'
    },
    uid: credentials.develuid,
    gid: credentials.develgid,
    port: 3333,
    mysql: {
      db: 'acomtags_development',
      user: credentials.develdbuser,
      password: credentials.develdbpassword,
      host: 'localhost',
      port: 3306,
      dialect: 'mariadb'
    },
    logLevel: 'debug',
    dbLog: console.log,
    sync: {force: false},
    useAuth: false,
    convert: '/usr/local/bin/convert',
    identify: '/usr/local/bin/identify',
    taggerImageDir: '/usr/local/taggerImages',
    googleClientId: credentials.googleClientId,
    googleClientSecret: credentials.googleClientSecret,
    googleCallback: 'http://localhost:3000/auth/google/callback',
    externalHostA: credentials.externalHostA,
    externalHostB: '', // not in use
    nodeEnv: env
  } ...
```
 
### Credentials
 
You will need to provide a `credentials.js` file. For development, the place this file in 
your home directory in the following subdirectory `etc/tagger`. In production, place the file in the root `/etc` directory, inside a tagger subdirectory, e.g. `/etc/tagger/credentials.js`.  If you need to modify the file location, see see `config/require-paths.js`.

Here's a sample config file.  Also see the sample configuration file in the project at `server/credentials/credentials.sample.js`.
 
```javascript
 'use strict';
  
  var credentials = { 
    develuid: <your system uid>,
    develgid: <your system gid>,
    develdbuser: <development database user name>,
    develdbpassword: <development database password>,
    googleClientId: <google oauth client id>,
    googleClientSecret: <google oauth client secret>,
    googleCallback: <path to google oauth callback>,
    uid: <node uid>,
    gid: <node gid>,
    user: <production database user>,
    password: <production database password>,
    productiondbhost: <production database host>,
    externalHostA: {  // This is optional path to external host.
        host: <external host name>,
        port: <external host port>,
        path: <external host api query path>
      }
  };
 
 module.exports = credentials;
```