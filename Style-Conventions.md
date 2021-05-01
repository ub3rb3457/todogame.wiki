Directory Structure
===========================
pretty basic create-react-app structure with an express server back-end and a json-server instance powering the api implementation
```
api
 |_db.json 
client
 |_node_modules
 |_public
 |_src
   |_Components
   |_hooks
   |_Pages
   |_Reducers
   |_Stores
   |_stories
node_modules
server.js
```

Import Order
===============================
React, and other modules exported from react, should be imported first, followed by third-party modules and Internal modules should be imported last, i.e:
```javascript
import {useMemo} from 'react'
import { CircularProgress } from '@material-ui/core/CircularProgress'
import MyComponent from '@Components/MyComponent'
```

Config Overrides
===============================
Create-React-App is a great way for beginners and more experienced programmers to leverage a lot of really powerful tools without drowning in technical docs and configuration files.  But there are 2 sides to every coin, and as nice as it is to not be bogged down by all that configurat-ing, some instances will inevitably call for rolling up our sleeves, popping the hood, and getting our hands dirty.  Path aliases are one such scenario, consider the following statement:
```javascript
import UiFragment from '../../Components/UiFragment'
```
While there is technically nothing wrong with doing it this way it does look a bit clunky, especially if you have to use this particular path frequently across your application - a path alias would make it much cleaner, i.e: 
```javascript
import UiFragment from '@Components/UiFragment'
```
Now `@Components` points to `../../Components` and the new path alias can be used anywhere in the app as it's no longer a relative path. 
This functionality is only accessible by making changes to your WebPack configuration.  This can be done a few different ways, but we are going to avoid the method that uses the "eject" script.  Letting loose the snarling beasts that C-R-A has been protecting you from cannot be undone.  The other option involves installing a couple packages:
`npm install react-app-rewired --D && npm install customize-cra --s`
In the "**scripts**" section of your project's `package.json`, replace the references to react-scripts with react-app-wired:
```json
"scripts": {
    "start": "react-app-rewired start",
    "build": "react-app-rewired build",
    "test": "react-app-rewired test",
    "eject": "react-app-rewired eject"
}
```
Finally, create a file at the root of your project name it `config-overrides.js` and add the following code:
```javascript
const {override, addWebpackAlias} = require('customize-cra')
const path = require('path')
const resolvePath = (location) => { return path.resolve(__dirname,`./src/${location}`) }
module.exports = override(
    addWebpackAlias({
        ['@Components'] : resolvePath('Components'),
        ['@hooks']      : resolvePath('hooks'),
        ['@Utils']      : resolvePath('Utilities'),
        ['@Stores']     : resolvePath('Stores'),
        ['@Reducers']   : resolvePath('Reducers')
    })
)
```