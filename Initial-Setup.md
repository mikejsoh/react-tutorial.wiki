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

### Install live-server
`yarn global add live-server`


# Running Live Server (live-server)
### Start live-server
`live-server public/`

# Installing Babel
```
yarn global add babel-cli@6.24.1
babel --version
```

# Setup Project to use yarn
```
yarn init
```

### Install yarn dependencies
```
yarn add babel-preset-react@6.24.1 babel-preset-env@1.5.2
```