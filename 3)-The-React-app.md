## The entry point

- src/main.js: startup
- src/panel/app_panel.js (initialize the map, render RootComponent)

## The Map

The map is created and managed from src/adapters/scene.js

## The code structure

- src/adapters: JS scripts used by React components
- src/components: sub-components useable by different panels
- src/hooks: React hooks useable by different panels
- src/libs: helper scripts
- src/mapbox: Mapbox plug-in scripts
- src/modals: Modals that can appear above the whole app (attached/detached on-the fly in a separate React root)
- src/panel: All the elements rendered on top of the map
- src/scss: SCSS stylesheets
- node_modules/@qwant/qwant-ponents: Design components shared with Qwant Search and published on npm

## The configuration files
- .env files at the root of the project
- YML files in /config/
- Custom server configs for de / plive / prod instances (see Gitlab)

## Routing

See: https://github.com/Qwant/erdapfel/blob/master/docs/src/routing.md

## PS:

a bit of clean-up could be done:
- src/adapters vs. src/libs
- js scripts in src/panel to move elsewhere
- old files / folders at the root of the projects (bench, dev, docs, some local_modules, ...)