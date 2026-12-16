# 📚 {{project_name.titleCase()}}

This website is built using [Docusaurus 2](https://docusaurus.io/), a modern static website generator.

### ⚙️ Installation

```
$ npm install
```

The included `.npmrc` sets `min-release-age=1`, so npm only installs package versions that were published at least one day ago. This setting needs npm 11.10.0 or later, which ships with Node.js 24 and later. Older npm versions ignore it.

### 🧑‍💻 Local Development

```
$ npm start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

### 📦 Build

```
$ npm build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

### ☁️ Deployment

Using SSH:

```
$ USE_SSH=true yarn deploy
```

Not using SSH:

```
$ GIT_USER=<Your GitHub username> yarn deploy
```

If you are using GitHub pages for hosting, this command is a convenient way to build the website and push to the `gh-pages` branch.
