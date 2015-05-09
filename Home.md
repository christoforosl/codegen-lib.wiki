## Code Generation
Before you generate the the ORM classes, you need to create a .net project that will contain The XML Generation Control File. This will include all generated ORM classes code. In addition, a Test Project needs to be created. The test Project will 

### Preparing your database
Your database tables should follow the following conventions:
<p>
1. All tables should have a SINGLE primary key field.  If you have composite keys, you can Add a new primary key and make the composite key fields to compose a unique index.
</p>
<p>
2. Primary Keys should be either Integer, Long or String fields.
</p>
### [[Prepare xml generation file|Prepare XML Generation Control File]] 
### [[Run code generation]]
### Run unit Tests
