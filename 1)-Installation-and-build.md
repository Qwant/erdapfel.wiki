## Clone the project


- Clone the Erdapfel repository from Github: https://github.com/Qwant/erdapfel

- Add a `.env` file in the root folder to set up the environment variables.

- TODO: (include example env file here)

- The default env file is for Github contributors, and contains values useable by any contributor (prod's API + demo Mapbox token).

- The business env files (dev, plive, prod) are available on [Gitlab](https://confluence.qwant.ninja/confluence/display/QMaps/Variables+d%27environnement+erdapfel), and are only useable by Qwant's employees.


## Build the project

- Open a terminal (on Windows 10, use WSL2):

```
> npm install 
> npm run start
```

- Open a second terminal:

```
> npm run build
```
- A local instance of Qwant Maps is available at this URL: http://localhost:3000/


## FAQ

**How to make a "dev" build?**

With code watcher:

```
> npm run watch  # to make a "dev" build + enable the code watcher
```

Without code watcher:

```
> webpack --config build/webpack.config.js --mode=development
```

More generally, you can see all the available scripts in package.json


**How to fix end-of-line errors on the whole project?**

```
> npm run prettier:write
```

It will also prettify/lint the source code that hasn't been pushed yet