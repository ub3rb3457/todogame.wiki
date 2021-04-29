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
   |_hooks
   |_Pages
     |_Components
node_modules
server.js
```

Import Order
===============================
React, and other modules exported from react, should be imported first, followed by third-party modules.  Internal modules should be imported last, i.e:
```javascript
import {useMemo} from 'react'
import CircularProgress from '@material-ui/core/CircularProgress'
import MyComponent from './Components/MyComponent'
```


