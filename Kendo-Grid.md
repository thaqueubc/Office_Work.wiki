## Create a Grid:
   - In the html page, we just need to create a div with an id to hold the Grid
        ![grid](https://github.com/thaqueubc/Office_Work/blob/main/images/1.jpg)
   - In the JavaScript file, Initialize the instance of **kendoGrid** and pass the id of the html element which will hold the grid. 
         ![grid](https://github.com/thaqueubc/Office_Work/blob/main/images/1.1.jpg)  <br/>
         ![grid](https://github.com/thaqueubc/Office_Work/blob/main/images/1.2.jpg)   
      <br/> If we have any option,  <br/>
         ![grid](https://github.com/thaqueubc/Office_Work/blob/main/images/2.jpg)
   - Add the options to display in the Grid as JSON key-value format.
         ![grid](https://github.com/thaqueubc/Office_Work/blob/main/images/3.jpg)
   - If we need to add custom design to the a specific column, then we can add a template. The value of template can be assigned inline, or it can call a method to get custom html element for that column. For example,
       ![template](https://github.com/thaqueubc/Office_Work/blob/main/images/4.jpg) </br>
        ![template](https://github.com/thaqueubc/Office_Work/blob/main/images/5.jpg) </br>
   - Add Sorting: **sortable: true**
   - Add Pagination: **pageable: true** and then in **data source** add **pageSize**
       ![pagination](https://github.com/thaqueubc/Office_Work/blob/main/images/6.jpg) 
 
## Custom Filter on Column:
   - Add **filterable** property with the main kendoGrid()
      ![custom filter](https://github.com/thaqueubc/Office_Work/blob/main/images/f1.jpg)
   - Specify the Data Type on the specific field where we want to show the filters. For example, we want to have a Custom filter for a field called **ID** and we have a custom filter for a number operator. So, we need to specify that the datatype of an ID is a number.
     ![custom filter](https://github.com/thaqueubc/Office_Work/blob/main/images/f2.jpg) 
  - Add **filterable** property to the specific column. In this case, in ID column.
    ![custom filter](https://github.com/thaqueubc/Office_Work/blob/main/images/f3.jpg) 
  - The custom filter of ID column looks like:
     ![custom filter](https://github.com/thaqueubc/Office_Work/blob/main/images/f4.jpg) 

     Now, we have only 4 filter options which is defined on number operator (eq, neq, gt, lt).