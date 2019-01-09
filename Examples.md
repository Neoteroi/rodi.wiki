# Type resolution by type hints inside constructors
Consider the example below:

```python
from abc import ABC, abstractmethod

# domain object:
class Cat:

    def __init__(self, name):
        self.name = name

# abstract interface
class ICatsRepository(ABC):

    @abstractmethod
    def get_by_id(self, _id) -> Cat:
        pass


# one of the possible implementations of ICatsRepository
class InMemoryCatsRepository(ICatsRepository):

    def __init__(self):
        self._cats = {}

    def get_by_id(self, _id) -> Cat:
        return self._cats.get(_id)


# NB: example of business layer class, using interface of repository
class GetCatRequestHandler:

    def __init__(self, cats_repository: ICatsRepository):
        self.repo = cats_repository
```

---
`rodi` configuration to obtain instances of `GetCatRequestHandler` would look like this:

```python
# (imports omitted...)
from rodi import Container

container = Container()

# configuring container...
container.add_transient(ICatsRepository, InMemoryCatsRepository)
container.add_exact_transient(GetCatRequestHandler)

# building the provider
services = container.build_provider()

# obtaining instances of container:
get_cat_handler = services.get(GetCatRequestHandler)

assert isinstance(get_cat_handler, GetCatRequestHandler)
assert isinstance(get_cat_handler.repo, InMemoryCatsRepository)
```

# Type resolution by parameter names
In this example, type resolution happens by parameter name, when requiring `Foo` service, a new one is instantiated passing the configured singleton of `Settings` to its constructor.

```python

class Foo:

    def __init__(self, settings):
        self.settings = settings


class Settings:
    def __init__(self, db_connection_string):
        self.db_connection_string = db_connection_string


# in some other module..
from rodi import Container

container = Container()

# configuring container...
container.add_instance(Settings("whatever/connection/string"))
container.add_exact_transient(Foo)

# building the provider
services = container.build_provider()

# obtaining instances of container:
foo = services.get(Foo)

assert isinstance(foo, Foo)
assert isinstance(foo.settings, Settings)
```

## More examples in tests code
Please look at [tests code, for more examples](https://github.com/RobertoPrevato/rodi/blob/master/rodi/tests/test_container.py).