## Design Patterns

### Singleton Patterns: is a function / class to be instantiated only once. Example Scenario: DataBase Connection. 

`function DBConnect(){`
 `let dbInstance=null;`
 `let count =0;`

`function init(){`
 `console.log(`DB connection ${count+1} logged`)`
`}`

`function createInstance(){`
 `if(dbInstance ==null){`
   `dbInstance == init();`
  `}`
 `}`

`function closeInstance(){`
`console.log('closing connection');`
  `dbInstance == null;`
 `}`

`return{`
   `open: createInstance(),`
   `close: closeInstance()`
  `}`

`}`
 
// OUTput Execution
`const database = DBConnect();`
`database.open(); //Open database #1`
`database.open(); //Open database #1`
`database.open(); //Open database #1`
`database.close(); //close database`

