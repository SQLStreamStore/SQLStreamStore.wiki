The current  (NuGet 1.1.2) database structure  SqlStreamStore.MsSql consists of 2 tables.  It refers as MsSql schema v2.  
(Note that the schema is internal implementation and will be changed in future versions. Upcoming package will have schema v3 with changes described in https://github.com/SQLStreamStore/SQLStreamStore/pull/140 )
 
See the current schema v2 [Diagram](https://pasteboard.co/HJtC0tV.png ).  
![](https://pasteboard.co/HJtC0tV.png?raw=true  "Diagram")



`SELECT *   FROM [dbo].[Streams]  `  
`Id            IdOriginal             IdInternal            Version Position`

`SELECT *  FROM [dbo].[Messages]  `   
`StreamIdInternal       StreamVersion  Position      Id           Created Type      JsonData         JsonMetadata`

## Description of different  columns:
### [dbo].[Streams]  
Id  -Hashed idOriginal,e.g. 8A279E5C5354AF5AE7810101FD16C35A749451CC. If the ID is a GUID, don't bother hashing it.  
IdOriginal – external stream id ( e.g. OrderId  for events about Order )           
IdInternal    -auto-incremented identity of the stream (in other table referred as StreamIdInternal)      
Version -latest version of the stream   
Position- latest position of the stream  

### [dbo].[Messages]  
StreamIdInternal -reference to Streams.IdInternal      
StreamVersion  -version of record within the stream  
Position - auto-incremented identity   of the message        
Id -GUID for the message  
Created -UTC time when saved to database  
Type -type of event, e.g.  “ItineraryCreated”  
JsonData =serialised message content data, not necessary json  
JsonMetadata- metadata  
