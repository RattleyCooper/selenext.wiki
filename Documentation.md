# Documentation

This is where you can learn how to use the Slack micro-framework to scrape the web good, and do other things good too.

## `Models.py`
[`Project/Models.py`](https://github.com/Wykleph/Slack/blob/master/Project/Models.py) holds your database models.  Since Slack uses the [`peewee` ORM](http://docs.peewee-orm.com/en/latest/), all we have to do is add our `peewee` models to the `Project/Models.py` file for migrations to work.  There is an example `User` model in the `Project/Models.py` file, but you can always refer to the [`Model` documentation for `peewee`](http://docs.peewee-orm.com/en/latest/peewee/models.html).  It's important not to mess with anything except the actual Models in the `Project/Models.py` file.

## `Migrations.py`
[`Project/Migrations.py`](https://github.com/Wykleph/Slack/blob/master/Project/Migrations.py) takes care of running database migrations.  It will inspect the `Project/Models.py` file for your database models, drop all the tables from your database, and recreate them based on what you have defined.  Just run the `Project/Migrations.py` file and it will perform the database migrations.  You can also use [`genesis.py`](https://github.com/Wykleph/Slack/wiki/Documentation#genesispy) to do the same thing.

## Single Threaded Automations 

Here is an example of a single threaded automation.  First, we will import all the appropriate pieces.

```python
from time import sleep

# Database models used to interact with databases if needed.
from Project import Models

# The environment variable loader.  These variables can be set in the .env file.
# This is important if we want to create configurable web automations / scrapers.
from Config.Environment import env, env_driver

# Controllers utilize a `WebDriver` instance in order to control the various web 
# pages that need to be scraped.
from SiteAutomations.Examples import GoogleExample, BingExample
```
[Controllers](https://github.com/Wykleph/Slack/wiki/Documentation#controllers) are kept in the SiteAutomations folder. 
```python
# The quitting contexts helps to `close()` and `quit` the WebDriver instance if 
# something goes wrong.
from Helpers.Contexts import quitting
from selenium.webdriver.support.wait import WebDriverWait
```
  To get a hold of our `WebDriver` instance, we need to use the `env_driver` and `env` functions.  `env('BROWSER')` will return the name of the browser set in the `.env` file and `env_driver` takes the name of the browser, and returns
the appropriate `WebDriver` instance.  The `quitting` function is used to open the `WebDriver` instance the same way you would open a file using `with`.  When you add all of this together, you get:
```python
# This could be written as:
#
# browser = env("BROWSER")
# web_driver = env_driver(browser)
# with quitting(web_driver()) as driver:
#     pass
with quitting(env_driver(env("BROWSER"))()) as driver:
    # Do stuff.
```
Now that we have a valid `WebDriver` instance, we can instantiate our `Controller`s and do some work.
```python
    # Get an instance of `WebDriverWait`.
    wait = WebDriverWait(driver, 30)

    # Pass the web driver to the site automation along with anything
    # else it might need to do its job. This could include an
    # instance of `WebDriverWait`, and even the collection of
    # Models.
    google_search = GoogleExample.GoogleSearch(driver, wait, Models)
    bing_search = BingExample.BingSearch(driver, wait, Models)

    # Do stuff with your controllers.
    google_search.do_search('google wiki')
    sleep(5)
    bing_search.do_search('bing wiki')
    sleep(5)
```

## Controllers
  There are 2 types of controllers.  The first type is really just a class that controls a `WebDriver` instance.  The other is a class that inherits from `IndependentController`, and controls a `WebDriver` instance.  The only difference is instances of `IndpendentController` attach their instance of `WebDriver` after they're instantiated using it's `attach_driver` method.  This facilitates the use of the [`ThreadedCommandFactory` and `CommandFactory`](https://github.com/Wykleph/Slack/wiki/Documentation#threadedcommandfactory-and-commandfactory) objects.  A basic controller might look something like:
```python
class Google(object):
    def __init__(self, driver, wait):
        self.driver = driver
        self.wait = wait

    def do_search(self, search_term):
        self.driver.get('https://google.com')

        # Type search
        search_input = self.driver.find_element_by_name('q')
        search_input.send_keys(search_term)

        # Click search button.
        search_button = self.driver.find_element_by_name('btnG')
        search_button.click()
        self.wait.until(lambda the_driver: the_driver.find_element_by_id('resultStats').is_displayed())
        return self
```
Or, if you wanted to create `Command` objects with the `ThreadedCommandFactory` objects, it might look like this:
```python
from Helpers.Controllers import has_kwargs

# Inherit from IndependentController to automatically get access to the `attach_driver` method.
class ThreadedGoogleSearch(IndependentController):
    def __init__(self, models):
        self.models = models

    # Using the @has_kwargs decorator allows keyword arguments to be
    # passed to the method.  When you assemble a command pack for the
    # CommandManager, just include an instance of the Kwargs object.
    @has_kwargs
    def do_search(self, search_term, some_kwarg='some value'):
        print some_kwarg
        self.driver.get('https://google.com')

        # Type search
        search_input = self.driver.find_element_by_name('q')
        search_input.send_keys(search_term)

        # Click search button.
        search_button = self.driver.find_element_by_name('btnG')
        search_button.click()
        self.wait.until(lambda the_driver: the_driver.find_element_by_id('resultStats').is_displayed())
        return self
```

## `ThreadedCommandFactory`, `CommandFactory`, and `Command`
`ThreadedCommandFactory` and `CommandFactory` are used to create `Command` objects, which are used to execute `Controller` methods.  This facilitates the use of separate `WebDriver`s for each `Controller`(each controller gets it's own browser).  Both `CommandFactory` objects inherit from `BaseCommandFactory`, which sets up the `dict` like functionality, and also the base methods that make up the factories.  In order to use one of these factories, you must pass a `dict` of [Controllers](https://github.com/Wykleph/Slack/wiki/Documentation#controllers) to the factory.
```python
# Grab the Models that the Controllers need. They aren't used, just as an example.
from Project import Models
# Grab the Controllers.
from SiteAutomations.Examples import GoogleExample, BingExample
# And lastly the CommandFactory
from Helpers.Commands import ThreadedCommandFactory

# Here we set up the dict of controllers.
controllers = {
    'google': GoogleExample.ThreadedGoogleSearch(Models),
    'bing': BingExample.ThreadedBingSearch(Models)
}

# Get the CommandFactory instance by passing it the Controllers.
cmd_factory = ThreadedCommandFactory(controllers, logging=False)
```
Once we have a `CommandFactory`, we can create the `Command` instance.  The `Command` instance is used to execute the various commands(methods) your controllers have.  This is done by creating a `dict` of `tuple`s.  Use the same keys you used in the `dict` of Controllers.  Pass a function that takes a `Controller` as it's first argument, and this new `dict` to `cmd_factory.create_command`.
```python
# Setting up the Command pack.
search_command = {
    'google': ('google wiki',),  # note how single arguments still need to be passed as a tuple
    'bing': ('bing wiki',)
}
# Here we pass an anonymous function as the fist argument,
# and search_command as the second.
cmd = cmd_factory.create_command(
    lambda controller, *args: controller.do_search(*args), 
    search_command
)
# Start the command!
cmd.start()
```
This will execute the `do_search` method on each controller, in their own threads, meaning it will only take as long as the longest method to finish executing.

## Jobs
Jobs allow you to create what are basically commands that are executed from the command line interface, or by using the `Project.Jobs.run_job` function.  Jobs must be kept in the `Projects/Jobs` directory, or they will not be found.  The only requirement in a Job file, is that it contains a `start_job` function.  You can add as much code as you want, or import whatever you need to get it done.  Jobs should be for doing things like seeding databases, or they could even be finite state machines for your Controllers.

Here is an example of a Job(or you can check out the [example file](https://github.com/Wykleph/Slack/blob/master/Project/Jobs/ExampleJob.py)):

```python
def start_job():
    print 'this is a job being executed!'
```

If running the Job using the `run_job` function, the filename of the Job minus the extension is used in the function call.  `Projects/Jobs/ExampleJob.py`, for example, would be executed using `run_job('ExampleJob')`.

If running the Job from the command line, it would look like this: `python genesis.py run:ExampleJob`

## `genesis.py`
`genesis.py` is a command line tool used to generate program stubs, run database migrations, and run custom [Jobs](https://github.com/Wykleph/Slack/wiki/Documentation#jobs).  Here are the supported commands so far:
```
    python genesis.py make:threaded-stub {filename}
    python genesis.py make:managed-stub {filename}
    python genesis.py make:stub {filename}
    python genesis.py run:migrations
    python genesis.py run:{CustomJobName}
```