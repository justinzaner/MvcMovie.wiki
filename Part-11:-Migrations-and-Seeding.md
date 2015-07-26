1) How does the application indicate that a movie is not found?
It first checks for a null entry for "movie" using the Find methods, then if the null entry is true, then it returns the HttpNotFound() using the following code


            Movie movie = db.Movies.Find(id);
            if (movie == null)
            {
                return HttpNotFound();
            }

2) How does the application confirm delete operations?
It first returns a view where you can use HttpPost to submit a delete action, which calls the DeleteConfirmed method.

        [HttpPost, ActionName("Delete")]
        [ValidateAntiForgeryToken]
        public ActionResult DeleteConfirmed(int id)
        {
            Movie movie = db.Movies.Find(id);
            db.Movies.Remove(movie);
            db.SaveChanges();
            return RedirectToAction("Index");
        }

3) How do you create an Action Method whose name does not match the Action URL?

You can do this by adding by adding an ActionName attribute to the method to give it a name that will match the URL. For example, if the code looked like this:

         [HttpPost, ActionName("Delete")]
         public ActionResult DeleteConfirmed(int id)

Then the ActionName attribute is being used to make the Delete Action URL match the DeleteConfirmed action method. This effectively performs mapping for the routing system so that a URL that includes /Delete/ for a POST request will find the DeleteConfirmed method.