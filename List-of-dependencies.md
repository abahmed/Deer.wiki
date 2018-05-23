## Development dependencies

If someone is planning on downloading and using Deer, then they probably don't want or need to download and build the external test or documentation framework that you use.
In this case, it's best to map these additional items in a **devDependencies** object.

|           Name          |  Version  |    Usage   |
| ----------------------- | --------- | ---------- |
| babel-core              | ^6.26.3   |            |
| babel-jest              | ^22.4.4   |            |
| babel-loader            | ^7.1.4    |            |
| babel-preset-env        | ^1.7.0    |            |
| babel-preset-react      | ^6.24.1   |            |
| electron-reload         | ^1.2.2    |            |
| enzyme                  | ^3.3.0    |            |
| enzyme-adapter-react-16 | ^1.1.1    |            |
| eslint                  | ^4.19.1   |            |
| eslint-config-standard  | ^11.0.0   |            |
| eslint-plugin-import    | ^2.12.0   |            |
| eslint-plugin-node      | ^6.0.1    |            |
| eslint-plugin-promise   | ^3.7.0    |            |
| eslint-plugin-react     | ^7.8.2    |            |
| eslint-plugin-standard  | ^3.1.0    |            |
| redux-logger            | ^3.0.6    |            |
| regenerator-runtime     | ^0.11.1   |            |
| webpack                 | ^4.8.3    |            |
| webpack-cli             | ^2.1.3    |            |

## Production dependencies

Those are dependencies that are essential for your software to work. If someone is planning on downloading and using Deer, they will have to download and build these dependencies.

|          Name         |    Version    |    Usage   |
| --------------------- | ------------- | ---------- |
| electron              | ^2.0.1        |            |
| electron-is-dev       | ^0.3.0        |            |
| electron-store        | ^1.3.0        |            |
| electron-window-state | ^4.1.1        |            |
| pouchdb-browser       | ^6.4.3        |            |
| prop-types            | ^15.6.1       |            |
| react                 | ^16.3.2       |            |
| react-dom             | ^16.3.2       |            |
| react-redux           | ^5.0.7        |            |
| redux                 | ^4.0.0        |            |
| redux-actions         | ^2.3.2        |            |
| reselect              | ^3.0.1        |            |
| winston               | ^2.4.2        |            |

## References

- [package.json: Specifics of npm's package.json handling](https://docs.npmjs.com/files/package.json)