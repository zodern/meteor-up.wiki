Welcome to the meteor-up wiki!

## mup.js format
`````
module.exports = {
    servers: {
        one: {
            host:       '192.168.0.1',
            username:   'username',
            password:   'secret', // or leave blank for authenticate from ssh-agent
            pem:        '/fullpath/to/you_key.pem' // or leave blank for authenticate from ssh-agent
        }
    },

    meteor: {
        name: 'appname',
        path: '/Applications/MAMP/htdocs/paisano-app-13',
        servers: {
            one: {
                host:       '192.168.0.1',
                username:   'root'
            },
        },
        env: {
            PORT: 80, // optional, defaults to 80
            ROOT_URL: 'http://www.domain.co',
            MONGO_URL: 'mongodb://your:mongo@domain.co',
            MONGO_OPLOG_URL: 'mongodb://oplogUser:mongo@domain.co'
        },
        ssl: { // Optional
            crt: '/fullpath/to/fullchain.pem',
            key: '/fullpath/to/privkey.pem',
            port: 443
        },
        logs: { //optional
             driver: 'syslog',
             opts: {
                 url:'udp://syslogserverurl.com:1234'
             }
        },
        // dockerImage: 'madushan1000/meteord-test', //optional, if you know what you're doing
        deployCheckWaitTime: 120 //default 10, if you're having issues try increasing this value up to 600
    },
    mongo: { //optional
        oplog: true,
        port: 27017,
        servers: {
            one: {},
        },
    },
};
````

## Setup server
After creating and filling this file you can setup your server with
```
mup setup
```
## Deploy app
The you can deploy your meteor app with
```
mup deploy
```