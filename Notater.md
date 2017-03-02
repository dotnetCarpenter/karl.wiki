# Welcome to the Karl's wiki!

**Rethinkdb!**

To initiate a database, assuming you've installed it properly (on my mac with Homebrew, I went `brew update && brew install rethinkdb`, and that was it. [Here's](https://rethinkdb.com/docs/install/) other ways to do it. ), simply go `rethinkdb`. 
When running, go to `localhost:8080` in your browser, and see the slick interface. You can run queries, create tables, etc. in your terminal, but the interface's much easier. 

Now that we already have a database going (at least at the time of writing), when located in the same directory as `rethinkdb_data/`, a simple `rethinkdb` will start up the already-made-database, instead of initializing a new one. 

_OBS:_ If your accidentally in another folder, you might just initiated a fresh new blank database. So don't run `rethinkdb` in the root of the directory, you'll create a mess and hopefully die because of it! 