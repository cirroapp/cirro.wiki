Providers are Cirro's way of storing, fetching and managing data, including posts, comments and user accounts. In order to be modular and allow for use of more than one database, Cirro supports most databases, through the form of "Providers".  

Each provider follows the CRUD pattern and has a set of functions: `set`, `has`, `count`, `update`, `delete`, `get` and `find`. Creating a provider and using it is easy as well - just make a new file, customize it to use the required database as needed, and set Cirro to use it in the config.

## Available providers
- [In-memory](https://github.com/cirroapp/cirro/blob/master/providers/Memory.js) by [ThatTonybo](https://github.com/ThatTonybo)
  - Non-persistent, in-memory provider designed to be an __example only__. Do not use in a development or production environment.  
- [RethinkDB](https://github.com/cirroapp/cirro/blob/master/providers/RethinkDB.js) by [ThatTonybo](https://github.com/ThatTonybo)
  - A provider for RethinkDB, depends on the `rethinkdbdash` wrapper (`npm i rethinkdbdash`), requires `host`, `port` and `db` in the `database` config option.  
- [MongoDB](https://github.com/cirroapp/cirro/blob/master/providers/MongoDB.js) by [DetectiveHuman](https://github.com/DetectiveHuman)
  - A provider for RethinkDB, depends on the `mongodb` wrapper (`npm i mongodb`), requires `url` in the `database` config option.  

## Installing and using providers
To install a provider, move it from the `/providers` folder to the `/src/providers` folder. Then, in your config, set the `provider` option to the file name of the provider you've just copied in.  

If the provider you're using requires any additional settings (such as port, username, etc.) you can provide them by adding them to the `database` option in the config.

## Creating a provider
If you'd like to create your own provider for Cirro, for personal use or for one that hasn't been made yet, feel free! Take a look at the [in-memory](https://github.com/cirroapp/cirro/blob/master/providers/Memory.js) provider for an example, and modify it as needed.  

To submit your provider to the repository, fork the repo and make a pull request to add it. All providers that are submitted must:
- not already exist or have an existing provider for them;
- follow the existing code style as much as possible;
- make use of single quotes and semicolons.  

Any submitted providers that do not follow these will be denied.