For the beginning, take a look at the `modify_types` method of the adapter. This is the place where you can code the data types that your database supports. Most of the time this information will be used during DDL execution, that is, during db:migrate for example. As always, you can check to see what other adapters do here.

The `create_table` method is the place to tell what should be done when a new table is being created. You may need to do something more besides the table creation: in the case of the MaxDB adapter we create a corresponding sequence as well. It is needed for generating primary key values for that table.

The `add_index` method is the place to modify the SQL code which is executed when a new index is created. We used it to control the identifier name for the new index, because MaxDB has some limitations for the identifier length.

Next, we had an issue with Sybase ASE adapter when executing a SELECT query with a LIMIT specified. After checking with the documentation it turned out that Sybase ASE doesn't use the LIMIT keyword, but TOP instead. A perfect place to apply these findings was the Arel visitor:

    def visit_Arel_Nodes_Top o
      "TOP #{visit o.expr}"
    end
    def visit_Arel_Nodes_Limit o
      ""
    end

