For the beginning, take a look at the `modify_types` method of the adapter. This is the place where you can code the data types that your database supports. Most of the time this information will be used during DDL execution, that is, during db:migrate for example. As always, you can check to see what other adapters do here.

The `create_table` method is the place to tell what should be done when a new table is being created. You may need to do something more besides the table creation: in the case of the MaxDB adapter we create a corresponding sequence as well. It is needed for generating primary key values for that table.

The `add_index` method is the place to modify the SQL code which is executed when a new index is created. We used it to control the identifier name for the new index, because MaxDB has some limitations for the identifier length.

Next, we had an issue with Sybase ASE adapter when executing a SELECT query with a LIMIT specified. After checking with the documentation it turned out that Sybase ASE doesn't use the LIMIT keyword, but TOP instead. A perfect place to apply these findings was the Arel visitor:

    # Sybase doesn't recognize LIMIT keyword but uses
    # a TOP one instead.
    def visit_Arel_Nodes_Top o
      "TOP #{visit o.expr}"
    end
    def visit_Arel_Nodes_Limit o
      ""
    end

The next is a tricky one. We observed that sometimes when the application saves its model into the database, it cannot retrieve it later. After some debugging we found out the problem: the primary key value that was generated in the database during the INSERT statement (we use such an automatic pk generating), was being not returned to the application. After some research we were lucky to find that the `RubyJdbcConnection` class offers such a method. So the fix was to call this method in the adapter:

    # In case we execute an INSERT statement we need to get the auto-generated primary key value.
    # So we call the corresponding _insert method exposed by the RubyJdbcConnection class.
    # This code relies that all inserts will be on tables that have IDENTITY primary keys.
    def _execute(sql, name = nil)
      if sql.lstrip =~ /\Ainsert/i
        @connection.execute_insert(sql)
      else
        @connection.execute(sql)
      end
    end   
