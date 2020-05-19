## 1. How to integrate [Red Hat Customer Portal](https://access.redhat.com) chrome framework?

There has 3 snippets you should use

* head
* header
* footer

In order to fetch those snippets by user's language. we also provide the `init` snippet to handle it.

* init/index.html
```html
<!--#if expr="v('HTTP_COOKIE') =~ /rh_locale=(en|ja|ko|zh_CN)/ && $1 =~/(.*)/" -->
  <!--#set var="locale" value="$0" -->
<!--#else -->
  <!--#set var="locale" value="en" -->
<!--#endif -->

```

Here's the **HTML Template**

```html
<!DOCTYPE html>
<html class="no-js nimbus">
   <head>
       <!--#include virtual="/.include/init/index.html" -->
       <!--#include virtual="/.include/chrome/head/$locale/head.html" -->
       <!-- put YOUR_HEAD_CONTENT here -->
   </head>
   <body>
      <!--#include virtual="/.include/chrome/header/$locale/header.html" -->
      <div class="YOUR_APP_NAME_CLASS">
          <!-- put YOUR_CONTENT_HERE -->
      </div>
      <!--#include virtual="/.include/chrome/footer/$locale/footer.html" -->
   </body>
</html>
```
## 2. `head`, `header`, `footer` can not display in the SPA which created by [CRA](https://create-react-app.dev/)

The [SSI](https://httpd.apache.org/docs/2.4/howto/ssi.html) is using [HTML comment tag](https://www.w3schools.com/tags/tag_comment.asp), All comment tag will be removed when [html-webpack-plugin](https://github.com/jantimon/html-webpack-plugin) is using `production` mode ([source code](https://github.com/facebook/create-react-app/blob/d2f813f8897ffcd2f0b0d2da75d0c44924c92f4d/packages/react-scripts/config/webpack.config.js#L572))

So you have to custom your webpack config
There have 2 options now.

1. Eject your project. ( **Not Recommend** )
2. Use [react-app-rewired](https://github.com/timarney/react-app-rewired) to overwrite your webpack config

#### 1) Install `react-app-rewired`
  ```shell
  # or yarn add -D react-app-rewired

  npm install -D react-app-rewired
  ```
#### 2) Put `config-overrides.js` in your project root path
```javascript
const HtmlWebpackPlugin = require("html-webpack-plugin");

const replacePlugin = (plugins, nameMatcher, newPlugin) => {
  const pluginIndex = plugins.findIndex(plugin => {
    return (
      plugin.constructor &&
      plugin.constructor.name &&
      nameMatcher(plugin.constructor.name)
    );
  });

  if (pluginIndex === -1) {
    return plugins;
  }

  const nextPlugins = plugins
    .slice(0, pluginIndex)
    .concat(newPlugin)
    .concat(plugins.slice(pluginIndex + 1));
  return nextPlugins;
};

module.exports = {
  webpack: function(config, env) {
    const htmlPlugin = new HtmlWebpackPlugin(
      Object.assign(
        {},
        {
          inject: true,
          template: "public/index.html"
        },
        env === "production"
          ? {
              minify: {
                removeComments: false,
                collapseWhitespace: true,
                removeRedundantAttributes: true,
                useShortDoctype: true,
                removeEmptyAttributes: true,
                removeStyleLinkTypeAttributes: true,
                keepClosingSlash: true,
                minifyJS: true,
                minifyCSS: true,
                minifyURLs: true
              }
            }
          : undefined
      )
    );
    config.plugins = replacePlugin(
      config.plugins,
      name => /HtmlWebpackPlugin/i.test(name),
      htmlPlugin
    );
    return config;
  }
};

```
#### 3) Update `scripts` in `package.json`
```diff
  /* package.json */

  "scripts": {
-   "start": "react-scripts start",
+   "start": "react-app-rewired start",
-   "build": "react-scripts build",
+   "build": "react-app-rewired build",
-   "test": "react-scripts test --env=jsdom",
+   "test": "react-app-rewired test --env=jsdom",
    "eject": "react-scripts eject"
}
```



