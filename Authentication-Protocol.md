# Authentication Protocol

## How it works?
Basically authentication protocol works by sending a GET request to your host server where your server will process it and return an authenticated URL in json format. The URL itself is set when the first time you mint your file ("Download URL") and cannot be changed after it being submitted and confirmed by the network. The process itself will be executed on the cloud before being sent to client window session.

### The request
`curl -XGET -H 'x-filemoney-token: YOUR_AUTHENTICATION_TOKEN' -H 'x-wallet-address: 0xUSER_WALLET_ADDRESS' -H 'accept: application/json' 'https://YOUR_DOWNLOAD_URL'`. You should enable CORS request originating from *.file.money because test download function still run on browser session.

### Expected return
`{
 "authenticated_url": "https://your_authenticated_url_to_your_file?p1=params_1&p2=params_2"
}`

you may set the authenticated_url to be valid for certain amount of time before being expired according to your own likings, but you may take file size and your user average internet speed into account before doing so.

This action will be executed every time user download your file either on the first time or any other time when user request it.The system will check for ownership from the blockchain before forwarding user request. More info on monetization can be found [here](https://github.com/julianrichie/file.money/wiki/Monetization)