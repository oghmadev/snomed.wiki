## Prerequisites
* Docker
* Docker-compose

## First time setup

### API Passphrase settings

Create a file in `app/config' and call it 'local.env.js'. Include the following code in it:
```
'use strict'

module.exports = {
  API_PASSPHRASE: 'PUT_API_PASSPHRASE_HERE',
  verification: {user: 'USER_HERE', iat: ISSUED_AT_TIMESTAMP_HERE}
}
```
### Docker setup
Run the following command on a terminal ```./start.sh -i```

## Running the project

Start the application running ```./start.sh -s```

## Initialize DB
1. Go to `bin` directory.
2. Place the SNOMED CT files under `init/data` (get the files from google drive)
3. Run `./loadDatabase.sh`

## Manage containers

### Update node dependencies

To update/download node dependencies run ```./start.sh -u```


### Delete/Stop containers

To delete/stop project containers run ```./start.sh -d```


### Build the project

To build the project run ```./start.sh -b```