# Journal

## April 9th, 2022

### Thoughts
#### Working with CSS
In my original plans for the website, I was thinking I would use a CSS framework like [Bulma](https://bulma.io/), [Tailwind](https://tailwindcss.com/) or [Bootstrap](https://getbootstrap.com/). However, since I want to use this website for learning and experimentation in web development, I might as well develop the CSS "from scratch" too.  I'll most likely be using SCSS/SASS rather than plain CSS.

#### Landing page
I want the website to have a PC game like feel to it so the landing page will need to be splashy with large navigation items.

#### Promises vs Observables
I like the idea of using Observables in my code. I understand the added cost in file size and dependency, but am attracted to the streaming nature of Observables. I want to leave the door open to experimenting with web sockets or some other streaming resource, and I think it would be a good idea to have Observables in my toolbelt.
* [Observables vs. Promises — Which One Should You Use?](https://betterprogramming.pub/observables-vs-promises-which-one-should-you-use-c19aef53c680) - Jose Granja

#### DataSource and DataSourceManager
I need to document the architecture for DataSource and DataSourceManager. Perhaps add it as a "Lab" page? For now I'll just jot down my current thoughts without context, and hopefully I'll compile it into one document in the near future.

* DataSourceManager should maintain a Query state/store, so that it can be initialized with a DataSource and default Query.
* When the `fetch` method is called with a Query on a DataSourceManager, the "new" Query should replace the old one in the store.
* Should I add `page` method to DataSourceManager which updates the paging attributes (`top` and `skip`) of the Query in store and executes a new fetch?





