| Issue | Solution(s) |
| :--- | :--- |
| 1. Packages and namespace definition | - **Java**: `store.vxdesign.devtools`<br>- **C#**: `VXDesign.Store.DevTools` |
| 2. JetBrains apps don't see path "@" in JS files | Add webpack configuration file as `<path to JS project>/node_modules/@vue/cli-service/webpack.config.js` in **Préférences** -> **Languages & Frameworks** -> **JavaScript** -> **Webpack** |
| 3. How to launch Vue.js application with another port? | 1. `npm run serve -- --port 3000`<br>2. `PORT=3000 npm run serve`<br>3. `vue.config.js` -> `devServer: { port: 3000 }` |
| 4. How to skip ESLint warnings? | - `// eslint-disable-next-line no-unused-vars`<br>- `// eslint-disable-next-line no-console` |