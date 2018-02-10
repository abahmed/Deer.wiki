**Deer** 🦌 is a project to develop a modern 🌟, fast 🚀, beautiful note taking 📝 app.

#### Currently, **Deer** relies on modern frameworks
* [Node.js](https://nodejs.org/en/) (JavaScript runtime environment)
* [Electron](https://github.com/electron/electron) (Build cross platform desktop app)
* [React](https://github.com/facebook/react) (Building UI)
* [Webpack](https://github.com/webpack/webpack) (Transpile and Bundle)

#### Code layout
```text
├─ Deer
	├─ main.js (Electron’s main)
	├─ package.json (Node.js configuration file)
	├─ webpack.config.js (Webpack configuration file)
	├─ __tests__
		├─ unit tests
	├─ public/
		├─ index.html (Application page)
	├─ app/
		├─ App.jsx (React main)
		├─ entry.js (App entry)
		├─ styles/
		├─ components/
			├─ component 1
			├─ …
		├─ styles/
			├─ …css
		├─ assets/
			├─ images/
			├─ … fonts, sounds
```

There are file(s) or directories 📁 generated from building and install dependancies process like _**node_modules, build, etc**_