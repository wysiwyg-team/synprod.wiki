We have started the development of the Api and the connector using php desktop. The initial version of the api on api.caspeo.fr is working fine and the desktop connector to the api too is running fine.

**The next step** is to save the data from the api to an sqlite database for connector internal use.
The challege will be to insert data from the client database only if ONLY  there is new data so as not to override existing data. 
There should be a check to perform this task.

Only when there is new data that the connector will insert it on the sqlite database.
The client need to provide the details on the connector so that data can be entered in the on client database which the app will use. ( need to see if we can create the app database automatically ). For example access db is portable into access app we can ship it to the client environment. what about other databases)

**Force the api service to https**