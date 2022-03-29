## How to use

These are just guidelines.

### Vue 2

Add it to your Vue 2 project:

`git submodule add --branch vue-lib https://github.com/CDH-DevTeam/GUITemplate.git lib/GUITemplate`

Configure Vue:

`vue.config.js`:

```js
module.exports = {
  configureWebpack: {
    resolve: {
      alias: {
        "@gui": path.resolve(__dirname, "lib/GUITemplate/"),
      },
    },
  },
};
```

`src/main.js`:

```js
import Vue from "vue";
import cdhGui from "@gui/src/main";
Vue.use(cdhGui);
```

`src/App.js`:

```js
<script>
import "@gui/src/assets/css/base.css";
</script>
```

`jsconfig.json`

```json
{
  "include": ["src/**/*", "lib/**/*"],
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "@gui/*": ["./lib/GUITemplate/*"]
    }
  }
}
```

The lib is now included as a _Git submodule_, "pinned" at a specific commit. To checkout the specified commit:

```sh
git submodule update
```

To update to the latest pushed commit:

```sh
git submodule update --remote
```

This update then needs to be committed in turn to the containing repo.