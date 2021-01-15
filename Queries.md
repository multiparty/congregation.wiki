# Queries

Congregation supports a subset of SQL-like operators to be used in 
workflows. Each query returns a **Node** object.

* create( \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; columns: < list >, \
  &nbsp;&nbsp; stored_with: < set > \
  )
    * name: The name of the output relation on this node. For create nodes, \
      this will also correspond to the name of the file on you local filesystem \ 
      (omit the .csv extension).
    * columns: A list of column objects. 
    * stored_with: the party or parties that store this data. Note that a \
      stored_with set of a single party indicates that the input data is \
      in plaintext form, while a multi-element stored_with set indicates \
      that the input data is secret shared across the given parties. 
      

* aggregate( \
  &nbsp;&nbsp; input_op_node: < Node >, \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; group_col_names: < list, None >, \
  &nbsp;&nbsp; agg_col_name: < str >, \
  &nbsp;&nbsp; agg_type: < str >, \
  &nbsp;&nbsp; agg_out_col_name: < str, None > = None \
  )
    * input_op_node: Input node.
    * name: The name of the output relation on this node.
    * group_col_names: Either a list of columns to be grouped in this relation, \
      or None if only a simple (non-keyed) aggregation is being performed. 
    * agg_col_name: Name of the column which is being aggregated over
    * agg_type: The type of aggregation to be performed. Currently, the following \
      aggregation types are supported:
        * Sum ("sum")
        * Mean ("mean")
        * Standard deviation ("std_dev")
    * agg_out_col_name: (optional) The name of the output aggregation column. \
      If this argument is left blank, the column being aggregated over will retain \
      its original name.
      

* aggregate_count( \
  &nbsp;&nbsp; input_op_node: < Node >, \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; group_col_names: < list > \
  )
    * input_op_node: Input node.
    * name: The name of the output relation on this node.
    * group_col_names: Either a list of columns to be grouped in this relation, \
      or None if only a simple (non-keyed) aggregation is being performed. Note \
      that for this operator, a non-keyed aggregation amounts to a simple row \
      count of the input relation.
      

* project( \
  &nbsp;&nbsp; input_op_node: < Node >, \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; selected_col_names: < list > \
  )
    * input_op_node: Input node.
    * name: The name of the output relation on this node.
    * selected_col_names: A list of the names of columns that should be part \
      of the output relation. Note that the order passed in this list will be \
      preserved in the output relation.
      

* multiply( \
  &nbsp;&nbsp; input_op_node: < Node >, \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; target_col_name: < str >, \
  &nbsp;&nbsp; operands: < list > \
  )
    * input_op_node: Input node.
    * name: The name of the output relation on this node.
    * target_col_name: Name of the column to be operated upon. This can be \
      either a column already present in the input relation (in which case \
      it will be multiplied by each element of the `operands` list), or the \
      name of a new column which will be part of the output relation. In the \
      latter case, a new column will be created from the product of the elements \
      of the `operands` list.
    * operands: A list elements to be multiplied by the target column, if it exists. \
      If the target column is a new column, then a column is created with the name \
      `target_col_name`, whose value will be the product of the elements of the \
      `operands` list. The elements in the `operands` list can either be numeric \
      (`int` or `float`), or the names of columns themselves. For example, an \
      `operands` list of [3, "a", "c"] would yield 3 multiplied by each row of \
      column "a", multipled by each row of column "c".
      
    
* divide( \
  &nbsp;&nbsp; input_op_node: < Node >, \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; target_col_name: < str >, \
  &nbsp;&nbsp; operands: < list > \
  )
    * input_op_node: Input node.
    * name: The name of the output relation on this node.
    * target_col_name: Name of the column to be operated upon. This can be \
      either a column already present in the input relation (in which case \
      it will be divided by each element of the `operands` list), or the \
      name of a new column which will be part of the output relation. In the \
      latter case, a new column will be created from the division of the elements \
      of the `operands` list.
    * operands: A list of elements that the target column will be divided by, if \
      it exists. Note that, unlike `multiply()`, ordering for `divide()` is important. \
      For example, if we had `target_col` = "a", and `operands` = [3, "b"], the output \
      would be equal to the rows of column "a" divided by 3, and then divided by the \
      rows of column "b". If column "a" doesn't already exist, a new column "a" would \
      be created, whose rows would be equal to 3 divided by the rows of column "b".
    

* limit( \
  &nbsp;&nbsp; input_op_node: < Node >, \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; limit_num: < int > \
  )
    * input_op_node: Input node.
    * name: The name of the output relation on this node.
    * limit_num: Number of rows to be part of the output relation. E.g. - a \
    `limit_num` of 10 would output the first 10 rows of the input relation.


* distinct( \
  &nbsp;&nbsp; input_op_node: < Node >, \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; selected_col_names: < list, None > = None \
  )
    * input_op_node: Input node.
    * name: The name of the output relation on this node.
    * selected_col_names: The columns in the input relation to apply the \
      distinct operator to. For example, a `selected_col_names` value of ["a", "b"] \
      would output all distinct rows of the input relation with respect to columns \
      "a" and "b". Note that `distinct` will also only output those columns which are \
      part of the `selected_col_names` list, and will drop all other columns from the \
      input relation.

* filter_by( \
  &nbsp;&nbsp; input_op_node: < Node >, \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; filter_col_name: < str >, \
  &nbsp;&nbsp; operator: < str >, \
  &nbsp;&nbsp; filter_against: < str, int > \
  )
    * input_op_node: Input node.
    * name: The name of the output relation on this node.
    * filter_col_name: Column to apply the filter operation on. Only those columns \
      which satisfy the filter operation will be part of the output relation.
    * operator: Comparison function to apply. The following operators are currently \
      supported: ">", "<", "==", ">=", "<="
    * filter_against: Either the name of the column, or the scalar to compare the \
      filter column against. 
      
    * **Example** : 
      
        If `filter_col_name` equals "a", `operator` equals ">", and \
        `filter_against` equals 7, then only those rows `i` which satisfy \
        `i[a] > 7` will be included in the output relation. 
      
        If we instead set `filter_against` to "b", then only those rows `i` \
        which satisfy `i[a] > i[b]` will be included in the output relation.
      

* sort_by( \
  &nbsp;&nbsp; input_op_node: < Node >, \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; sort_by_col_name: < str >, \
  &nbsp;&nbsp; increasing: < bool, None > = True \
  )
  

* num_rows( \
  &nbsp;&nbsp; input_op_node: < Node >, \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; count_col_name: < str > = "num_rows" \
  )
  

* collect( \
  &nbsp;&nbsp; input_op_node: < Node >, \
  &nbsp;&nbsp; target_parties: < set > \
  )


* join( \
  &nbsp;&nbsp; left_input_node: < Node >, \
  &nbsp;&nbsp; right_input_node: < Node >, \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; left_col_names: < list >, \
  &nbsp;&nbsp; right_col_names: < list > \
  )
  

* concat( \
  &nbsp;&nbsp; input_op_nodes: < list >, \
  &nbsp;&nbsp; name: < str >, \
  &nbsp;&nbsp; column_names: < list, None > = None \
  )