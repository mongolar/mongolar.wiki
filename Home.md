Thanks for taking the time to check out Mongolar.

##Why I wrote Mongolar

Mongolar has been a bee in my bonnet for over a year now when I came to several conclusions:

1. All server side templating wrangling is a waste of resources.
2. It is a shame to serve the same html over and over again for the same html, when it is only the content that changes.
3. Monolithic requests for a page are harder to debug and one fatal execution can bring down an entire page.
4. Serving static content for logged in users can become problematic.
5. In many cases web page content is not relational, or if it is, it does not warrant the overhead/constraints from SQL.
6. Many attempts to cache individual pieces of content require a great deal of overhead.
7. Display logic seems to have a way of slipping into business logic, or vice versa.

I wrote Mongolar to not only address these issues, I truly believe this is the future of web development.
I believe, long term, the days of construction of single monolithic pages will come to an end, at least for sites that need to scale.
That being said I think a lot of sites that do need to scale are utilizing many of these concepts already, even if not formalized into a generic
site building tool like Mongolar.


##This system has another perk.
Your front end code base is completely decoupled from the back end.
Designers can develop complex templates with no concern for the back end that drives them,
and they can maintain their own github repositories for their front end work.

##This project has a lot of work
I am going to devote as much time as I can to improving and fixing issues in the code base,
and I appreciate everyone's patience while I plug away at making it more accessible to its users.

##Why MongoDB/NoSQL
I am under the belief that a great deal of web consumption is read heavy.  MongoDB works well for this.

But I don't think NoSQL works for everything, but you don't need to use MongoDB for everything (actually could write controllers that never query anything).  You can connect to Relaion Databases, Datastores etc, utilizing your own suite of controllers.

##How I intend this to be used.
I want core controllers included with the system but I want developers to be able to easily create new controllers and compile them in their server binary by adding them to the mongolar.go file.
I have a few changes I need to make before I document how to write controllers, but those changes will be complete very soon.


