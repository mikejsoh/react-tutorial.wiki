# Environment Setup MacOS

### Check if nodejs is installed using brew

`brew list`

### Check if yarn is installed using npm

`npm list -g --depth=0`

### Install nodejs and yarn
```
brew install node
node --version

npm install -g yarn
yarn --version
```



# Running the project (live-server and babel)
### Install live-server
`yarn global add live-server`

### Start live-server
`live-server public/`

### Installing Babel
```
yarn global add babel-cli@6.24.1
babel --version
```

### Setup project to use yarn
```
yarn init
```

### Install yarn babel dependencies
```
yarn add babel-preset-react@6.24.1 babel-preset-env@1.5.2
```

### Setting up babel to compile our code automatically

```
babel src/app.js --out-file=public/scripts/app.js --presets=env,react --watch
```

# Other
If node_modules folder does not exist run the following command:
`yarn install`