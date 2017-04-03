## SQL:

`SELECT *`<br>
`FROM all_constraints`<br>
`WHERE r_constraint_name IN`<br>
   `(SELECT constraint_name`<br>
   `FROM all_constraints`<br>
   `+1: WHERE table_name=upcase('TABLE_NAME')`<br>
   `);`<br>
