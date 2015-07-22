1) Does the Search function use a Get or Post? Why?

It uses get, because it does not change the state of the  application, it just filters data.

2) How does the controller filter the movie results?

It uses the LINQ queries in the Index method of the MovieController.

3) How does the controller know if the user just pressed search (or looking at all the movies)?

When the user presses the filter button the controller checks to see if the search space is null or empty, and if it is it returns all search results.