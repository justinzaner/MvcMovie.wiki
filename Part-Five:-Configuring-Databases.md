1) How does your DBContext derived class find the database?
If no connection is specified, Entity Framework will default to using  LocalDB for the database. However, in this assignment I added <connectionstrings> to the web.config file to specify how it should find the database. The specified entry looked like this:

     <add name="MovieDBContext" 
   connectionString="Data Source=(LocalDB)\v11.0;AttachDbFilename=|DataDirectory|\Movies.mdf;Integrated Security=True" 
   providerName="System.Data.SqlClient" />

2) Where are ConnectionStrings stored?

In the web.config file

3) What is the format for a connection string?