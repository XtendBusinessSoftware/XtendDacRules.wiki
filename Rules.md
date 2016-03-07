# Available rules
## XR0001: All foreign keys should have an index that covers the foreign key
In order to have good performance when joining tables, it is best to have an index that covers the foreign key. This makes sure the database has an index to use when joining.

## XR0002: All tables should have a description
Every table should have a description to make it clear what the table is for. This has several advantages:
* It makes the purpose easier to understand for someone who has not used that part of the database yet
* It discourages misuse of a table for other purposes than described
* It helps as a reminder what the table was supposed to be used for

## XR0003: All columns should have a description
Every column should have a description to make it clear what the column is for. This has several advantages:
* It makes the purpose easier to understand for someone who has not used that part of the database yet
* It discourages misuse of a column for other purposes than described
* It helps as a reminder what the column was supposed to be used for

## XR0004: All procedures must set nocount
If nocount is not set, the database will send back a message showing the count of the number of rows affected by each Transact-SQL statement that is executed. This is most of the time not what is wanted, but even if it is, it is better to explicitly set it. See <https://msdn.microsoft.com/en-us/library/ms189837.aspx> for more information.

## XR0005: No unused variables may exist
Do not leave around variables that are not used. This will confuse yourself or others in the future about the intended purpose of these variables. Was it to be used for forgotten functionality or was it no longer needed, but you just forgot to remove it.

## XR0006: No unused parameter may exist
Do not leave around parameter that are not used. This will confuse yourself or others in the future about the intended purpose of these parameter. Was it to be used for forgotten functionality or was it no longer needed, but you just forgot to remove it.

_Note: There is currently a bug where it sees parameters of CLR stored procedures as unused_

## XR0007: All mandatory parameters must be filled in
When calling a stored procedure, all mandatory parameters must be filled in or it will fail at runtime.

_Note: There is currently a bug where it does not detect missing parameters if a stored procedure is called from another project_

## XR0008: Avoid setting concat_null_yields_null option to off
Setting concat_null_yields_null to off can cause problems when using schema binding. It is better to handle possible null values in the code than setting the option to on.
