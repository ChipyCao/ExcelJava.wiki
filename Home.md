 # Manipulating Excel data in Java using Apache POI
<img src="https://i.imgur.com/zj1PaLh.png" 
alt="Cheetah!" />
 - Creating a new workbook which on the first row has the header of the table, having as column headers: Name, Age and Sex.
 - Highlighting the rows with oldest and youngest persons (oldest and youngest for both M/F). If there are two persons with
 the same age and both of them are youngest/oldest, the code chooses based on the lexicographical order.
 - Creating in the same workbook another 2 sheets. The first one containing men and the second one females. These two sheets
 contain the data filtered from the first sheet and they don't have a column for sex. Also the age average for both
 sheets is computed(using excel formula).