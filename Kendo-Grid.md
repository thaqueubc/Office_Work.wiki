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
   - If we need to add custom design to the a specific column, then we can add template. The value of template can be assigned inline, or it can call a method to get custom html element for that column. For example,
       ![template](https://github.com/thaqueubc/Office_Work/blob/main/images/4.jpg) </br>
        ![template](https://github.com/thaqueubc/Office_Work/blob/main/images/5.jpg) </br>
   - Add Sorting: **sortable: true**
   - Add Pagination: **pageable: true** and then in **data source** add **pageSize**
       ![pagination](https://github.com/thaqueubc/Office_Work/blob/main/images/6.jpg) </br>
 

