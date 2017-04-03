## SQL:

`SELECT *`
`FROM all_constraints`
`WHERE r_constraint_name IN`
   `(SELECT constraint_name`
   `FROM all_constraints`
   `WHERE table_name=upcase('TABLE_NAME')`
   `);`
