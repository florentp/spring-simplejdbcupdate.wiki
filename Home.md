Welcome to the spring-simplejdbcupdate wiki!


You can also use `SimpleJdbcUpdate` `withoutTableColumnMetaDataAccess()`.

` if(!this.updateLog.isCompiled()) {`
     `this.updateLog.setDeclaredUpdatingColumns(params); //set column names`
 `}`
