1) How does your DBContext derived class find the database?
If no connection is specified, Entity Framework will default to using  LocalDB for the database. However, in this assignment I added <connectionstrings> to the web.config file to specify how it should find the database. The specified entry looked like this:

       <connectionStrings>
         <add name="DefaultConnection" connectionString="Data Source=     (LocalDb)\v11.0;AttachDbFilename=|DataDirectory|\aspnet-MvcMovie-20150716111946.mdf;Initial Catalog=aspnet-MvcMovie-20150716111946;Integrated Security=True"
      providerName="System.Data.SqlClient" />
      <add name="MovieDBContext" connectionString="Data Source= (LocalDB)\v11.0;AttachDbFilename=|DataDirectory|\Movies.mdf;Integrated Security=True"
      providerName="System.Data.SqlClient" />
  </connectionStrings>

2) Where are ConnectionStrings stored?

In the web.config file

3) What is the format for a connection string?

The name of the connection string must match the name of the DbContext class.