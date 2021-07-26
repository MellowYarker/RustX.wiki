# Welcome to the RustX wiki!
This is a work in progress. I still need to write about the following:
- The RustX source files and their meaning (project structure).
- SQL Optimizations

See the **Pages** drop down for links to topics covered in the Wiki.

The basic breakdown of the exchange at the moment is
1. You submit commands via the command line
2. Commands are parsed, if they're valid they're converted into `Requests` and sent to `service_request()`.
3. If the command modifies any markets, we update the app state, update the buffers, and *may* update Redis or Postgres if necessary.
4. Most commands execute very quickly, one exception being new account creation, which doesn't need to be fast.
    - TODO: I want to move this into its own thread so it has no effect on normal exchange operations.

Soon, we will no-longer accept commands via CLI, and instead read everything over the network. Since we can have a multithreaded webserver, we won't need to submit all requests to the same parser instance, ex. Creating new accounts/viewing profiles do not affect the order ingestion engine. 

RustX is designed to be a backend. I don't plan to release a frontend *within this repo*, however I do plan on writing a basic web-app that uses the RustX program as a backend. While I may upload some gifs, or even host a demo app somewhere for free, I don't think it makes sense to provide a whole frontend as part of this repo. Since it might be a good idea to provide the source code for a basic frontend app, I may release one as a separate repo and link them together somehow.