Welcome to the MvcMovie wiki!

Part One: Intro to MVC

1. What method in what class gets called when you run your application and it displays its first page?

The ConfigureAuth(IAppBuilder app) method in the startup class.

1. What port is your application running on?

It is running on port http://localhost:49514/

1. What methods get called when you click on the "About" and "Contact" menu items?

The methods that get called are both within the class HomeController. When you click on the "About" menu item it calls the ActionResult About() method. When you click on the "Contact" menu item it calls the ActionResult Contact() method. The code looks like this:

`namespace test.Controllers
{
    public class HomeController : Controller
    {
        public ActionResult Index()
        {
            return View();
        }

        public ActionResult About()
        {
            ViewBag.Message = "Your application description page.";

            return View();
        }

        public ActionResult Contact()
        {
            ViewBag.Message = "Your contact page.";

            return View();
        }
    }
}`