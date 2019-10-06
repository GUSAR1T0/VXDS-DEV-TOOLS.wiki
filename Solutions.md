- Resolve '@' issue (for JB apps) - set up webpack configuration file as `<path to JS project>/node_modules/@vue/cli-service/webpack.config.js` in **Préférences** -> **Languages & Frameworks** -> **JavaScript** -> **Webpack**

- Start Vue.js application with another port:
1. `npm run serve -- --port 3000`
2. `PORT=3000 npm run serve`
3. `vue.config.js` -> `devServer: { port: 3000 }`

- Namespaces / packages:
1. `store.vxdesign.devtools` - Java
2. `VXDesign.Store.DevTools` - C#

- Skip ESLINT warnings: `// eslint-disable-next-line no-unused-vars`