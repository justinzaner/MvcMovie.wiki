1) What files handle validation for numbers in this application?

The file "jquery.validate.js" which is in the scripts folder.

2) What is the razor directive to repeat each movie?

This is the razor directive:

     @foreach (var item in Model) {
          <tr>
             <td>
                 @Html.DisplayFor(modelItem => item.Title)
             </td>
             <td>
                 @Html.DisplayFor(modelItem => item.ReleaseDate)
             </td>
             <td>
                 @Html.DisplayFor(modelItem => item.Genre)
             </td>
             <td>
                 @Html.DisplayFor(modelItem => item.Price)
             </td>
             <td>
                 @Html.ActionLink("Edit", "Edit", new { id=item.ID }) |
                 @Html.ActionLink("Details", "Details", new { id=item.ID }) |
                 @Html.ActionLink("Delete", "Delete", new { id=item.ID })
             </td>
         </tr>
     }

3) In what folder is your database stored?

It is stored in the project's App_Data folder in a file called movies.mdf