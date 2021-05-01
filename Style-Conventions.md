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
While there is technically nothing wrong with doing it this way it does look a bit clunky.  A Path alias would make it much cleaner, i.e: 
```javascript
import UiFragment from '@Components/UiFragment'
```
Now `@Components` points to `../../Components` and the new path alias can be used anywhere in the app, it's no longer a relative path. 