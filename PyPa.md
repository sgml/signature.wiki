## Different types of test fixtures
| Type  | What it is | How it behaves for this function | When you'd use it |
|-------|------------|----------------------------------|-------------------|
| Mock  | A spy that records calls and lets you assert interactions | You patch the function and assert it was called with the right args | When you only care *that* the notification was triggered |
| Stub  | A minimal replacement that returns a fixed value and does nothing else | You replace the function with a lambda or simple function that returns None | When the handler expects the function to exist but you don’t care about call assertions |
| Fake  | A lightweight working implementation with simplified logic | You implement a tiny version that pretends to queue a notification (e.g., append to a list) | When you want to simulate behavior without hitting DB, queues, or side‑effects |

## Test Simplicity
* Don't write a test when generating an email in an exception block will do
* Don't write a mock when just creating a dictionary of the data you expect will do
* Don't write a class when writing a util method will do
* Write a stub to create no-ops for side-effects that need not be tested
* Write a fake to create an argument checker that ensures the state passed to a method is what you expected
* Use sqlite when [pandas](https://news.ycombinator.com/item?id=26048314) is write-only

## Low-Level
# Python Keywords and Alternative Implementations

| Keyword   | Alternative Implementation |
|-----------|------------------------------------------|
| False     | `bool(0)` or `operator.truth(0)` |
| None      | `types.NoneType()` or custom sentinel object |
| True      | `bool(1)` |
| and       | `all([expr1, expr2])` |
| as        | Context manager alias via `contextlib.ExitStack()` |
| assert    | `if not condition: raise AssertionError()` |
| async     | Use `asyncio` with `asyncio.run()` |
| await     | `asyncio.get_event_loop().run_until_complete(coro)` |
| break     | Raise custom `BreakException` and catch outside loop |
| class     | `type('MyClass', (Base,), dict(method=...))` |
| continue  | Raise custom `ContinueException` and catch in loop wrapper |
| def       | `types.FunctionType(code_obj, globals())` |
| del       | `gc.collect()` or `dict.pop(key)` |
| except    | `try/except` replaced with `contextlib.suppress(Exception)` |
| finally   | `contextlib.ExitStack()` cleanup handlers |
| for       | `map(func, iterable)` or `itertools.starmap()` |
| from      | `importlib.import_module('module')` |
| global    | Use `globals()['var'] = value` |
| if        | `operator.truth(expr)` with conditional function calls |
| import    | `importlib.import_module('module')` |
| in        | `operator.contains(container, item)` |
| is        | `id(obj1) == id(obj2)` |
| lambda    | `def func(...): return expr` |
| nonlocal  | Closure with mutable container (e.g., list/dict) |
| not       | `operator.not_(expr)` |
| or        | `any([expr1, expr2])` |
| pass      | `...` (ellipsis object) |
| try       | `contextlib.suppress(Exception)` or `with contextlib.ExitStack()` |
| while     | `itertools.takewhile(condition, iterable)` |
| with      | `contextlib.contextmanager` decorator |
| yield     | `iter([val])` or generator via `def gen(): return val` |

## IDE
| IDE    | CPU Requirement         | RAM Requirement | Download Size | Runtime Requirements | Language Support |
|--------|-------------------------|-----------------|---------------|----------------------|-----------------|
| Thonny | ARMv7 / ARM64 (Pi 3+)   | ≤ 512 MB        | ~20–30 MB     | Python 3.x, Tkinter  | Python          |
| Mu     | ARMv7 / ARM64 (Pi 3+)   | ≤ 512 MB        | ~25 MB        | Python 3.x, PyQt5    | Python          |
| Geany  | ARMv6+ (Pi Zero and up) | ≥ 256 MB        | ~15 MB        | GTK2/GTK3 libraries  | C, C++, Python, Java, PHP, HTML, more |

## Circular Imports
```
A decorator should do the trick as far as debugging:



import builtins
import functools

# Set to track modules currently being imported
being_imported = set()

def detect_circular_import(func):
    @functools.wraps(func)
    def wrapper(name, globals=None, locals=None, fromlist=(), level=0):
        if name in being_imported:
            print("Circular import detected:", name)
            print("Import stack:", list(being_imported))
        being_imported.add(name)
        print("Currently importing:", list(being_imported))
        result = func(name, globals, locals, fromlist, level)
        being_imported.remove(name)
        return result
    return wrapper

# Apply the decorator to __import__
builtins.__import__ = detect_circular_import(builtins.__import__)

# NOTE: Place this code in the __init__.py file of your top-level package
# Example: my_project/__init__.py
# This ensures the import tracker is activated early and applies globally
```

## Code Review
* Add TODOs separately
* Review tests for holes in logic, not just lines of code
* Review negative tests closer than positive tests for oversimplification
* Review logging to avoid [CVEs](https://www.darpa.mil/sites/default/files/BestPracticesforSecureDataIntake_Sergey_Bratus_DARPA_I2O_Distribution_A_V2_Approved.pdf)
* Do not assert string values such as error messages
* Do not use a dictionary when a tuple will do
* Make sure classic string formatting is used for logging: `logging.info("%d members: %s" % (len(potential_members), potential_members))`
* Compare name to the canonical naming conventions
* Use time data where only binary data is available because timing is everything

## Archetype: Assertion Modalities in Python
"Assertion" as dual-purpose epistemic and operational primitive.

### Modalities Compared

| Dimension             | Bare Assertion Unit Tests                        | Inline Assertions in Production Code               |
|----------------------|--------------------------------------------------|----------------------------------------------------|
| Location              | Isolated in test modules                        | Embedded in runtime logic                          |
| Purpose               | Verification of behavior                        | Guardrails or sanity checks                        |
| Execution Context     | Test-time only                                  | Runtime (unless stripped via `python -O`)          |
| Portability           | Yes — portable across environments and CI       | Risk — may be disabled or misused                  |
| Failure Mode          | Controlled test failure                         | Runtime crash, possibly in production              |
| Risk Profile          | Low — scoped to test harness                    | High — may affect users or systems                 |
| Auditability          | High — test logs, coverage, introspection       | Medium — buried in logs, hard to trace             |
| Tooling Compatibility | Full support from pytest and coverage tools     | Often invisible to test tooling                    |
| Symbolic Lineage      | "Proof-by-example", executable specification     | "Runtime contracts", defensive programming         |
| Narrative Role        | Declarative claim of expected behavior          | Imperative checkpoint in operational flow          |

### Epistemic vs Operational Overlay

- **Bare Unit Test Assertions**
  - Epistemic stance: "This should always be true under these conditions."
  - Temporal scope: Pre-deployment; build-time verification.
  - Failure semantics: Indicates flaw in model or implementation.
  - Lineage: Hoare logic → unit testing → pytest introspection.

- **Inline Runtime Assertions**
  - Epistemic stance: "This must be true right now, or something is dangerously wrong."
  - Temporal scope: Runtime; operational enforcement.
  - Failure semantics: Indicates breach of invariant, possibly catastrophic.
  - Lineage: Design by contract → defensive programming → runtime guards.

### Tradeoff Summary

- Bare assertions offer safe, portable, and audit-friendly verification, ideal for CI pipelines and literate testing.
- Inline assertions provide live invariant enforcement, but carry risk if misused or stripped, especially in production contexts.

## Data Review
* Compare the metadata between two data points
* If there is no difference in each key/value pair, compare the data points referenced by ID in each value of each of the keys
* If the referenced data has some difference, update the data point (a boolean value probably) and retry the automated job
  
## Idioms
### Quotes
>a homogeneous tuple of arbitrary length is equivalent to a union of tuples of different lengths

>Use tuples to return multiple values, as tuples can hold any number of values.

>Product types are associative, not commutative

### CI/CD

Use verbose arguments everywhere

Delete files at runtime in CI/CD scripts, such as lockfiles

Add files at runtime in CI/CD scripts, such as templated HTML


### Function Simplicity
<pre>
import logging

def foo(arg):
    """
    Keep it Simple, do one thing and do it well
    """
    if bool(arg):
        # Call and endpoint using arg
    else:
        logging.error(arg)
        raise(arg)
</pre>

### Passing

Use `pass` in an `if/else` block as a placeholder when you need to distinguish between a function and a procedure

### Linting

Use a minimum set of things to exclude from pylint, for example: `#pylint: disable=no-member, invalid-name, line-too-long`

Use a comment to setup pylint rules for a single file; use [pylintrc](https://stackoverflow.com/questions/28829236/is-it-possible-to-ignore-one-single-specific-line-with-pylint) to do it for all files

Use a simple set of overrides to show the minimal actionable results: `pylint --reports n --score n foo.py`

### Logging

Log all method locals and method args

### String Concat

Use `''.join(foo, bar)` instead of `foo + bar` to distinguish string manipulation from arithmetic and for easier portability to other languages

### Pattern Matching

Pattern Matching treats code as data, for example, the word `event` for an event handler can use pattern matching instead of a dispatch system:

```
def handle(event):
    match event:
        case {"type": "on_click", "target": "button"}:
            return handle_button_click()
        case {"type": "on_timeout", "duration": d} if d > 5:
            return handle_long_timeout(d)
        case {"type": "callback", "status": "success"}:
            return finalize_callback()
```

### Multiple Dispatch

Use polymorphism to implement the multiple dispatch pattern:
<pre>
class Animal:
    def speak(self):
        pass

class Dog(Animal):
    def speak(self):
        return "Woof!"

class Cat(Animal):
    def speak(self):
        return "Meow!"

def make_animal_speak(animal: Animal):
    return animal.speak()
</pre>


Use the `split` and `replace` methods in tandem multiple times for simple pattern matching. For example:
<pre>
# Split the connection string into components
# example:
# postgresql://fakeuser:fakepassword@example.com:5432/fakedbname
_, username, password_and_host, port_and_dbname = self.cstring.split(':')
username = username.replace("//","")
password, host = password_and_host.split('@')
port, dbname = port_and_dbname.split('/')
# Copy password to paste during interactive prompt
</pre>

Use the `RegExp` module for complex strings and JSONPath(https://pypi.org/project/jsonpath/) and JSONPointer (https://pypi.org/project/jsonpointer/) for everything else to avoid complex if/else/elif or case logic


### Boxing

Use autoboxing via the box module(https://pypi.org/project/python-box/) to normalize access to nested key/value pairs

Use __getattr__ to access methods within the box-python lib(https://github.com/cdgriffith/Box/blob/master/test/test_box.py#L856)

### Nesting

Rewrite repetitive statements that use nested parentheses as decorators

Rewrite statements that use boolean `or` logic as addition: 
<pre>
# before
if foo or bar:

# after
if foo + bar == 1
</pre>

### Typos

List your assumptions to find typos in terms of:
* Prefix spelling mistakes
* Suffix spelling mistakes
* Hyphenation
* Pluralization

### Type Checking

Use [pydantic + jsonschema](https://github.com/pydantic/pydantic/discussions/5135)

### Boolean Algebra

Use multiple dispatch(https://pypi.org/project/multipledispatch/) instead of if/else/elif or case logic to handle method calls which need to handle both structured and unstructured data

### Safe Subset
Use a [safe subset](https://restrictedpython.readthedocs.io/en/latest/idea.html)

### State

Use the [truths](https://pypi.org/project/truths/) module to encapsulate boolean logic:

### Data

Use [adapters](https://pypi.org/project/pyDataBridge/) to maintain API conpatibility layers

Use [featuretools](https://pypi.org/project/featuretools/) to generate mock data

```
from truths import Truths

# Define your Boolean expressions
expressions = ['(a and b)', 'a and b or x', 'a and (b or x) or d']

# Generate the truth table
my_table = Truths(['a', 'b', 'x', 'd'], expressions)
print(my_table)
```

## Pip vs Poetry
```
differences:
  - dependency_resolution:
      poetry:
        description: Uses a sophisticated dependency resolver and lockfile (poetry.lock), which can lead to failures (e.g., timeouts, conflicts) in workflows.
        issues:
          - Resolving dependencies may hang indefinitely.
          - Lockfile conflicts across environments.
      pip:
        description: Relies on requirements.txt, which simplifies installation and reduces dependency resolution complexity.
  - keyring_support:
      poetry:
        description: Integrates with keyring for credential management, which can fail if no valid keyring backend is found.
      pip:
        description: Does not rely on keyring, avoiding such issues.
  - virtual_environment_management:
      poetry:
        description: Automatically creates and manages virtual environments, which can cause conflicts in GitHub Actions.
        issues:
          - Virtualenv creation failure due to restricted access.
          - Path mismatches between runners.
      pip:
        description: Does not inherently manage virtual environments and works directly in the provided environment.
  - configuration_complexity:
      poetry:
        description: Requires additional configurations, such as experimental features or disabling keyring in workflows.
      pip:
        description: Simpler setup with fewer configurations needed.
  - caching_dependencies:
      poetry:
        description: More challenging due to reliance on poetry.lock and virtualenvs cache (~/.cache/pypoetry/virtualenvs).
        issues:
          - Improper caching may lead to redundant installations or failures.
      pip:
        description: Simpler caching using ~/.cache/pip, which is more reliable.
  - dependency_sources:
      poetry:
        description: Supports Git-based dependencies and additional repositories, but may cause issues such as Git protocol errors.
      pip:
        description: Handles Git-based dependencies with fewer issues.

summary:
  poetry:
    description: Advanced package management with sophisticated features like dependency resolution and keyring integration, but can complicate GitHub Actions workflows.
  pip:
    description: Simpler and more minimalistic package management, avoiding many of the issues Poetry encounters in workflows.
```
### Install pip-audit

Add `pip-audit` to your requirements.txt and run it as part of the CI build to find vulnerabilities in installed modules

### Poetry branch based development of a private repo

# foo = { git = "ssh://git@github.com/bar/baz.git", branch = "develop" }

### Poetry Github token SSH integration

https://stackoverflow.com/questions/68446604/how-to-specify-github-access-token-in-pyproject-toml-with-an-environment-variabl

### Verbose poetry

Run `poetry install -vvv` to turn on verbose mode for troubleshooting errors

### Upgrade poetry

Run `poetry lock --no-update` to update poetry

### Clean up Dependencies

* Move `devdependencies` to `dependencies` if they are only needed for runtime (boto3, jinja)
* Move `dependencies` to `devdependencies` if they are only needed for build time and testing(pytest, urllib3)
* Make sure there is no overlap between `dependencies` and `devdependencies`
* Pin dependencies using `<` if there are compatibility issues

### Optimize Deployment
* Modules should be zipped to compress the deployed package
* Make sure lockfiles are in the deployed package

### Optimize Configuration
* Make sure variable interpolation is using the correct syntax for XML/JSON/YAML files
* Use functions instead of any other data type if there is an option
* Make sure quotation marks are consistent (double vs single, unix vs windows)
* Use a list instead of a dictionary if the spec requires a list
 
### Use memoization as a poor man's idempotency
* Memoize lambda success results to prevent duplicate database entries
* Memoize lambda error results to prevent false negatives

### Use sums of boolean values instead of `and`/`or` clauses

If you have conditions based on multiple boolean values, add up the sum of the boolean values rather than using complex logic:

<pre>
# Replace this:
if a or b:
# With this:
if a + b == 1:

# Replace this:
if a and b:
# With this:
if a + b == 2:
</pre>

### Raise if you do not get the type you expected

Use `type` to verify assumptions; if they are not true, raise an exception:

<pre>
    if bool(type(meta) is dict) + bool(type(meta) is list) !== 1
        raise Exception('Wrong')
</pre>

### Raise `TypeError` or `ValueError` instead of a generic error

Use `NameError`, `TypeError` or `ValueError` to make exceptions more specific for class, type, or value related code respectively:

    class MyException(Exception):
        pass

### Use assert to raise errors for impossible calculations

<pre>
# no matter what, discounted prices cannot be lower than 0 or higher than the listed price
assert 0 <= price <= product['price']

# check if the value of `a plus b` is less than 3
assert a + b < 3, f'No, the answer is {a + b}, which means someone changed the input types from boolean to integer'

# assert a numeric string is numberic
def add_dollar_sign(numeric_string):
    assert numeric_string.isnumeric(), 'Not a numeric string'
    return '$' + numeric_string
</pre>


### Combine logging with uncaught exceptions to trace unexpected errors
<pre>
def excepthook(*args):
  logging.getLogger().error('Uncaught exception:', exc_info=args)

sys.excepthook = excepthook

assert 1==2, 'Something went wrong'
</pre>

### Use __init__ to share globals
<pre>
"""
Foo
"""
import os
from foo import Foo
import requests

foo_api_secrets = get_secret("foo")
foo_token = foo_secrets["token"]
foo = Foo(token=foo_token)
</pre>

<pre>
from util.foo import foo
</pre>

### Use comments to determine method scope
Add comments first to avoid scope creep

Add a README and link to it in the comments for mission critical details
Money 

Use Markdown within comments to add complex mixed content, like tables

### Use absolute imports instead of relative imports
Instead of:
<pre>

from . import hubspot
</pre>

Use the name of the top-level directory instead:
<pre>
from foo.bar import hubspot
</pre>

Even if the name of the directory matches the name of the module:
<pre>
from foo.hubspot import hubspot
</pre>

### Use eval to convert a string to a list

<pre>
foo = '[[1]]'
bar = eval(foo)
type(bar)
</pre>


### Check how many times a string is found in a list
<pre>
lst = [1, 2, 3, 'Alice', 'Alice']

indices = [i for i in range(len(lst)) if lst[i]=='Alice']

print(indices)
</pre>

### Convert a one member tuple to a string for use with the DBAPI:
<pre>
if isinstance(foo, tuple) and len(foo) == 1:
   bar = str(foo).replace(",","")
</pre>

### Convert a multi member tuple to a dict for use with the DBAPI:
<pre>
   baz = [dict(bar) for bar in foo]
</pre>

### Use return statements instead of assignment statements with the `or` clause
<pre>
return {"foo": foo or "N/A"}
</pre>

vs
<pre>
try:
   foo = bar
except Exception as e:
   foo = "N/A"
   print e
</pre>

Use asyncio instead of threads to avoid running out of processes

### Use specific exceptions when using except clauses
* Use library specific exceptions instead of the generic Exception class
* Create custom Exception classes when writing user-defined modules
* Use Python's built-in Exception classes when you expect a specific exception
 
### Custom Exception
<pre>
import argparse

class MyArgumentParser(argparse.ArgumentParser):
    def error(self, message):
        raise argparse.ArgumentError(None, message)

parser = MyArgumentParser(description="Example parser")
parser.add_argument('arg', type=str, help='An argument')

try:
    args = parser.parse_args()
except argparse.ArgumentError as e:
    print(f"Argument error: {e}")
</pre>

### Use nested try/except blocks to swallow errors:
<pre>
try:
    foo
    try:
        bar
    except Exception as e:
        print("inner")
except Exception as e:
    print("outer")</pre>
</pre>

### Use urllib3.exceptions.ConnectionResetError in an except block to implement a retry mechanism
<pre>
except urllib3.exceptions.ConnectionResetError:
     print(f"ConnectionResetError encountered. Retrying {retries}/{max_retries}...")
     time.sleep(retry_delay)
     if retries < max_retries:
         foo(bar, baz)
     else:
         raise("Max retries reached. Stopping")
</pre>

### Use raise and except to make non-200 responses throw exceptions
<pre>

</pre>

## Guard Clause Pattern
```
result_a = None
try:
    result_a = method_a()
except Exception as e:
    handle_error_a(e)
    return  # or raise

try:
    result_b = method_b(result_a)
except Exception as e:
    handle_error_b(e)
```

### Use finally to print logs and timing statistics
<pre>
    try:
        foo = bar
    except:
        bar = baz
    finally:
        print(foo)
        print(bar)
        print(baz)
</pre>

### Use the following built-ins to distinguish strings:
<pre>
int(min("0", "hi")) # if you expect a numeric string, but get a alphanum string, this returns 0

str(max("9999", "A")) # if you expect a alphanum string, but get a numeric string, this returns 9999
</pre>

### If you have a list of dictionaries, use max to count the largest:
<pre>
list(str(int((max(bool(dict([("foo","")])),bool(dict([("bar","")])))))))
</pre>

### If a sequence is length zero, it is falsy, so no need to check  > 0

<pre>
search result = []

if foo:
    print(f"foo is empty: {len(foo)}")
</pre>

### If you check the length of a dictionary, it will return the number of keys

<pre>
   foo = {"hi":"mom","my":"name","is":"kid"}
   print(f"number of keys in foo: {len(foo)}")
</pre>

### Use getattr to check for existence in an object

foo = str(getattr(name, 'first_name', None))

### Use a dictionary for caching
<pre>
foo_cache = {}

if str(first_name) not in name_cache:
   new_name = search_name(first_name)
   if new_name:
       name_cache["first_name"] = new_name
</pre>

### Use the `lru_cache` decorator for caching function call results
<pre>
from functools import lru_cache

@lru_cache(maxsize=100)
def get_foo(id: str, version: Optional[str] = None):
    """
    Foo
    """
    if not id:
        raise ValueError(f"ID not found: {id}")

    return registry.get(id, version)
</pre>
        
### Use .get() and `or` to search dictionaries
<pre>
# if get() returns None, the or statement will return a string which can be parsed by the `in` operator
if str(foo) not in (bar.get("baz", "") or ""):
    bar["baz"] = str(foo)
</pre>

### Use `split` and `join` rather than string manipulation
<pre>
number_list = ["1 2 3 4 "].strip().split(' ')
# remove extra whitespace between list indices
normalized_number_list = [index.strip() for index in number_list]
normalized_number_list.remove(4)
# convert list back to a string 
foo = " ".join(normalized_number_list)
# use the new length as a separate variable
foo_length = len(normalized_number_list)
</pre>

### Use str(), int() and min() to defensively add numbers
<pre>
# Normalize all inputs as a string
foo = str("error")
bar = str(1)
# fallback to the numeric value if casting both as an integer fails
try:
    baz = int(foo) + int(bar) 
except:
    baz = int(min(foo, bar))
</pre>

### Logging to stdout and stderr

<pre>
import logging
logging.info('This is the existing protocol.')
FORMAT = "%(asctime)-15s %(clientip)s %(user)-8s %(message)s"
logging.basicConfig(format=FORMAT)
d = {'clientip': '192.168.0.1', 'user': 'fbloggs'}
logging.warning("Protocol problem: %s", "connection reset", extra=d)
</pre>

## Fundamentals

isinstance => instanceOf

min/max => type coercion

repr => valueOf / toString

assert => console.assert

with => context scoping

>The with statement makes access to named references inefficient, because the scopes for such access
cannot be computed until runtime. 

Use strict standards for loops:
* use a break to get out of a loop, especially if it uses recursive calls
* check a loop variable is a list before iterating
* check a loop variable has more than the zero index before iterating; otherwise change the type to a dictionary

Use the following pattern to create a switch/case statement:

<pre>
from collections import namedtuple

Case = namedtuple('Case', ['condition', 'code'])

cases = (Case('i > 0.5',
            """print 'greater than 0.5'"""),

         Case('i == 5',
            """print 'it is equal to 5'"""),

         Case('i > 5 and i < 6',
            """print 'somewhere between 5 and 6'"""))

def switch(cases, **namespace):
    for case in cases:
        if eval(case.condition, namespace):
            exec(case.code, namespace)
            break
    else:
        print 'default case'

switch(cases, i=5)
</pre>

Use the following pattern to create a default value:

<pre>
>>> li1 = None
>>> li2 = [1, 2, 3]

#  li1 is None so li2 is assigned 
a = li1 or li2
</pre>

## Gotchas
If you define a method with a default argument, its mutations will be cached, and all future calls will merge the new data and the mutated data.

Use `None` as a default argument to avoid this.

If you bind a default value to a lambda, it will be bound to the method:

    f = lambda x=x: x

Decorating a Python method with `staticmethod` ensures that `self` will not be provided as an argument. Unlike other methods in Python, the first argument is always the class object.

Use the following argument to the print statement to clear the output buffer: `flush=true`
<pre>
for i in range(10):
    print(i, end=" ", flush=True)
    time.sleep(.2)
    print()
</pre>

Use `raise` to bubble up errors raised in a `try` clause:

<pre>
try:
    raise NameError('HiThere')
    except NameError:
        print('An exception flew by!')
        raise
</pre>

Use `if/else` and `raise` inside a `try` clause to conditionally bubble up non-programmatic errors in a REST API:

<pre>
try:
   if foo:
       return jsonify({"foo":str(foo)})
   else:
       raise Exception(f'foo is None so the response cannot be parsed')
except Exception as e:
   return jsonify({"exception": str(e)})
</pre>

Use the build environment variable and `try/except` blocks to create fallback responses for QA/Test environments:

<pre>
try:
    foo(os.getenv('BENV'))
except Exception as e:
    if bool(os.getenv('WORKER')):
        return {"error": e, status: 500}
    else:
        return {"data": [], status: 500}
</pre>
  
Use SQL regexp methods as a first resort, and `re` as a second resort (JS as a last resort) to do complex string manipulation:

<pre>
import re

class Solution(object):
    
    def __init__(self):
        self.email_cache = {}
    
    def uniqueLocalName(self, email):
        sanitized_plus = re.sub('\+([^@]+)', '', email)
        unsanitized_local_name, domain_name = re.split('@', sanitized_plus)
        sanitized_local_name = re.sub(r'([^\.]+)\.?', r"\1", unsanitized_local_name)
        sanitized_email = sanitized_local_name + '@' + domain_name
        print(sanitized_email)
                                 
        if sanitized_email not in self.email_cache:
            self.email_cache[sanitized_email] = sanitized_email
            

    def numUniqueEmails(self, emails):
        """
        :type emails: List[str]
        :rtype: int
        """
        for email in emails:
            self.uniqueLocalName(email)
            
        return len(self.email_cache.keys())
</pre>

Always catch exceptions when creating lists of dictionaries. If an exception happens, assign it to a variable in the `except` block then return it as a `msg` key/value pair. Otherwise, use the list index as the `msg` value:

<pre>
        try:
            results = None
            payload = []
            results = db_session.execute(query).fetchall()
        except Exception as e:
            print(f'query: {e}')
            results = e
        finally:
            print(f'uuid: {uuid}')

        if isinstance(results, list):
            for idx, row in enumerate(results):
                payload.append(
                    {
                        "id": str(row[0]),
                        "msg": str(idx),
                    }
                )
        else:
                payload.append(
                    {    
                        "id": "",
                        "msg": str(results),
                    }
                )
</pre> 

Use a decorator to create a repeatable method for timing:
<pre>
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start_time = time.time()
        result = func(*args, **kwargs)
        end_time = time.time()
        print(f"Time taken to run {func.__name__}: {end_time - start_time:.4f} seconds")
        return result
    return wrapper

@timer
def example_method():
    # Simulate a task taking some time
    time.sleep(2)
    print("Method execution complete.")

# Call the method
example_method()
</pre>

Use an enum class to store constants:

<pre>
class Day(IntEnum):
    MONDAY = 0
    TUESDAY = 1
    WEDNESDAY = 2
    THURSDAY = 3
    FRIDAY = 4
    SATURDAY = 5
    SUNDAY = 6
</pre>

Run things locally to get stack traces that are obscured by the logging needle in a haystack problem. 

Run everything locally: the database, the application server, and the web server

<pre>
flask dev
</pre>

Use an event loop to control asyncio:

<pre>
import asyncio

def hello_world(loop):
    """A callback to print 'Hello World' and stop the event loop"""
    print('Hello World')
    loop.stop()

loop = asyncio.new_event_loop()

# Schedule a call to hello_world()
loop.call_soon(hello_world, loop)

# Blocking call interrupted by loop.stop()
try:
    loop.run_forever()
finally:
    loop.close()
</pre>

Use type hint to generalize type checking:

<pre>
from typing import Dict, List, Optional

class Node:
    ...

class SymbolTable(Dict[str, List[Node]]):
    def push(self, name: str, node: Node) -> None:
        self.setdefault(name, []).append(node)

    def pop(self, name: str) -> Node:
        return self[name].pop()

    def lookup(self, name: str) -> Optional[Node]:
        nodes = self.get(name)
        if nodes:
            return nodes[-1]
        return None

'''
SymbolTable is a subclass of dict and a subtype of Dict[str, List[Node]].
'''
</pre>


Use Slack webhooks as a poor man's Persistent Logger

## Pydantic
* https://thedataquarry.com/blog/neo4j-python-1/
* https://stackoverflow.com/questions/73075949/using-pydantic-with-xml
* https://www.couchbase.com/blog/validate-json-python-couchbase-capella/

## Marshmallow
<pre>
from marshmallow import Schema, fields

class RSSItemSchema(Schema):
    title = fields.String()
    link = fields.Url()
    description = fields.String()
    pubDate = fields.DateTime()
    guid = fields.String()
</pre>

<pre>
from marshmallow import Schema, fields

class SAMLAssertionSchema(Schema):
    issuer = fields.String()
    subject = fields.String()
    audience = fields.String()
    conditions = fields.String()
    authn_statement = fields.String()
    attribute_statement = fields.String()
</pre>

## Abstract Syntax Tree

<pre>
import ast
import astunparse

class PrintVisitor(ast.NodeTransformer):
    def visit_Print(self, node):
        # Replace the old print statement with a new print function
        new_node = ast.Expr(
            value=ast.Call(
                func=ast.Name(id='print', ctx=ast.Load()),
                args=node.values,
                keywords=[],
            )
        )
        return ast.copy_location(new_node, node)

def convert_print_statements(source_code):
    # Parse the source code into an AST
    tree = ast.parse(source_code)

    # Transform the AST
    PrintVisitor().visit(tree)

    # Generate the new source code from the AST
    new_source_code = astunparse.unparse(tree)

    return new_source_code

# Read the old source code
with open('old.py', 'r') as f:
    old_source_code = f.read()

# Convert the print statements
new_source_code = convert_print_statements(old_source_code)

# Write the new source code
with open('new.py', 'w') as f:
    f.write(new_source_code)
</pre>

## List to CSV

Wrap each list item in braces: `writer.writerow([uuid_str])`

## Docstrings
### Docs as Code
* https://www.writethedocs.org/guide/docs-as-code/
### Best Practices
Use curly braces to do variable substitution within docstrings
<pre>
name = "Foo"
bar = f"""
Hi, {name}!
"""
print(bar)
</pre>

## Index out of range
Use a try/catch block, an initial assignment statement, and a nested try/catch block to test and log index access:

<pre>
try:
     foo = None

        try:
            foo = results["data"]
        except (KeyError, Exception) as e:
            logging.warning(f"failed to get results for: {results}")
        finally:
            foo = foo or {"ok": False}
</pre>

## Formatting

Split the formatting into steps, instead of doing it as a one-liner. For example:

```
import math

amount = math.pi  # Pi, approximately 3.14159...
absolute_amount = abs(amount)  # Still 3.14159...
formatted_amount = "$" + ("%0.2f" % absolute_amount)
print(formatted_amount)  # Output: "$3.14"
```

## Open Source Ownership and Auditing
* https://github.com/di
* https://github.com/pypa/pip-audit

## Glossary
* https://wiki.python.org/moin/PythonGlossary
* https://wiki.c2.com/?PythonLanguage

## Grammar
* https://docs.python.org/3/reference/grammar.html
* https://docs.python.org/3/faq/programming.html
* http://stupidpythonideas.blogspot.com/2016/01/for-each-loops-should-define-new.html

## Gotchas
* https://peteris.rocks/blog/detokenization-in-machine-translation/
* https://rosettacode.org/wiki/Tokenize_a_string_with_escaping
* https://datascience.stackexchange.com/questions/84545/pandas-loads-a-csv-file-incorrectly-but-without-throwing-an-error
* https://docs.python.org/3/tutorial/errors.html
* https://wiki.c2.com/?PythonProblems
* https://python-docs.readthedocs.io/en/latest/writing/gotchas.html
* http://python-notes.curiousefficiency.org/en/latest/python_concepts/import_traps.html
* https://www.hackerfactor.com/blog/index.php?/archives/825-8-Reasons-Python-Sucks.html

## Data Model
* https://docs.micropython.org/en/latest/genrst/core_language.html
* https://www.oreilly.com/library/view/fluent-python/9781491946237/ch01.html
* http://www.srikanthtechnologies.com/blog/python/mro.aspx

## pip
* https://stackoverflow.com/questions/13270877/how-to-manually-install-a-pypi-module-without-pip-easy-install
* https://stackoverflow.com/questions/5226311/installing-specific-package-versions-with-pip

## __init / sys.path
* https://copdips.com/2018/06/import-python-module-with-sys-path-when-without-init-file.html
* https://askubuntu.com/questions/470982/how-to-add-a-python-module-to-syspath
* https://unix.stackexchange.com/questions/10113/configure-python-to-include-another-directory-when-looking-for-packages
* http://wiki.micropython.org/Importing-Modules

## command-line args
* https://opensource.com/article/17/3/python-tricks-artists-interactivity-Python-scripts

## Executable Scripts as Modules

Separate the `__main__` logic for the module itself. For example:

<pre>
def my_function():
    # Your function implementation here

if __name__ == "__main__":
    # Code to run when the script is executed directly
    print("This will only run if you run the script explicitly, not import it")
</pre>


## Activestate
* https://medium.com/better-programming/how-do-you-split-a-list-into-evenly-sized-chunks-952c4c22e762
* http://code.activestate.com/recipes/425397-split-a-list-into-roughly-equal-sized-pieces/
* http://code.activestate.com/recipes/303279-getting-items-in-batches/
* http://code.activestate.com/recipes/579075-de-chunk-and-decompress-http-body/

## Recipes
* http://code.activestate.com/recipes/496716-a-dict-proxy-metaclass/
* https://medium.com/@hrishikesh.pandey9955/how-to-escape-the-circular-import-in-python-5a0f986ddf55
* https://docs.python.org/3/reference/datamodel.html
* https://www.python.org/doc/essays/metaclasses/
* https://en.wikibooks.org/wiki/Python_Programming/Reflection

## Modulino Advantages
- **no side effects at import time** *(nothing executes automatically when the module is imported, ensuring predictable behavior)*  
- **predictable, pure logic** *(functions operate only on their inputs and produce outputs without hidden dependencies)*  
- **deterministic business logic** *(the same inputs always produce the same outputs)*  
- **idempotent behavior** *(repeated execution produces the same result without accumulating changes)*  
- **no hidden state** *(no reliance on global variables or mutable module‑level data)*  
- **deterministic mapping from input → output** *(a stable, reviewable relationship between what enters the function and what leaves it)*  
- **unit‑testable without Airflow** *(logic can be tested using standard Python tests without importing Airflow)*  
- **direct tests** *(tests that call the function itself rather than the orchestration layer)*  
- **test clarity** *(tests are easy to read and understand because the logic is isolated)*  
- **test‑driven DRY patterns** *(shared logic can be tested once and reused without duplication)*  
- **thin and testable handler** *(the Lambda handler contains minimal logic, making it easy to test the real work separately)*  
- **pure unit tests** *(tests that do not require mocking external systems or frameworks)*  
- **event‑shape handling** *(the function clearly defines and validates the structure of the input event)*  
- **side‑effect‑free functions** *(functions that do not modify external systems or shared state)*

## CMIS
* https://python.hotexamples.com/examples/cmislib.model/CmisClient/-/python-cmisclient-class-examples.html
* https://pypi.org/project/cmislib3/

## Reflection
* https://stackoverflow.com/qugamstions/10875442/possible-to-change-a-functions-repr-in-python
* https://stackoverflow.com/questions/1350397/java-equivalent-of-python-repr
* https://chrispenner.ca/posts/python-tail-recursion

## Sample Projects
* https://github.com/pallets/flask/blob/master/setup.py
* https://github.com/Delgan/loguru/blob/master/setup.py
* https://github.com/edgewall/trac/blob/trunk/setup.py
* https://elder.dev/posts/open-source-virtual-background/

## Sample setup.py

<pre>
from distutils.core import setup
from setuptools import find_packages

setup(
    name="foobarbaz",
    version="0.9.8",
    description="utility belt",
    author="Foo Bar Bazman",
    author_email="foobarbaz@http://foobarbaz.example.com",
    url="",
    packages=find_packages(),
    package_data={'config': ['README.md']}, # full path: ~/foobarbaz/config/README.md
    install_requires=[
        "hubspot-api-client==3.4.2",
        "python-box>=5.3.0",
        "stripe==2.42.0",
    ],
)
</pre>

<pre>
from typing import Dict, List, Optional

class Node:
    ...

class SymbolTable(Dict[str, List[Node]]):
    def push(self, name: str, node: Node) -> None:
        self.setdefault(name, []).append(node)

    def pop(self, name: str) -> Node:
        return self[name].pop()

    def lookup(self, name: str) -> Optional[Node]:
        nodes = self.get(name)
        if nodes:
            return nodes[-1]
        return None

SymbolTable is a subclass of dict and a subtype of Dict[str, List[Node]].
</pre>

### Callable vs Non-Callable Native Properties

<pre>
my_string = "Hello, World!"
string_methods = [method for method in dir(my_string) if callable(getattr(my_string, method))]
print("String methods:")
for method in string_methods:
    print(method)
</pre>

### Wrapper Method
Use a class to return a method wrapped in your own library rather than a method to avoid returning a function that has to be called rather than a class which includes the method as a property:

<pre>
import bar

def foo:
    return bar

# import foo
# foo = foo()
# baz = foo.bar(True)
</pre>

<pre>
import bar

class Foo:
    def __init__(self):
        self.bar = bar

## import Foo
foo = Foo()
baz = foo.bar(True)
</pre>

### Import Error Handling
<pre>
import traceback
import importlib

def find_bar_variable(module_path):
    try:
        # Import the module dynamically
        module = importlib.import_module(module_path)

        # Check if 'bar' is a callable attribute (method or function)
        if hasattr(module, 'bar') and callable(getattr(module, 'bar')):
            # Call the 'bar' method and print the returned value
            result = getattr(module, 'bar')()
            print(f"Variable returned by 'bar': {result}")
        else:
            print("Method 'bar' not found in the module.")
    except Exception as e:
        print(f"Exception occurred: {e}")
        traceback.print_exc()
    finally:
        print(f"Call Stack: {traceback.print_stack()}")

# Example usage:
module_path = 'your_module_name'  # Replace with the actual module name or file path
find_bar_variable(module_path)
</pre>

### Class and Method Definitions

* DECOUPLE, Decouple, decouple
* Use Class definitions to organize state, define naming conventions, and enforce the order of operations
* Use arguments to make things testable

### Testability
#### Goal: Flatten FHIR trees into HL7 v2 flat segments.

Avoiding Duplicates:
- Track each FHIR resource by its unique ID.
- Maintain a "seen" set during flattening.
- Only emit one HL7 v2 segment per unique resource ID.
- For repeating elements, use index-based repetition numbers.

Ensuring Idempotency:
- Flattening must be deterministic.
- Same input tree -> same HL7 v2 output.
- Use stable ordering (alphabetical or schema order).
- Never rely on Python dict iteration order unless frozen.

Ensuring Testability:
- Provide a pure function: flatten(fhir_obj) -> hl7v2_segments.
- No global state.
- No timestamps or random values.
- Unit tests compare exact segment strings.

#### Goal: Convert FHIR arrays into HL7 v2 field repetitions.

Avoiding Duplicates:
- Use array index as repetition index.
- Do not re-emit the same element twice.
- Hash each element; skip if hash already seen.

Ensuring Idempotency:
- Repetition order must be stable.
- Sorting rules must be explicit.
- Re-running the conversion must produce identical output.

Ensuring Testability:
- Provide a function: collapse_array(arr) -> "val1~val2~val3".
- Test with arrays in different orders.
- Test with duplicate values.

#### Goal: Replace FHIR references (Patient/123) with HL7 v2 identifiers.

Avoiding Duplicates:
- Cache resolved references.
- If the same reference appears twice, reuse the same ID.
- Never re-resolve a reference that was already mapped.

Ensuring Idempotency:
- Reference resolution must be deterministic.
- If a reference cannot be resolved, emit a stable placeholder.
- Never generate new IDs during retries.

Ensuring Testability:
- Provide a function: resolve_reference(ref) -> id.
- Mock the reference lookup layer.
- Test missing references, circular references, and duplicates.

#### Goal: Ensure HL7 v2 segments appear in the correct order.

Avoiding Duplicates:
- Maintain a segment emission log.
- If a segment type is only allowed once (e.g., MSH), block duplicates.
- For repeating segments (OBX), enforce index-based ordering.

Ensuring Idempotency:
- Segment ordering must be rule-driven, not data-driven.
- Use a fixed ordering table: ["MSH", "PID", "PV1", "ORC", "OBR", "OBX"].
- Re-running the emitter must produce byte-identical output.

Ensuring Testability:
- Provide a function: order_segments(list) -> ordered_list.
- Test with shuffled input.
- Test with missing segments.
- Test with extra segments.

#### Goal: Expand HL7 v2 flat data into structured FHIR resources.

Avoiding Duplicates:
- Use segment index + field index as a unique key.
- Only create one FHIR resource per unique HL7 v2 segment.
- Deduplicate identifiers by system+value.

Ensuring Idempotency:
- Same HL7 v2 input -> same FHIR JSON output.
- Use stable UUID generation (namespace-based UUID5).
- Never generate random UUIDs.

Ensuring Testability:
- Provide a function: expand_v2(segment) -> fhir_resource.
- Test with repeated segments.
- Test with missing fields.
- Test with out-of-order segments.

#### Goal: Store fields that cannot be mapped cleanly.

Avoiding Duplicates:
- Hash the raw field value.
- If the same unmappable field appears twice, store only once.
- Use a stable extension URL or Z-segment name.

Ensuring Idempotency:
- Extension or Z-segment must be generated deterministically.
- Use stable naming: "extension-<hash>".
- Never generate random suffixes.

Ensuring Testability:
- Provide a function: wrap_unmappable(raw) -> envelope.
- Test with identical raw values.
- Test with different raw values.
- Test with empty or null values.

#### Goal: Convert HL7 v2 segments into structured FHIR resources.

Avoiding Duplicates:
- Use segment index as a unique key.
- If two segments map to the same FHIR resource type, merge fields.
- Deduplicate identifiers and codes.

Ensuring Idempotency:
- Pattern matching must be deterministic.
- Use explicit regex rules for each segment type.
- Never infer structure based on order alone.

Ensuring Testability:
- Provide a function: infer_structure(segment) -> dict.
- Test with malformed segments.
- Test with repeated segments.
- Test with ambiguous patterns.

#### Goal: Normalize all formats into a single internal Python model.

Avoiding Duplicates:
- Use primary keys inside the model.
- Deduplicate identifiers and references.
- Merge resources with the same logical ID.

Ensuring Idempotency:
- Canonical model must be stable.
- Same input -> same canonical representation.
- No timestamps or random values allowed.

Ensuring Testability:
- Provide a function: to_canonical(input) -> model.
- Test round-trip: v2 -> model -> v2.
- Test round-trip: FHIR -> model -> FHIR.
- Test mixed input ordering.

#### Goal: Ensure every transformation is predictable and testable.

Avoiding Duplicates:
- No global caches.
- No implicit state.
- All deduplication must be explicit in function arguments.

Ensuring Idempotency:
- Pure functions guarantee idempotency.
- No hidden state means retries produce identical results.

Ensuring Testability:
- Pure functions are trivial to unit test.
- No mocks required for internal logic.
- Snapshot tests can compare exact output.

#### Goal: Ensure deterministic ordering and identity.

Avoiding Duplicates:
- Use hashing to detect duplicates.
- Use stable sort keys to avoid reordering.

Ensuring Idempotency:
- Stable sort + stable hash = deterministic output.
- No randomness, no time-based ordering.

Ensuring Testability:
- Provide a function: stable_sort(list) -> list.
- Test with shuffled input.
- Test with duplicates.
- Test with identical elements.

### Method Tracing

<pre>
import sys
from functools import wraps

class TraceCalls(object):
    """ Use as a decorator on functions that should be traced. Several
        functions can be decorated - they will all be indented according
        to their call depth.
    """
    def __init__(self, stream=sys.stdout, indent_step=2, show_ret=False):
        self.stream = stream
        self.indent_step = indent_step
        self.show_ret = show_ret

        # This is a class attribute since we want to share the indentation
        # level between different traced functions, in case they call
        # each other.
        TraceCalls.cur_indent = 0

    def __call__(self, fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            indent = ' ' * TraceCalls.cur_indent
            argstr = ', '.join(
                [repr(a) for a in args] +
                ["%s=%s" % (a, repr(b)) for a, b in kwargs.items()])
            self.stream.write('%s%s(%s)\n' % (indent, fn.__name__, argstr))

            TraceCalls.cur_indent += self.indent_step
            ret = fn(*args, **kwargs)
            TraceCalls.cur_indent -= self.indent_step

            if self.show_ret:
                self.stream.write('%s--> %s\n' % (indent, ret))
            return ret
        return wrapper

And here's how we can use it:

@TraceCalls()
def iseven(n):
    return True if n == 0 else isodd(n - 1)

@TraceCalls()
def isodd(n):
    return False if n == 0 else iseven(n - 1)

print(iseven(7))
</pre>

## System Level Exception Handling
<pre>
import sys

def custom_exception_hook(exctype, value, traceback):
    print(f"Caught {exctype.__name__}: {value}")
    # Handle the exception or perform other actions here

# Set the custom exception hook
sys.excepthook = custom_exception_hook

# Your code goes here...
# Any unhandled exceptions will now be caught by the custom_exception_hook.
</pre>

## tuples

Use tuples to return multiple values and implement multiple dispatch based on the method signature of a class method

* https://www.tutorialspoint.com/how-to-concatenate-tuples-to-nested-tuples-in-python

## metaclasses

Creating a metaclass can allow you to add behavior to a class, for example, adding dot notation to a dictionary:

## 1st party vs 3rd party libraries

### Rationale
* Look for a first party library first
* If there is one, try it
* If not, look for a third party library second
* If there is one, try it
* Otherwise, build one yourself
* Open source it

<pre>
class DotDict(dict):
    def __getattr__(self, attr):
        return self.get(attr)

    def __setattr__(self, key, value):
        self[key] = value

    def __delattr__(self, item):
        if item in self:
            del self[item]
</pre>

which can be used like this:

<pre>
d = DotDict()
d.foo = 'bar'  # equivalent to d['foo'] = 'bar'
print(d.foo)  # equivalent to print(d['foo'])
</pre>

### DMARC/DKIM/SPF
```
title = "FAQ — Python libraries for SPF, DKIM, and DMARC (annotated)"

[[libraries]]
name = "dnspython"
purpose = "DNS lookups (TXT / MX / _domainkey)"
notes = "Used to resolve DNS records required by SPF, DKIM, and DMARC checks."
spec_refs = ["RFC 1035 - DNS resource records and TXT handling"]

[[libraries]]
name = "dkimpy"
purpose = "DKIM signing and verification"
notes = "Implements DKIM message signing and verification behavior."
spec_refs = ["RFC 6376 - DKIM signature format, canonicalization, selector lookup, verification"]

[[libraries]]
name = "pyspf"
purpose = "SPF policy evaluation"
notes = "Performs SPF evaluation and returns SPF results for SMTP transactions."
spec_refs = ["RFC 7208 - SPF record syntax, mechanism semantics, evaluation rules"]

[[libraries]]
name = "checkdmarc"
purpose = "DMARC and SPF auditing"
notes = "High-level auditor: parses DMARC and SPF, counts SPF DNS lookups, flags misconfigurations, exports reports."
spec_refs = ["RFC 7489 - DMARC policy semantics and reporting"]

[[specs]]
name = "DNS"
rfc = "RFC 1035"
focus = "Resource records, TXT records, name resolution behavior"
usage = "Resolve _domainkey and _dmarc names; fetch TXT records for SPF/DKIM/DMARC."

[[specs]]
name = "SPF"
rfc = "RFC 7208"
focus = "v=spf1 record syntax, mechanisms (ip4, include, mx, a, exists, etc.), evaluation results"
usage = "Publish and evaluate SPF; observe lookup counting and the 10-lookup guidance."

[[specs]]
name = "DKIM"
rfc = "RFC 6376"
focus = "DKIM-Signature header, canonicalization, selector-based public key lookup, signature verification"
usage = "Sign outbound messages and verify incoming signatures using selector._domainkey DNS TXT records."

[[specs]]
name = "DMARC"
rfc = "RFC 7489"
focus = "DMARC policy publishing (_dmarc TXT), policy tags (p=, rua=, ruf=), policy application and reporting"
usage = "Combine SPF and DKIM results to apply policy; configure aggregate (rua) and forensic (ruf) reporting."

[[integration_pattern]]
step = 1
action = "Resolve DNS records"
tool = "dnspython"
note = "Fetch TXT, _domainkey, and _dmarc records needed for checks."

[[integration_pattern]]
step = 2
action = "Verify DKIM signatures"
tool = "dkimpy"
note = "Validate message-level signatures and canonicalization."

[[integration_pattern]]
step = 3
action = "Run SPF checks"
tool = "pyspf"
note = "Evaluate SPF policy for the connecting IP and envelope sender."

[[integration_pattern]]
step = 4
action = "Apply DMARC policy or run offline audits"
tool = "checkdmarc"
note = "Decide disposition based on SPF/DKIM alignment and DMARC policy; use checkdmarc for bulk audits."

[[operational_tips]]
topic = "SPF lookup limits"
tip = "Count DNS lookups and avoid exceeding the 10-lookup limit; includes mechanisms like include, a, mx, ptr, exists."

[[operational_tips]]
topic = "DKIM key management"
tip = "Securely store private keys, rotate selectors periodically, and ensure DNS publishes the correct public key TXT."

[[operational_tips]]
topic = "DNS reliability"
tip = "Use DNS timeouts and retries to handle transient failures during live validation."

[[operational_tips]]
topic = "DMARC rollout"
tip = "Monitor aggregate reports (rua) before enforcing quarantine or reject policies."

[notes]
disclaimer = "This TOML maps tools and operational guidance to the relevant RFCs. For exact RFC section numbers and authoritative text, consult the RFC documents directly."
next_steps_prompt = "If you want a concise, non-code checklist (runbook) or exact RFC section pointers, reply with 'checklist' or 'rfc sections'."
```

## Metaprogramming
* https://developer.ibm.com/tutorials/ba-metaprogramming-python/

* https://pypi.org/project/phantom-types/

* https://stackoverflow.com/questions/44799976/python-exception-how-does-the-args-attribute-get-automatically-set

* https://airbrake.io/blog/python-exception-handling/attributeerror

* https://rszalski.github.io/magicmethods/

* https://igraph.org/python/doc/abc.ABCMeta-class.html

* https://bugs.python.org/issue5250

## 2to3

2to3 is one good example of a good use of `eval`

* https://github.com/erdc/python/blob/master/Doc/library/2to3.rst
* https://github.com/nvaccess/2to3/tree/master/lib2to3
* https://devtut.github.io/python/dynamic-code-execution-with-exec-and-eval.html#evaluating-a-string-containing-a-python-literal-with-ast-literal-eval
* https://stackoverflow.com/questions/12168978/evalinput-in-python-2to3

## Installation/Upgrading cpython
* https://computingforgeeks.com/how-to-install-python-on-debian-linux/
* https://linuxconfig.org/how-to-change-from-default-to-alternative-python-version-on-debian-linux
* https://www.activestate.com/blog/maintain-or-migrate-the-python-2-migration-conundrum-in-2022/
* https://www.activestate.com/blog/maintain-or-migrate-the-python-2-migration-conundrum-in-2022/
* https://upload.wikimedia.org/wikipedia/commons/9/91/Python_Programming.pdf
 
## pylint
* http://pylint-messages.wikidot.com/messages:e1136
* https://github.com/PyCQA/pylint/issues/289
* http://pylint.pycqa.org/en/latest/technical_reference/features.html#pylint-checkers-options-and-switches
* https://en.wikipedia.org/wiki/Python_syntax_and_semantics
* https://wiki.python.org/moin/Why%20is%20Python%20a%20dynamic%20language%20and%20also%20a%20strongly%20typed%20language
### .pylintrc
#### Disable Reports and all non-error messages
```
[MESSAGES CONTROL]
disable=all
enable=E

[REPORTS]
reports=no
```

#### Bugs
* https://github.com/pylint-dev/pylint/issues/9507
* https://stackoverflow.com/questions/56687286/how-do-i-fix-pylintimport-error-in-visual-studio-code-when-i-try-to-import-cus

## cPython and Stdlib Tests
* https://github.com/python/cpython/blob/main/Lib/test/test_dict.py#L1325
* https://github.com/python/cpython/blob/main/Objects/dictobject.c

## pytest
### Boilerplate
```
class PyTestTmpl:
    """
    Generic pytest template generator for Python keywords.
    Each method returns a pytest test snippet as a string.
    """

    def class_tmpl(self, name="ClassName"):
        return f"""
def test_class_{name.lower()}():
    obj = {name}()
    assert isinstance(obj, {name})
""".strip()

    def def_tmpl(self, name="function"):
        return f"""
def test_{name}():
    result = {name}()  # TODO: add args
    assert result is not None
""".strip()

    def import_tmpl(self, module="module"):
        return f"""
def test_import_{module}():
    import {module}
    assert {module} is not None
""".strip()

    def dunder_import_tmpl(self, module="module"):
        return f"""
def test_dunder_import_{module}():
    mod = __import__("{module}")
    assert mod is not None
    assert hasattr(mod, "__dict__")
""".strip()

    def if_tmpl(self, line=0):
        return f"""
def test_if_branch_line_{line}():
    result = <function>(<true_input>)
    assert result == <expected_true_branch>
""".strip()

    def if_else_tmpl(self, line=0):
        return f"""
def test_if_else_branches_line_{line}():
        assert <function>(<true_input>) == <expected_true>
        assert <function>(<false_input>) == <expected_false>
""".strip()

    def try_except_tmpl(self, line=0):
        return f"""
def test_try_except_line_{line}():
    result = <function>(<input_that_raises>)
    assert result == <fallback_or_error_value>
""".strip()

    def match_tmpl(self, pattern="pattern"):
        return f"""
def test_match_case_{pattern}():
    result = <function>(<value_matching_{pattern}>)
    assert result == <expected_output>
""".strip()

    def yield_tmpl(self, name="generator"):
        return f"""
def test_yield_{name}():
    gen = {name}()
    first = next(gen)
    assert first == <expected_yield_value>
""".strip()

    def raise_tmpl(self, exc="Exception"):
        return f"""
def test_raise_{exc.lower()}():
    import pytest
    with pytest.raises({exc}):
        <function>(<input_triggering_exception>)
""".strip()

    # -------------------------
    # Corrected keyword templates
    # -------------------------

    def assert_tmpl(self, line=0):
        return f"""
def test_assert_condition_line_{line}():
    result = <function>(<input>)
    assert result == <expected_condition>
""".strip()

    def for_tmpl(self, line=0):
        return f"""
def test_for_loop_line_{line}():
    results = []
    for item in <iterable>:
        results.append(<function>(item))
    assert results == <expected_results>
""".strip()

    def with_tmpl(self, line=0):
        return f"""
def test_with_context_line_{line}():
    with <context_manager> as ctx:
        result = <function_under_context>()
    assert result == <expected_value>
""".strip()

    # -------------------------
    # Newly added keyword templates
    # -------------------------

    def async_tmpl(self, name="async_function"):
        return f"""
import pytest
import asyncio

@pytest.mark.asyncio
async def test_async_{name}():
    result = await {name}(<input>)
    assert result == <expected_output>
""".strip()

    def await_tmpl(self, line=0):
        return f"""
import pytest
import asyncio

@pytest.mark.asyncio
async def test_await_line_{line}():
    result = await <async_function>(<input>)
    assert result == <expected_value>
""".strip()

    def lambda_tmpl(self, line=0):
        return f"""
def test_lambda_line_{line}():
    fn = <lambda_expression>
    result = fn(<input>)
    assert result == <expected_output>
""".strip()

    def abc_tmpl(self, name="MyABC"):
        return f"""
from abc import ABC, abstractmethod

def test_abc_{name.lower()}():
    class _Concrete{name}({name}):
        @abstractmethod
        def required_method(self):
            return <expected_value>

    obj = _Concrete{name}()
    result = obj.required_method()
    assert result == <expected_value>
""".strip()

```

### Architecture
```
                               ┌──────────────────────────────┐
                               │        User Test Code         │
                               │  - test_*.py                  │
                               │  - asserts                    │
                               │  - fixtures injected here     │
                               └───────────────▲──────────────┘
                                               │
                                               │ calls
                                               │
                               ┌───────────────┴──────────────┐
                               │         Fixture Layer          │
                               │  - dependency injection        │
                               │  - fixture scopes              │
                               │  - parametrization             │
                               └───────────────▲──────────────┘
                                               │
                                               │ requests fixtures
                                               │
                               ┌───────────────┴──────────────┐
                               │        Plugin System           │
                               │  - built‑in plugins            │
                               │  - third‑party plugins         │
                               │  - conftest.py hooks           │
                               │  - monkeypatch fixture         │
                               └───────────────▲──────────────┘
                                               │
                                               │ receives events
                                               │
                               ┌───────────────┴──────────────┐
                               │         Hook Engine            │
                               │  - pytest_configure            │
                               │  - pytest_collection_modify    │
                               │  - pytest_runtest_call         │
                               │  - pytest_terminal_summary     │
                               └───────────────▲──────────────┘
                                               │
                                               │ triggers hooks
                                               │
                               ┌───────────────┴──────────────┐
                               │       Test Collection          │
                               │  - file discovery              │
                               │  - node creation               │
                               │  - class/function adapters     │
                               └───────────────▲──────────────┘
                                               │
                                               │ produces test items
                                               │
                               ┌───────────────┴──────────────┐
                               │       Test Execution           │
                               │  - run items                   │
                               │  - manage setup/teardown       │
                               │  - capture output              │
                               └───────────────▲──────────────┘
                                               │
                                               │ produces results
                                               │
                               ┌───────────────┴──────────────┐
                               │      Reporting Layer           │
                               │  - terminal output             │
                               │  - JUnit XML                   │
                               │  - HTML reports                │
                               └───────────────▲──────────────┘
                                               │
                                               │ uses
                                               │
                               ┌───────────────┴──────────────┐
                               │      Assertion Rewriter        │
                               │  - rewrites Python asserts     │
                               │  - introspection               │
                               └───────────────▲──────────────┘
                                               │
                                               │ runs inside
                                               │
                               ┌───────────────┴──────────────┐
                               │        Python Runtime          │
                               │  - interpreter                 │
                               │  - import system               │
                               │  - sys.modules                 │
                               └──────────────────────────────┘
```

#### Lifecycle
```
┌──────────────────────────────────────────────────────────────────────────────┐
│                           Developer Edits Code                                │
│                           (github.com repository)                             │
│   Time: 1–30 min (short), 30–120 min (long)                                   │
└───────────────────────────┬───────────────────────────────────────────────────┘
                            │ push branch
                            ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                           Create Pull Request                                 │
│                   (GitHub PR triggers CI/CD pipeline)                         │
│   Time: 1–2 min (short), 2–5 min (long)                                       │
└───────────────────────────┬───────────────────────────────────────────────────┘
                            │ CI starts
                            ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     CI/CD Runs Pytest + Coverage                              │
│          - pytest executes all tests                                           │
│          - coverage summary printed in CI logs                                 │
│   Time: 1–5 min (short), 5–15 min (long)                                       │
└───────────────────────────┬───────────────────────────────────────────────────┘
                            │ developer reads CI output manually
                            ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     Developer Reviews Coverage Report                          │
│          - identifies files with missing coverage                              │
│          - copies file contents locally                                         │
│   Time: 2–10 min (short), 10–30 min (long)                                     │
└───────────────────────────┬───────────────────────────────────────────────────┘
                            │ comments files with test assertions manually
                            ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     Pen and Paper (Outside Infrastructure)                      │
│          - receives file contents                                              │
│          - analyzes missing branches                                           │
│          - write pseudocode for tests                                          │
│          - returns test code to developer                                      │
│   Time: 10–60 sec (short), 1–3 min (long)                                      │
└───────────────────────────┬───────────────────────────────────────────────────┘
                            │ developer receives tests
                            ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     Developer Adds Tests to PR Branch                          │
│          - write tests directly in test branch                                 │
│          - commits and pushes to PR                                            │
│   Time: 1–5 min (short), 5–15 min (long)                                       │
└───────────────────────────┬───────────────────────────────────────────────────┘
                            │ triggers CI again
                            ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     CI/CD Runs Pytest + Coverage Again                         │
│          - new tests executed                                                  │
│          - coverage increases                                                  │
│          - if <100%, loop continues                                            │
│   Time: 1–5 min (short), 5–15 min (long)                                       │
└───────────────────────────┬───────────────────────────────────────────────────┘
                            │ if coverage < 100%
                            └───────────────────────────────┐
                                                            │
                                                            ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│     Loop Back: Developer adds Tests      │
│     (repeat: CI pytest → developer reads → developer writes → developer commits) │
│   Time per iteration: 5–20 min (short), 20–60 min (long)                      │
└──────────────────────────────────────────────────────────────────────────────┘

                                Loop ends when:
                                coverage == 100%

                                PR approved → merged
                                Total time: 10–60 min (short), 1–4 hours (long)
```

### Logging
* https://docs.pytest.org/en/stable/how-to/logging.html
### TDD
* https://blog.ganssle.io/articles/2021/11/pseudo-tdd-xfail.html
* https://softwareengineering.stackexchange.com/questions/382501/whats-the-purpose-of-xfail-tests
* https://blog.ganssle.io/articles/2021/11/pytest-xfail.html
* https://github.com/cdgriffith/Box/blob/master/test/test_box.py#L856

### Best Practices
* Use PytestReturnNotNoneWarning to mark tests that do not return None as outliers

#### Use `yield` based fixtures
`yield` splits a fixture into two phases:
- **Setup phase**: Code before `yield` runs before the test.
- **Teardown phase**: Code after `yield` runs after the test completes, even if it fails.

#### Keep Setup and Cleanup Together
```
@pytest.fixture
def resource():
    # Setup
    obj = acquire_resource()
    yield obj
    # Cleanup
    release_resource(obj)
```
#### Use Context Managers when available
```
@pytest.fixture
def temp_file():
    with open("temp.txt", "w") as f:
        f.write("data")
        yield "temp.txt"
    os.remove("temp.txt")
```

#### Use module or session scope for expensive fixtures
```
@pytest.fixture(scope="module")
def db_connection():
    conn = setup_db()
    yield conn
    conn.close()
```

#### Simplify Teardown

* Use a mock to avoid the need for CRUD during teardown 

### Test WorkFlow

[Config setup/teardown hooks](https://github.com/pytest-dev/pytest/blob/main/testing/conftest.py)

Comment code to ID mocks: pytester

Create fixture: mocker

Use fixture: pytest.mark.usefixtures

Capture stdout: capfd/capsys

Rerun failed tests: config.cache

Inspect: pytestconfig()

Optimize ENV: https://docs.pytest.org/en/stable/reference/reference.html#environment-variables

### Examples
* https://docs.pytest.org/en/7.1.x/example/simple.html
* https://docs.pytest.org/en/7.1.x/how-to/assert.html
* https://the-examples-book.com/programming-languages/python/pytest
* https://github.com/pytest-dev/pytest/blob/master/testing/test_monkeypatch.py#L49
* https://docs.pytest.org/en/5.4.3/monkeypatch.html?highlight=patch
* https://stackoverflow.com/questions/76176610/second-test-with-pytest-postgresql-still-using-schema-from-first-test
* http://docs.activestate.com/activepython/3.5/pkg/pytest/contents.html
* https://github.com/schireson/pytest-alembic
* https://sarathkumarrs.medium.com/how-to-write-unit-test-in-django-using-pytest-43e68bc46f22
* https://www.patricksoftwareblog.com/monkeypatching-with-pytest/
* https://gist.github.com/alexmic/7482313
* https://gist.github.com/mariocesar/11167b45eb2fd163f6dc0ac341e61de7
* https://github.com/serverstf/python-valve/blob/master/tests/test_api.py
* https://www.linuxjournal.com/content/testing-your-code-pythons-pytest-part-ii
* https://semaphoreci.com/community/tutorials/mocks-and-monkeypatching-in-python

### Runtime test selection
```
"""
# Octokit‑based selective test runner (Python modulino)

This module demonstrates how to use GitHub's Octokit API (via PyGithub in Python)
to identify changed files in a pull request or commit range, map them to pytest
test files based on naming conventions, and run only those tests.

## Conceptual workflow
1. Query GitHub for changed files in a PR or commit diff.
2. Filter for Python source modules (e.g., `src/foo.py`).
3. Map each module to its test file (e.g., `tests/test_foo.py`).
4. Run pytest only on those mapped test files.
5. If no matches are found, run the full test suite.

## Usage
- Import this module to access `get_changed_tests()` and `run_tests()`.
- Run directly (`python selective_tests.py`) to execute against the current repo.
- Requires: PyGithub, pytest, and a GitHub token in environment variable `GITHUB_TOKEN`.

"""

import os
import subprocess
from github import Github

def get_changed_files(repo_name: str, pr_number: int):
    """
    ## Step 1: Query GitHub for changed files
    Uses Octokit (PyGithub) to fetch the list of changed files in a pull request.
    """
    token = os.getenv("GITHUB_TOKEN")
    if not token:
        raise RuntimeError("GITHUB_TOKEN environment variable not set")
    gh = Github(token)
    repo = gh.get_repo(repo_name)
    pr = repo.get_pull(pr_number)
    return [f.filename for f in pr.get_files()]

def map_to_tests(changed_files):
    """
    ## Step 2 & 3: Filter and map modules to test files
    Assumes convention: `src/foo.py` → `tests/test_foo.py`
    """
    tests = []
    for f in changed_files:
        if f.startswith("src/") and f.endswith(".py"):
            module_name = os.path.basename(f).replace(".py", "")
            tests.append(f"tests/test_{module_name}.py")
    return tests

def run_tests(test_files):
    """
    ## Step 4 & 5: Run pytest on mapped test files
    Falls back to full suite if no specific tests are found.
    """
    if test_files:
        subprocess.run(["pytest"] + test_files, check=True)
    else:
        subprocess.run(["pytest"], check=True)

if __name__ == "__main__":
    """
    ## Modulino entry point
    When run directly, this script:
    - Reads repo and PR number from environment variables
    - Fetches changed files
    - Maps them to tests
    - Runs pytest accordingly
    """
    repo_name = os.getenv("GITHUB_REPO")
    pr_number = int(os.getenv("PR_NUMBER", "0"))
    changed = get_changed_files(repo_name, pr_number)
    tests = map_to_tests(changed)
    run_tests(tests)
```

## unittest lib
* https://github.com/microformats/xoxo/blob/master/testxoxo.py
* https://gist.github.com/jaysonrowe/4057289
* https://www.gcptutorials.com/post/revolutionizing-qa-ai-powered-unit-test-generation-with-deepseek-r1-and-pytest-framework-step-by-step-guide

## Mock Servers
* https://github.com/alm0ra/mockafka-py 
* https://s3.amazonaws.com/assets.datacamp.com/production/course_15974/slides/chapter2.pdf

## jupyter
* https://pypi.org/project/nba-api/
* https://pypi.org/project/yahoo-fantasy-api/
* https://twitter.com/py_ball_

## numpy
* https://numpy.org/doc/2.0/reference/generated/numpy.genfromtxt.html
* https://cs231n.github.io/python-numpy-tutorial/
* https://www.r-bloggers.com/2012/06/comparing-performance-in-r-foreachdosnow-sas-and-numpy-mkl/

## pandas

### Mitigate the Loss of ACID when moving away from triggers

This document explains what is lost when business logic moves from **database triggers** (which run inside the database transaction) to **middleware** (which runs outside the transaction). It also describes how **dataframe‑based processing** can partially restore correctness, determinism, and recoverability.


#### Overview

Database triggers participate directly in the database’s ACID guarantees. Middleware does not. When logic moves out of the database, the system loses atomic coupling, immediate consistency enforcement, isolation alignment, and unified durability. Dataframe workflows (pandas, Polars, Spark, DuckDB, etc.) can mitigate some of these losses through deterministic batch processing, snapshotting, and idempotent upserts.


#### ACID Impacts and Dataframe Mitigations

| ACID Property | What Is Lost When Moving to Middleware | Dataframe‑Based Mitigations |
|---------------|-----------------------------------------|------------------------------|
| **Atomicity** | The write and its side effects no longer commit or roll back together. Middleware cannot undo a committed write, creating partial‑success states. | Use an **outbox table** loaded into a dataframe. Process rows in deterministic batches and mark them processed using idempotent keys. This simulates atomicity by ensuring side effects occur only after the write is durably logged. |
| **Consistency** | Invariants can no longer be enforced before commit. Invalid or inconsistent writes become visible before middleware reacts. | Run **post‑commit consistency checks** in dataframe batches. Validate constraints, recompute derived fields, and write corrections back using idempotent upserts. |
| **Isolation** | Middleware sees only committed state and may observe interleavings that never existed inside a single transaction. Races become possible. | Snapshot tables into a dataframe using a **repeatable‑read timestamp** or **version column**, then compute all downstream effects from that frozen snapshot. This restores deterministic isolation for middleware work. |
| **Durability** | The database write is durable even if middleware never processes the event. Side effects may be lost or delayed indefinitely. | Read from a **durable event log or outbox** into a dataframe. Persist intermediate results as Parquet/Iceberg. Reprocess safely using idempotent keys to guarantee recoverability. |


#### Why Dataframes Help

- They provide **deterministic batch semantics**, avoiding race conditions.
- They support **idempotent upserts**, preventing duplicate side effects.
- They allow **replayability** from immutable snapshots.
- They enforce **schema‑level validation** that would otherwise have been handled by triggers.

#### Example Pattern

1. A database write inserts a row into an **outbox** table.  
2. Middleware loads the outbox into a dataframe.  
3. The dataframe enforces consistency rules and computes side effects.  
4. Results are written to downstream systems.  
5. Outbox rows are marked processed using idempotent keys.  
6. If the job fails, rerun the dataframe pipeline; idempotency prevents duplication.

This pattern restores much of the safety lost when leaving triggers.


### Type Hints
```
import pandas as pd

def load_data() -> pd.DataFrame:
    # NOTE: Type hints are for static analysis only.
    # Python does not enforce that this function must return a DataFrame at runtime.
    return pd.DataFrame({"id": [1, 2], "value": ["a", "b"]})
```

1. **Use `pandas` for vectorized operations**
   - Replace loops with `.apply()`, `.map()`, or direct column operations.
   - Example: `df['price_with_tax'] = df['price'] * 1.08`

2. **Leverage `numpy` for conditional logic**
   - Use `np.where()` or boolean masking instead of `if`.
   - Example: `df['label'] = np.where(df['score'] > 80, 'High', 'Low')`

3. **Use dictionary mapping for categorical replacement**
   - Avoid `if` chains with `.map()` or `.replace()`.
   - Example: `df['status'] = df['code'].map({'A': 'Active', 'I': 'Inactive'})`

4. **Use `query()` for filtering**
   - Replace loop-based filters with declarative expressions.
   - Example: `df.query("age > 30 and income < 50000")`

5. **Use `groupby()` and aggregation**
   - Avoid manual accumulation loops.
   - Example: `df.groupby('region')['sales'].sum()`

6. **Use `.transform()` with custom functions**
   - Apply transformations without explicit loops.
   - `df['zscore'] = df.groupby('group')['value'].transform(lambda x: (x - x.mean()) / x.std())`

7. **Use `.assign()` for chained column creation**
   - Avoid intermediate steps and branching.
   - `df.assign(tax=df['price'] * 0.08, total=lambda x: x['price'] + x['tax'])`

8. **Use `.pipe()` for functional chaining**
   - Compose transformations cleanly.
   - `df.pipe(clean).pipe(enrich).pipe(summarize)`

9. **Use `.dropna()` and `.fillna()` for null handling**
   - Avoid `if` checks for missing values.
   - `df.fillna(0)`

10. **Use `.style.applymap()` for conditional formatting**
    - Declarative styling without `if`.
    - `df.style.applymap(lambda v: 'color: red' if v < 0 else '')`

11. **Use `merge()` instead of nested loops**
   - Join datasets declaratively.
   - Example: `pd.merge(df1, df2, on='id')`

12. **Use `transform` a la `xsl:apply-templates`

### References
* https://pbpython.com/pandas_transform.html
* https://docs.sdv.dev/rdt/usage/hypertransformer/transformation#transform
* https://www.justintodata.com/pandas-groupby-with-python/
* https://www.dataquest.io/blog/pandas-big-data/
* https://pythonspeed.com/articles/indexing-pandas-sqlite/
* https://sdsawtelle.github.io/blog/output/large-data-files-pandas-sqlite.html
* https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.to_pickle.html
* https://crypto.stackexchange.com/questions/3917/how-to-avoid-a-chicken-and-egg-scenario-with-encrypting-passwords
* https://pypi.org/project/nba-api/

## SQLite
### ASCII Table to Markdown Table
```
#!/usr/bin/env python3
# ascii2md_sqlite.py

Convert an ASCII table (pipe-delimited) into a Markdown table using a
structured intermediate based on sqlite3.

Constraints followed:
- Minimize ad-hoc string/regex parsing by operating on raw bytes for input tokenization.
- Use sqlite3 as the structured store for rows and columns.
- No regular expressions are used.
- Public API: convert_bytes_table(input_bytes) -> markdown_bytes
"""

from typing import List, Tuple
import sqlite3
import io

# ----- Helpers operating on bytes (minimizes string parsing) -----


def _split_row_bytes(row: bytes) -> List[bytes]:
    """
    Split a pipe-delimited row encoded as bytes into trimmed cell bytes.
    Leading/trailing pipes are tolerated.
    """
    # Split on pipe byte, then strip ASCII spaces (32) from ends of each cell.
    parts = row.split(b'|')
    def trim(b: bytes) -> bytes:
        i, j = 0, len(b) - 1
        while i <= j and b[i] == 32:  # space
            i += 1
        while j >= i and b[j] == 32:
            j -= 1
        return b[i:j+1] if i <= j else b''
    return [trim(p) for p in parts if p is not None]  # keep empty cells if present


def _is_separator_line(row: bytes) -> bool:
    """
    Heuristic: a separator line between header and body typically contains
    at least one '-' and only ascii '-', ' ', '|' characters.
    """
    if not row:
        return False
    allowed = set(b"- |")
    s = set(row)
    return s.issubset(allowed) and b'-' in row


# ----- Core converter using sqlite3 -----


def convert_bytes_table(input_bytes: bytes) -> bytes:
    """
    Convert an ASCII pipe-delimited table provided as bytes into a Markdown table (bytes).
    The function:
      - tokenizes rows using bytes operations
      - detects header separator line
      - stores header and body rows into an in-memory sqlite3 table
      - reads back rows and emits a Markdown table as bytes

    Example input (bytes):
      b"| ColA | ColB |\n|------|------|\n| a1   | b1   |\n| a2   | b2   |"

    Returns markdown bytes:
      b"| ColA | ColB |\n|------|------|\n| a1   | b1   |\n| a2   | b2   |"
    """
    # Normalize line endings to \n and split into lines (bytes)
    data = input_bytes.replace(b'\r\n', b'\n').replace(b'\r', b'\n')
    lines = data.split(b'\n')

    # Tokenize into rows of cells (bytes). Keep empty lines out.
    tokenized: List[List[bytes]] = []
    sep_index = None
    for idx, ln in enumerate(lines):
        if not ln.strip():
            continue
        if _is_separator_line(ln):
            sep_index = len(tokenized)
            continue
        cells = _split_row_bytes(ln)
        if not cells:
            continue
        tokenized.append(cells)

    if not tokenized:
        return b''

    # If no explicit separator line found, assume first row is header
    if sep_index is None:
        header = tokenized[0]
        body = tokenized[1:]
    else:
        # separator line splits header (everything before it; usually single row) and body
        if sep_index == 0:
            # nothing before separator: fallback to first tokenized row as header
            header = tokenized[0]
            body = tokenized[1:]
        else:
            header = tokenized[0]
            body = tokenized[1:]  # tokenized already excludes separator rows

    ncols = max(len(header), max((len(r) for r in body), default=0))

    # Ensure header and body rows have consistent column counts by padding with empty bytes
    def _pad_row(r: List[bytes]) -> List[bytes]:
        return r + [b''] * (ncols - len(r))

    header = _pad_row(header)
    body = [_pad_row(r) for r in body]

    # Use sqlite in-memory DB to store rows with column names c0..cN-1
    conn = sqlite3.connect(':memory:')
    cur = conn.cursor()
    cols = ', '.join(f'c{i} TEXT' for i in range(ncols))
    cur.execute(f'CREATE TABLE tbl ({cols})')

    insert_q = f'INSERT INTO tbl VALUES ({", ".join("?" for _ in range(ncols))})'
    # Insert header as a special row with a marker; we will not store header in sqlite table,
    # but keep header separate — keep sqlite for body structured storage and potential queries.
    for row in body:
        # Convert bytes to UTF-8 text safely; replace undecodable bytes
        row_text = [cell.decode('utf-8', errors='replace') for cell in row]
        cur.execute(insert_q, row_text)
    conn.commit()

    # Read rows back to generate markdown table
    # Build ASCII header line and separator
    header_texts = [h.decode('utf-8', errors='replace') for h in header]
    # Compute column widths based on header and body
    widths = [len(h) for h in header_texts]
    cur.execute('SELECT * FROM tbl')
    rows_out = cur.fetchall()
    for r in rows_out:
        for i, v in enumerate(r):
            if v is None:
                v = ''
            widths[i] = max(widths[i], len(str(v)))

    # Helper to format a row into markdown bytes
    def _format_row_texts(texts: List[str]) -> bytes:
        cells = []
        for i, t in enumerate(texts):
            padded = t + ' ' * (widths[i] - len(t))
            cells.append(padded)
        line = "| " + " | ".join(cells) + " |"
        return line.encode('utf-8')

    # Build separator using dashes at least 3 or width length
    sep_cells = []
    for w in widths:
        dash_count = max(3, w)
        sep_cells.append('-' * dash_count)
    sep_line = "| " + " | ".join(sep_cells) + " |"
    sep_bytes = sep_line.encode('utf-8')

    # Assemble output lines
    out_lines: List[bytes] = []
    out_lines.append(_format_row_texts(header_texts))
    out_lines.append(sep_bytes)
    for r in rows_out:
        texts = [str(v) if v is not None else '' for v in r]
        out_lines.append(_format_row_texts(texts))

    conn.close()
    return b'\n'.join(out_lines) + b'\n'


# ----- CLI utility for convenience -----


def convert_file_to_markdown(inpath: str, outpath: str) -> None:
    with open(inpath, 'rb') as f:
        data = f.read()
    md = convert_bytes_table(data)
    with open(outpath, 'wb') as f:
        f.write(md)


# ----- Example usage when run as script -----


if __name__ == "__main__":
    import sys
    if len(sys.argv) not in (2, 3):
        sys.stderr.write("Usage: ascii2md_sqlite.py INPUT_FILE [OUTPUT_FILE]\n")
        raise SystemExit(2)
    inp = sys.argv[1]
    out = sys.argv[2] if len(sys.argv) == 3 else None
    with open(inp, 'rb') as fh:
        b = fh.read()
    md = convert_bytes_table(b)
    if out:
        with open(out, 'wb') as fh:
            fh.write(md)
    else:
        sys.stdout.buffer.write(md)
```

### Clipboard Manager

```
import clipboard
import sqlite3
import time

# Function to create the SQLite database and table
def create_db():
    conn = sqlite3.connect('clipboard.db')
    cursor = conn.cursor()
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS clipboard (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            content TEXT NOT NULL,
            timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
        )
    ''')
    conn.commit()
    conn.close()

# Function to store clipboard content in the database
def store_clipboard_content(content):
    conn = sqlite3.connect('clipboard.db')
    cursor = conn.cursor()
    cursor.execute('''
        INSERT INTO clipboard (content)
        VALUES (?)
    ''', (content,))
    conn.commit()
    conn.close()

# Monitor clipboard changes and store new content
def monitor_clipboard():
    create_db()
    previous_content = clipboard.paste()
    while True:
        current_content = clipboard.paste()
        if current_content != previous_content:
            store_clipboard_content(current_content)
            previous_content = current_content
        time.sleep(1)  # Check clipboard every second

if __name__ == "__main__":
    monitor_clipboard()
```

### Simple Print of Dataframe
```
import pandas as pd

# Sample DataFrame
data = {'Column1': [1, 2, 3], 'Column2': [4, 5, 6]}
df = pd.DataFrame(data)

# Print the number of rows and the version of pandas
print("The number of rows is: %s and the pandas version is: %s" % (len(df), pd.__version__))
```

### CSV Example
<pre>
import os
import pandas as pd

def concatenate_csv_files(starting_value, file_path):
    # List all files in the given directory
    all_files = os.listdir(file_path)
    
    # Filter files that start with the specified value and end with .csv
    csv_files = [file for file in all_files if file.startswith(starting_value) and file.endswith('.csv')]
    
    # Sort the list of files by name
    csv_files.sort()

    # List to hold DataFrames
    dataframes = []
    
    # Read each CSV file and append the DataFrame to the list
    for file in csv_files:
        df = pd.read_csv(os.path.join(file_path, file))
        dataframes.append(df)
    
    # Concatenate all DataFrames
    final_df = pd.concat(dataframes, ignore_index=True)
    
    # Output the final DataFrame to a CSV file
    output_file = os.path.join(file_path, 'output.csv')
    final_df.to_csv(output_file, index=False)
    
    print(f"Concatenated {len(csv_files)} files into {output_file}")

# Example usage
concatenate_csv_files('data_', '/path/to/your/csv/files')
</pre>

## Stack/Queue
```
# ---
# title: "SQLite-stack/queue (Python) - Usage Notes"
# usage:
#   init: "Creates schema; call before enqueue/receive/delete"
#   enqueue: "Accepts JSON-serializable payloads; returns row id"
#   receive:
#     description: "FIFO receive with visibility timeout; returns receipt_handle"
#     params:
#       max_messages: "int"
#       visibility: "seconds"
#   delete: "Delete message by receipt_handle; returns bool"
#   change_visibility: "Adjust visibility for a held receipt_handle; returns bool"
#   peek: "Non-destructive peek at earliest n messages (ignores visibility)"
#   stats: "Returns counts: total, visible now, locked"
#   purge: "Delete all messages; useful for tests"
# concurrency:
#   notes: "WAL enabled; conditional WHERE clauses avoid races; single-writer pattern recommended under heavy load"
# auditability:
#   notes: "Persistent rows include payload, attempts, receipt_handle, timestamps for forensic inspection"
# ---

"""
SQLite-stack/queue (Python 3.14 with pattern matching)

A compact Python module that uses SQLite as a durable stack/queue store to emulate
core SQS semantics: enqueue, receive (with visibility timeout), delete by
receipt handle, change visibility, and approximate stats. Uses a single table as
the persistent queue and implements atomic operations via transactions.
Designed for localhost use, auditability, and easy inspection.

This version uses Python 3.14 structural pattern matching for the simple CLI
driver and for interpreting command results in a concise, modern style.
"""

from __future__ import annotations

import sqlite3
import uuid
import json
import time
import sys
from contextlib import contextmanager
from dataclasses import dataclass
from typing import Any, Dict, Iterable, List, Optional

DEFAULT_DB = "sqs_emu.db"
DEFAULT_VISIBILITY = 30  # seconds

_SCHEMA = """
CREATE TABLE IF NOT EXISTS queue (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    enqueued_at REAL NOT NULL,
    payload TEXT NOT NULL,
    visible_at REAL NOT NULL,
    receipt_handle TEXT NULL,
    attempts INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX IF NOT EXISTS idx_visible_at ON queue(visible_at);
"""

@dataclass
class Message:
    id: int
    payload: Any
    receipt_handle: Optional[str]
    attempts: int
    enqueued_at: float

@contextmanager
def conn_ctx(path: str = DEFAULT_DB):
    con = sqlite3.connect(path, isolation_level=None, detect_types=sqlite3.PARSE_DECLTYPES)
    try:
        con.execute("PRAGMA journal_mode=WAL;")
        con.execute("PRAGMA synchronous=NORMAL;")
        yield con
    finally:
        con.close()

def init(path: str = DEFAULT_DB) -> None:
    with conn_ctx(path) as c:
        c.executescript(_SCHEMA)

def _now() -> float:
    return time.time()

def enqueue(payload: Any, path: str = DEFAULT_DB) -> int:
    """Push a message (any JSON-serializable) onto the queue. Returns row id."""
    payload_text = json.dumps(payload, separators=(",", ":"))
    now = _now()
    with conn_ctx(path) as c:
        cur = c.execute(
            "INSERT INTO queue (enqueued_at, payload, visible_at) VALUES (?, ?, ?)",
            (now, payload_text, now),
        )
        return cur.lastrowid

def _reclaim_expired(con: sqlite3.Connection, now: Optional[float] = None) -> None:
    """Clear receipt_handle for expired messages so they become visible again."""
    if now is None:
        now = _now()
    con.execute(
        "UPDATE queue SET receipt_handle = NULL WHERE receipt_handle IS NOT NULL AND visible_at <= ?",
        (now,),
    )

def receive(max_messages: int = 1, visibility: int = DEFAULT_VISIBILITY, path: str = DEFAULT_DB) -> List[Message]:
    """
    Receive up to max_messages messages.
    Returns list of Message dataclasses: {id, payload, receipt_handle, attempts, enqueued_at}
    """
    now = _now()
    results: List[Message] = []
    with conn_ctx(path) as c:
        _reclaim_expired(c, now)

        cur = c.execute(
            "SELECT id, payload, attempts, enqueued_at FROM queue WHERE receipt_handle IS NULL AND visible_at <= ? ORDER BY id LIMIT ?",
            (now, max_messages),
        )
        rows = cur.fetchall()
        for row in rows:
            row_id, payload_text, attempts, enq = row
            receipt = str(uuid.uuid4())
            new_visible = now + visibility
            updated = c.execute(
                "UPDATE queue SET receipt_handle = ?, visible_at = ?, attempts = attempts + 1 WHERE id = ? AND receipt_handle IS NULL",
                (receipt, new_visible, row_id),
            ).rowcount
            if updated:
                results.append(
                    Message(
                        id=row_id,
                        payload=json.loads(payload_text),
                        receipt_handle=receipt,
                        attempts=attempts + 1,
                        enqueued_at=enq,
                    )
                )
        return results

def delete(receipt_handle: str, path: str = DEFAULT_DB) -> bool:
    """Delete message by receipt_handle. Returns True if deleted."""
    with conn_ctx(path) as c:
        cur = c.execute("DELETE FROM queue WHERE receipt_handle = ?", (receipt_handle,))
        return cur.rowcount > 0

def change_visibility(receipt_handle: str, visibility: int, path: str = DEFAULT_DB) -> bool:
    """Change visibility for the message holding this receipt_handle. Returns True if updated."""
    now = _now()
    new_visible = now + visibility
    with conn_ctx(path) as c:
        cur = c.execute("UPDATE queue SET visible_at = ? WHERE receipt_handle = ?", (new_visible, receipt_handle))
        return cur.rowcount > 0

def peek(n: int = 10, path: str = DEFAULT_DB) -> List[Dict[str, Any]]:
    """Non-destructive peek at earliest n messages (ignores visibility)."""
    with conn_ctx(path) as c:
        cur = c.execute("SELECT id, payload, visible_at, receipt_handle, attempts FROM queue ORDER BY id LIMIT ?", (n,))
        return [
            {"id": r[0], "payload": json.loads(r[1]), "visible_at": r[2], "receipt_handle": r[3], "attempts": r[4]}
            for r in cur.fetchall()
        ]

def stats(path: str = DEFAULT_DB) -> Dict[str, int]:
    """Return simple counts: total, visible now, locked."""
    now = _now()
    with conn_ctx(path) as c:
        total = c.execute("SELECT COUNT(*) FROM queue").fetchone()[0]
        visible = c.execute("SELECT COUNT(*) FROM queue WHERE visible_at <= ? AND receipt_handle IS NULL", (now,)).fetchone()[0]
        locked = c.execute("SELECT COUNT(*) FROM queue WHERE receipt_handle IS NOT NULL").fetchone()[0]
        return {"total": total, "visible": visible, "locked": locked}

def purge(path: str = DEFAULT_DB) -> None:
    """Delete all messages (useful for tests)."""
    with conn_ctx(path) as c:
        c.execute("DELETE FROM queue")
        c.execute("VACUUM")

# Simple CLI driver demonstrating pattern matching usage
def _print_message(msg: Message) -> None:
    print(f"id={msg.id} receipt={msg.receipt_handle} attempts={msg.attempts} enqueued_at={msg.enqueued_at}")
    print(json.dumps(msg.payload, indent=2))

def _handle_command(argv: Iterable[str]) -> int:
    args = list(argv)
    if not args:
        print("usage: <cmd> [args...]  (init|enqueue|receive|delete|peek|stats|purge)")
        return 1
    cmd, *rest = args
    match cmd:
        case "init":
            init()
            print("initialized")
            return 0
        case "enqueue":
            payload = json.loads(rest[0]) if rest else {"task": "noop"}
            rowid = enqueue(payload)
            print("enqueued id:", rowid)
            return 0
        case "receive":
            max_messages = int(rest[0]) if rest else 1
            visibility = int(rest[1]) if len(rest) > 1 else DEFAULT_VISIBILITY
            msgs = receive(max_messages=max_messages, visibility=visibility)
            match msgs:
                case []:
                    print("no messages")
                case _:
                    for m in msgs:
                        _print_message(m)
            return 0
        case "delete":
            if not rest:
                print("delete requires receipt_handle")
                return 2
            ok = delete(rest[0])
            print("deleted" if ok else "not found")
            return 0
        case "peek":
            n = int(rest[0]) if rest else 10
            items = peek(n=n)
            for it in items:
                print(json.dumps(it, indent=2))
            return 0
        case "stats":
            s = stats()
            print(json.dumps(s, indent=2))
            return 0
        case "purge":
            purge()
            print("purged")
            return 0
        case _:
            print("unknown command:", cmd)
            return 3

if __name__ == "__main__":
    raise SystemExit(_handle_command(sys.argv[1:]))
```

## Design Patterns
```
from flask.signals import request_started

# Interceptor: logs and transforms signal payload
def interceptor(sender, **kwargs):
    print(f"[Interceptor] Sender: {sender}, Payload: {kwargs}")
    kwargs["intercepted"] = True
    receiver(sender, **kwargs)

# Receiver: reacts to signal
def receiver(sender, **kwargs):
    print(f"[Receiver] Got signal from {sender} with {kwargs}")

# Connect interceptor instead of receiver directly
request_started.connect(interceptor)

# Emit signal
request_started.send("app")
```

## Inspecting Pub/Sub
```
"""
Trace Flask Signal Receivers Using `inspect`
--------------------------------------------

This module demonstrates how to introspect Flask signal receivers using Python's `inspect` module.
It is designed as a modulino: usable both as an importable module and a standalone script.

Key Concepts:
- Flask signals are instances of `blinker.base.Signal`.
- Each signal exposes a `.receivers` dictionary mapping receiver IDs to callable functions.
- The `inspect` module can extract metadata from these receivers for debugging and audit purposes.

Usage:
    from flask.signals import request_started
    import inspect

    for receiver_id, receiver in request_started.receivers.items():
        print(f"Receiver ID: {receiver_id}")
        print(f"Function name: {receiver.__name__}")
        print(f"Module: {inspect.getmodule(receiver)}")
        print(f"Signature: {inspect.signature(receiver)}")

        try:
            source_file = inspect.getsourcefile(receiver)
            source_lines, start_line = inspect.getsourcelines(receiver)
            print(f"Defined in: {source_file}, line {start_line}")
            print("Source code:")
            print("".join(source_lines))
        except OSError:
            print("Source not available (possibly built-in or dynamically generated)")

Modulino Pattern:
    if __name__ == "__main__":
        # Example: trace all receivers for `request_started`
        trace_signal(request_started)

    def trace_signal(signal):
        for _, receiver in signal.receivers.items():
            print(f"Function: {receiver.__name__}")
            print(f"Module: {inspect.getmodule(receiver)}")
            print(f"Signature: {inspect.signature(receiver)}")
"""

import inspect
from flask.signals import request_started

def trace_signal(signal):
    for receiver_id, receiver in signal.receivers.items():
        print(f"\nReceiver ID: {receiver_id}")
        print(f"Function name: {receiver.__name__}")
        print(f"Module: {inspect.getmodule(receiver)}")
        print(f"Signature: {inspect.signature(receiver)}")
        try:
            source_file = inspect.getsourcefile(receiver)
            source_lines, start_line = inspect.getsourcelines(receiver)
            print(f"Defined in: {source_file}, line {start_line}")
            print("Source code:")
            print("".join(source_lines))
        except OSError:
            print("Source not available (possibly built-in or dynamically generated)")

# Signal Hello World setup
hello_called = []

def hello_receiver(sender, **extra):
    print("Hello, World! Signal received.")
    hello_called.append(True)

request_started.connect(hello_receiver)

if __name__ == "__main__":
    trace_signal(request_started)
    request_started.send("manual-trigger")
    assert hello_called, "Hello receiver was not called"
```

## Throttling Middleware 
```
import time

def bandwidth_throttle_middleware(app, chunk_size=1024, delay=0.01):
    def middleware(environ, start_response):
        response = app(environ, start_response)
        for data in response:
            for i in range(0, len(data), chunk_size):
                yield data[i:i+chunk_size]
                time.sleep(delay)  # throttle bandwidth
    return middleware
```

## arguments
* https://linux.die.net/diveintopython/html/power_of_introspection/optional_arguments.html

## special methods
* https://www.pythonlikeyoumeanit.com/Module4_OOP/Special_Methods.html

## return values
* https://bugs.python.org/issue30220

## internal boxing and unboxing
* https://mail.python.org/pipermail/python-dev/2015-March/138669.html

## switch/case method dispatch table
* https://www.python.org/dev/peps/pep-3103/
* https://daobook.github.io/peps/pep-0238/
* https://www.pydanny.com/why-doesnt-python-have-switch-case.html
* https://www.journaldev.com/15642/python-switch-case

## Performance Profiling
* https://marcobonzanini.com/2015/01/05/my-python-code-is-slow-tips-for-profiling/
* https://wiki.python.org/moin/PythonSpeed/PerformanceTips
* https://wiki.python.org/moin/TimeComplexity

## Debugging Modules
* https://docs.pytest.org/en/latest/pythonpath.html
* https://stackoverflow.com/questions/64491670/how-to-test-if-mock-function-was-called-pytest
* https://stackoverflow.com/questions/37233140/python-module-not-found
* http://python-notes.curiousefficiency.org/en/latest/python_concepts/import_traps.html
* https://help.pythonanywhere.com/pages/DebuggingImportError/
* https://nerdparadise.com/programming/python/import2vs3

## Recipes
* https://code.activestate.com/recipes/580616-python-method-chaining-examples/
* https://dbader.org/blog/records-structs-and-data-transfer-objects-in-python
* https://pypi.org/project/dokuwiki/

## site-packages
* https://stackoverflow.com/questions/14295680/unable-to-import-a-module-that-is-definitely-installed
* https://leemendelowitz.github.io/blog/how-does-python-find-packages.html
* https://docs.python.org/3/library/site.html

## String Formatting
* https://stackoverflow.com/questions/3542714/variable-interpolation-in-python
* https://riptutorial.com/python/example/1077/str-format-and-f-strings--format-values-into-a-string
* https://docs.python.org/3/library/string.html

## Async
* https://peps.python.org/pep-3148/
* https://wiki.python.org/moin/Generators
* https://www.trek10.com/blog/aws-lambda-python-asyncio/
* https://stackoverflow.com/questions/39038358/function-chaining-in-python

## Decorators / Mixins
* https://peps.python.org/pep-3107/
* https://effectivepython.com/2019/12/18/prefer-class-decorators-over-metaclasses
* https://flask-login.readthedocs.io/en/latest/_modules/flask_login/mixins.html
* https://www.residentmar.io/2019/07/07/python-mixins.html
* https://wiki.python.org/moin/PythonDecoratorLibrary
* https://pypi.org/project/fastapi-shell/

## Patterns
* https://google.github.io/styleguide/pyguide.html
* https://www.tutorialspoint.com/python_design_patterns/index.htm
* https://peps.python.org/pep-0484/
* https://pymotw.com/2/abc/

## Parsers
* https://peps.python.org/pep-0305/
* https://pypi.org/project/yamlpath/
* https://pypi.org/project/jsonpath/
* https://pypi.org/project/toml-cli/
* PythonAnywhere

## BeautifulSoup
```
import requests
from bs4 import BeautifulSoup
import random
import string

# Helper to generate random text
def random_text(length=8):
    return ''.join(random.choices(string.ascii_letters + string.digits, k=length))

# Start session and fetch page
session = requests.Session()
response = session.get("https://example.com")
soup = BeautifulSoup(response.text, "html.parser")

# Find the first form
form = soup.find("form")
if not form:
    raise Exception("No form found")

# Extract form action and method
action = form.get("action")
method = form.get("method", "get").lower()

# Prepare form data
form_data = {}
for input_tag in form.find_all("input"):
    name = input_tag.get("name")
    input_type = input_tag.get("type", "text")
    
    if name in ["user", "username"]:
        form_data[name] = random_text()
    elif name == "password":
        form_data[name] = random_text()
    elif name == "captcha":
        form_data[name] = random_text()
    elif input_type == "submit":
        submit_name = name or "submit"
        submit_value = input_tag.get("value", "Submit")
        form_data[submit_name] = submit_value
    else:
        # Preserve default value if present
        form_data[name] = input_tag.get("value", "")

# Submit the form
target_url = requests.compat.urljoin(response.url, action)
if method == "post":
    submit_response = session.post(target_url, data=form_data)
else:
    submit_response = session.get(target_url, params=form_data)

print("Form submitted. Response status:", submit_response.status_code)
```

## Quiz
* https://www.vskills.in/practice/python-oop-test
* https://www.tutorialspoint.com/python3/python_online_quiz.htm
* https://www.tutorialspoint.com/python/python_online_test.htm
* https://www.w3schools.com/python/pandas/pandas_quiz.asp
* https://www.w3schools.com/python/python_quiz.asp
* https://pbpython.com/markdown-email.html

## Multiprocessing
* https://data-flair.training/blogs/python-multiprocessing/
* https://www.blog.pythonlibrary.org/2016/08/02/python-201-a-multiprocessing-tutorial/
* https://www.python.org/dev/peps/pep-0371/

## Lazy Eval
* https://stackoverflow.com/questions/21377020/python-how-to-do-lazy-debug-logging/22204021
* https://pypi.org/project/elk/
* https://news.ycombinator.com/item?id=19991634

## JWT
* https://github.com/jpadilla/pyjwt/issues?q=is%3Aissue+bearer+
* https://stackoverflow.com/questions/37975523/pyjwt-raises-an-error-on-decode

## WSGI/ASGI
* https://www.python.org/dev/peps/pep-3333/#the-start-response-callable
* https://www.mediawiki.org/wiki/Toolserver:Python_WSGI
* https://testdriven.io/blog/fastapi-crud/
* https://asgi.readthedocs.io/en/latest/introduction.html
* https://buildmedia.readthedocs.org/media/pdf/trac/latest/trac.pdf
* https://programming.vip/docs/exception-handling-of-flask-development-skills.html
* https://flask.palletsprojects.com/en/stable/debugging/
* https://flask.palletsprojects.com/en/stable/tutorial/tests/

## Callables
* https://python-forge.readthedocs.io/en/latest/signature.html
* https://codesignal.com/learn/courses/advanced-functional-programming-techniques-2/lessons/advanced-typing-in-python
* https://github.com/python/typing/discussions/1385
* https://typing.python.org/en/latest/spec/callables.html
* https://realpython.com/python-callable-instances/
* https://peps.python.org/pep-0647/

## SSI
* https://modpython.org/live/current/doc-html/ssi.html
* https://stackoverflow.com/questions/31767482/

## Sample Code
* https://mkyong.com/python/
* https://www.askpython.com/python
* https://runestone.academy/runestone/books/published/thinkcspy/Lists/TupleAssignment.html
* https://6191.mit.edu/_static/spring23/resources/references/minispec_sequential.pdf

## References
* https://svn.python.org/projects/python/trunk/Lib/
* https://urllib3.readthedocs.io/en/stable/reference/urllib3.exceptions.html
* https://en.wikipedia.org/wiki/Standard_streams#Standard_output_(stdout)
* https://dev.to/rf_schubert/how-to-create-a-pip-package-and-host-on-private-github-repo-58pa
* https://www.linode.com/docs/applications/project-management/how-to-create-a-private-python-package-repository/
* https://www.poftut.com/how-to-update-upgrade-a-python-package-with-pip/
* https://www.tutorialdocs.com/tutorial/pip/quickstart.html
* https://medium.com/@thucnc/how-to-publish-your-own-python-package-to-pypi-4318868210f9
* https://pip.readthedocs.io/en/1.4.1/usage.html
* https://betterscientificsoftware.github.io/python-for-hpc/tutorials/python-pypi-packaging/
* https://opensource.com/sites/default/files/gated-content/cheat_sheet_pip.pdf
* https://docs.pytest.org/en/latest/goodpractices.html
* https://www.eventbrite.com/engineering/packaging-and-releasing-private-python-code-pt-2/
* https://blog.ionelmc.ro/2014/06/25/python-packaging-pitfalls/
* https://www.guidodiepen.nl/2019/02/implementing-a-simple-plugin-framework-in-python/
* https://www.python.org/dev/peps/pep-0420/
* https://codereview.stackexchange.com/questions/70268/list-all-classes-in-a-package-directory/70282
* https://chrisyeh96.github.io/2017/08/08/definitive-guide-python-imports.html
* https://pymotw.com/2/pkgutil/
* https://tomassetti.me/python-reflection-how-to-list-modules-and-inspect-functions/
* https://www.programcreek.com/python/example/5302/pkgutil.walk_* 
* https://www.tutorialspoint.com/package-extension-utility-in-python
* https://timothybramlett.com/How_to_create_a_Python_Package_with___init__py.html
* https://blog.quiltdata.com/import-almost-anything-in-python-an-intro-to-module-loaders-and-finders-f5e7b15cda47
* https://flask.palletsprojects.com/en/1.1.x/patterns/packages/
* https://stackoverflow.com/questions/60161503/python-importlib-loader-exec-module-to-run-a-function-of-a-py-file
* https://pymotw.com/3/importlib/index.html
* https://itnext.io/python-essentials-for-node-js-developers-708bb9487d70
* https://www.w3schools.com/python/python_ref_glossary.asp
* https://riptutorial.com/Download/python-language.pdf
* https://stackoverflow.com/users/20862/ignacio-vazquez-abrams


## ipinfo API Design

<pre>
use Geo::IPinfo;
my $access_token = 'your_api_token_here';
my $ipinfo = Geo::IPinfo->new($access_token);
my $ip_address = '216.239.36.21';
my $details = $ipinfo->info($ip_address);
my $city = $details->city;  # Emeryville
my $loc = $details->loc;    # 37.8342,-122.2900
</pre>

## ASCII Art
<pre>
+-------------------+       +-------------------+       +-------------------+
|                   |       |                   |       |                   |
|   Cron Job        | ----> |   Shell Script    | ----> |   Boto3 Script    |
|                   |       |                   |       |                   |
+-------------------+       +-------------------+       +-------------------+
        |                           |                           |
        |                           |                           |
        |                           |                           |
        v                           v                           v
+-------------------+       +-------------------+       +-------------------+
|                   |       |                   |       |                   |
|   Execute Shell   | ----> |   Execute Boto3   | ----> |   Interact with   |
|   Script          |       |   Script          |       |   SQLite Database |
|                   |       |                   |       |                   |
+-------------------+       +-------------------+       +-------------------+
</pre>

## Prompt

>Other than lists, strings, tuples, dictionaries, integers, classes, functions, and metaclasses, what other data structures are in Python core without the use of module import statements?

## Utility Functionality

### lib 2to3
* https://github.com/python/cpython/issues/84540

### Definition

def run_if_main():
    # Your code here
    print("This code runs only if the script is executed directly.")

if __name__ == "__main__":
    run_if_main()

### Usage

# another_module.py
from my_utils import run_if_main

# Other code here

# Call the utility function
run_if_main()

## Gotchas
### Non-determinism
- Most nondeterministic aspect of Django: Database operations when using Django ORM.
- High level of abstraction in Django ORM can lead to unexpected behaviors.
- Differences in database backends can cause nondeterminism.
- Lazy evaluation can lead to unpredictable results.
- Handling of transactions and concurrency in Django ORM is not always straightforward.
- Order of query results can be nondeterministic if not explicitly ordered.
- Operations like `save()` and `delete()` can have side effects that are not immediately obvious.

## Interceptors

### Modules  

| API | Description | Example Usage |
|-----|-------------|--------------|
| **Proxy API (`Proxy` class)** | Intercepts object property access and function calls. | `proxy = Proxy(target, handler)` |
| **Decorator Pattern (`@decorator`)** | Wraps functions to modify behavior before execution. | `@interceptor def function(): pass` |
| **Monkey Patching (`module.function = custom_function`)** | Overrides built-in functions dynamically. | `sys.stdout.write = interceptor_function` |
| **Event System (`observer pattern`)** | Captures and modifies events dynamically. | `event.listen(object, event, callback)` |
| **Reflect API (`inspect` module)** | Provides fine-grained control over object attributes. | `inspect.getmembers(target)` |

### psycopg2  

| API | Description | Example Usage |
|-----|-------------|--------------|
| **Connection Hooks (`register_type`)** | Alters database connection behavior before queries. | `psycopg2.extensions.register_type(custom_hook)` |
| **Logging Interceptors (`logging.enable`)** | Intercepts SQL execution to modify logs. | `conn.set_trace_callback(trace_callback)` |
| **Custom Cursors (`cursor_factory`)** | Wraps cursor executions for interception. | `conn.cursor(cursor_factory=CustomCursor)` |
| **Execute Interceptors (`execute_wrapper`)** | Modifies queries before sending them to the database. | `cursor.execute = interceptor_function` |

#### Doc
* https://www.psycopg.org/docs/advanced.html

### SQLAlchemy

#### Compiler
```
# sqlalchemy_sql_util_postgres.py
"""
Utilities to render SQLAlchemy statements into PostgreSQL SQL strings,
with a small CLI using argparse.

All `if` statements use predicate helper calls for conditions.
All `for` loops are decoupled into dedicated helper functions.
"""

from typing import Optional, Tuple, Any, Dict, Callable
from sqlalchemy.sql import ClauseElement
from sqlalchemy.engine import Engine
from sqlalchemy.dialects import postgresql
import sqlalchemy
import argparse
import sys


# --- Predicate helpers (every if uses one of these) ------------------------

def _is_main() -> bool:
    return __name__ == "__main__"


def _is_none(obj) -> bool:
    return obj is None


def _is_true(val) -> bool:
    return bool(val)


def _is_falsey(val) -> bool:
    return not bool(val)


def _ns_is_literal_binds(ns) -> bool:
    return bool(getattr(ns, "literal_binds", False))


def _ns_is_substitute(ns) -> bool:
    return bool(getattr(ns, "substitute", False))


def _ns_is_example(ns) -> bool:
    return bool(getattr(ns, "example", False))


def _has_params(params) -> bool:
    return bool(params)


def _contains(text: str, substring: str) -> bool:
    return substring in text


# --- Core utilities ---------------------------------------------------------

def _postgres_dialect():
    """Return a PostgreSQL dialect instance."""
    return postgresql.dialect()


def compile_statement(
    stmt: ClauseElement,
    *,
    engine: Optional[Engine] = None,
    literal_binds: bool = False,
    compile_kwargs: Optional[Dict[str, Any]] = None,
) -> Tuple[str, Dict[str, Any]]:
    """
    Compile a SQLAlchemy statement into a PostgreSQL SQL string and params.

    Returns (sql_text, params). If literal_binds is True the returned SQL will
    attempt to inline values and params will be empty. Use literal_binds only
    for debugging; it is not safe for untrusted input.
    """
    if _is_none(compile_kwargs):
        compile_kwargs = {}

    dialect = engine.dialect if not _is_none(engine) else _postgres_dialect()

    kwargs = dict(compile_kwargs)
    if _is_true(literal_binds):
        kwargs.setdefault("literal_binds", True)

    compiled = stmt.compile(dialect=dialect, compile_kwargs=kwargs)

    sql_text = str(compiled)
    params = {} if _is_true(kwargs.get("literal_binds", False)) else dict(compiled.params or {})

    return sql_text, params


def render_sql(
    stmt: ClauseElement,
    *,
    engine: Optional[Engine] = None,
    literal_binds: bool = False,
    compile_kwargs: Optional[Dict[str, Any]] = None,
) -> str:
    """
    Return the PostgreSQL SQL string for the statement.

    If literal_binds is False the SQL will contain bind placeholders
    appropriate for psycopg/psycopg2/psycopg3 (e.g., %(name)s or :name).
    """
    sql, _ = compile_statement(
        stmt, engine=engine, literal_binds=literal_binds, compile_kwargs=compile_kwargs
    )
    return sql


# --- Substitution helpers (contain loops) ----------------------------------

def _default_param_formatter(v: Any) -> str:
    if v is None:
        return "NULL"
    if isinstance(v, str):
        return "'" + v.replace("'", "''") + "'"
    if isinstance(v, bool):
        return "TRUE" if v else "FALSE"
    if isinstance(v, (bytes, bytearray)):
        return "E'\\\\x" + v.hex() + "'"
    return repr(v)


def _replace_named_placeholders(rendered: str, params: Dict[str, Any], formatter: Callable[[Any], str]) -> str:
    """
    Replace named placeholders like :name and %(name)s using a loop.
    """
    result = rendered
    for name, value in params.items():
        formatted = formatter(value)
        result = result.replace(":" + name, formatted)
        result = result.replace("%(" + name + ")s", formatted)
    return result


def _substitute_percent_s(rendered: str, params: Dict[str, Any], formatter: Callable[[Any], str]) -> str:
    """
    Substitute anonymous %s placeholders in order using a loop.
    """
    result = rendered
    if "%s" not in result:
        return result
    vals = list(params.values())
    for v in vals:
        result = result.replace("%s", formatter(v), 1)
    return result


def _replace_question_marks(rendered: str, params: Dict[str, Any], formatter: Callable[[Any], str]) -> str:
    """
    Replace '?' placeholders in order using a loop.
    """
    result = rendered
    if "?" not in result:
        return result
    vals = list(params.values())
    for v in vals:
        result = result.replace("?", formatter(v), 1)
    return result


def render_sql_with_params_substituted(
    stmt: ClauseElement,
    *,
    engine: Optional[Engine] = None,
    param_formatter: Optional[Callable[[Any], str]] = None,
    compile_kwargs: Optional[Dict[str, Any]] = None,
) -> str:
    """
    Produce a single SQL string with parameters substituted for logging.

    This is a heuristic formatter for human inspection. It does not perfectly
    emulate PostgreSQL or DBAPI escaping rules and must not be used to execute
    SQL against a database with untrusted input.
    """
    sql, params = compile_statement(
        stmt, engine=engine, literal_binds=False, compile_kwargs=compile_kwargs
    )

    if _is_falsey(params):
        return sql

    if _is_none(param_formatter):
        param_formatter = _default_param_formatter

    # Use the decoupled loop helpers to perform substitutions
    rendered = sql
    rendered = _replace_named_placeholders(rendered, params, param_formatter)
    rendered = _substitute_percent_s(rendered, params, param_formatter)
    rendered = _replace_question_marks(rendered, params, param_formatter)

    return rendered


# --- Example statement builder ---------------------------------------------

def _build_example_statement():
    """
    Build a simple example SQLAlchemy statement for demonstration:
      SELECT users.id, users.name FROM users WHERE users.active = true AND users.id = :id
    """
    from sqlalchemy import table, column, select, true
    users = table("users", column("id"), column("name"), column("active"))
    stmt = select(users.c.id, users.c.name).where(users.c.active == true()).where(users.c.id == 42)
    return stmt


# --- CLI parsing -----------------------------------------------------------

def _parse_cli_args(argv=None):
    """
    Parse CLI args using argparse.
    Returns a namespace with attributes:
      - literal_binds (bool)
      - substitute (bool)
      - example (bool)
    """
    parser = argparse.ArgumentParser(description="Render SQLAlchemy statements to Postgres SQL")
    parser.add_argument("--literal-binds", action="store_true", help="Inline bound values into SQL (debug only)")
    parser.add_argument("--substitute", action="store_true", help="Produce heuristic substituted SQL for logging")
    parser.add_argument("--example", action="store_true", help="Run the built-in example statement")
    return parser.parse_args(argv)


# --- Output helpers (contain loops) ---------------------------------------

def _print_params(params: Dict[str, Any]):
    """
    Print params using a loop; decoupled from any if statements.
    """
    for k, v in params.items():
        print(f"{k} = {v!r}")


# --- Split conditional logic into sub-methods -------------------------------

def _select_statement_for_namespace(ns) -> ClauseElement:
    """
    Decide which statement to use based on parsed args.
    """
    if _ns_is_example(ns):
        return _build_example_statement()
    return _build_example_statement()


def _handle_literal_binds(stmt: ClauseElement):
    """
    Handle the --literal-binds branch: compile with literal_binds and print the SQL.
    """
    sql = render_sql(stmt, literal_binds=True)
    print(sql)


def _handle_substitute(stmt: ClauseElement):
    """
    Handle the --substitute branch: produce heuristic substituted SQL for logging.
    """
    sql = render_sql_with_params_substituted(stmt)
    print(sql)


def _handle_default(stmt: ClauseElement):
    """
    Handle the default branch: compile to SQL with placeholders and print params.
    """
    sql, params = compile_statement(stmt, literal_binds=False)
    print("-- SQL (placeholders):")
    print(sql)
    if _has_params(params):
        _print_params(params)


def _dispatch_by_namespace(ns):
    """
    Central dispatcher that routes to the appropriate handler based on CLI flags.
    All conditional logic is delegated to the small handler functions above.
    """
    stmt = _select_statement_for_namespace(ns)

    if _ns_is_literal_binds(ns):
        _handle_literal_binds(stmt)
        return

    if _ns_is_substitute(ns):
        _handle_substitute(stmt)
        return

    _handle_default(stmt)


# --- Execute when run as script -------------------------------------------

if _is_main():
    ns = _parse_cli_args(sys.argv[1:])
    _dispatch_by_namespace(ns)
```

#### Session Lifecycle
```
from sqlalchemy.orm import sessionmaker
from contextlib import contextmanager

@contextmanager
def session_scope(engine):
    Session = sessionmaker(bind=engine)
    session = Session()
    try:
        yield session
        session.commit()
    except:
        session.rollback()
        raise
    finally:
        session.close()
```

#### Events
| API | Description | Example Usage |
|-----|-------------|--------------|
| **Event Listeners (`event.listen`)** | Hooks into query execution to modify SQL behavior. | `event.listen(engine, "before_execute", callback)` |
| **Session Events (`before_flush`)** | Modifies transactions before committing. | `event.listen(Session, "before_flush", callback)` |
| **Hybrid Properties (`@hybrid_property`)** | Intercepts attribute access in ORM models. | `@hybrid_property def modified_attr(self): return self.value * 2` |
| **Custom Query Classes (`Query.override`)** | Overrides query methods for controlled execution. | `class CustomQuery(Query): def filter(self, *args): return super().filter(*modified_args)` |
| **Reflection (`inspect` module)** | Enables deep introspection of ORM models. | `inspect(User).columns` |

| Tool            | Use Case                                         |
|----------------|--------------------------------------------------|
| **TypeScript**  | Static type checking in JavaScript applications |
| **mypy**        | Static type checking for Python                 |
| **zod**        | Runtime validation for TypeScript               |
| **pydantic**    | Runtime validation for Python                   |
| **Hypothesis**  | Property-based testing in Python                |
| **fast-check**  | Property-based testing in JavaScript            |
| **Rust**        | Strict type enforcement at compile time         |
| **Haskell**     | Strong type safety through functional programming |

#### Session Debugging
* https://stackoverflow.com/questions/69307554/why-would-my-pytest-tests-hang-before-dropping-my-sqlalchemy-db

#### SQLAlchemy Linting
```
import ast
from sqlalchemy import create_engine

def validate_sqlalchemy_expression(expr):
    engine = create_engine("sqlite://")
    try:
        compiled = expr.compile(engine)
        return True, str(compiled)
    except Exception as exc:
        return False, str(exc)


class ORMExtractor(ast.NodeVisitor):
    """
    Extracts SQLAlchemy ORM/Core expressions from source code.
    Captures any assignment whose value is a function call.
    """

    def __init__(self):
        self.expressions = []

    def visit_Assign(self, node):
        if isinstance(node.value, ast.Call):
            self.expressions.append(node.value)
        self.generic_visit(node)


def dynamic_import_resolver(name: str):
    """
    Import a module or attribute using __import__.
    Supports dotted paths like: models.user.User
    """
    parts = name.split(".")
    module = __import__(parts[0])
    obj = module

    for part in parts[1:]:
        obj = getattr(obj, part)

    return obj


def build_eval_env(model_modules):
    """
    Build an evaluation environment where model names resolve
    through __import__ instead of globals().
    """
    env = {}

    for alias, module_path in model_modules.items():
        env[alias] = dynamic_import_resolver(module_path)

    # SQLAlchemy functions must also be resolvable
    from sqlalchemy import select
    env["select"] = select

    return env


def extract_and_validate(filename, model_modules):
    """
    Parse a Python file, extract ORM expressions, evaluate them using
    __import__-based model resolution, and validate them.
    """

    with open(filename, "r") as f:
        source = f.read()

    tree = ast.parse(source)
    extractor = ORMExtractor()
    extractor.visit(tree)

    env = build_eval_env(model_modules)

    results = []

    for expr_node in extractor.expressions:
        expr_src = ast.unparse(expr_node)

        try:
            expr_obj = eval(expr_src, env)
            ok, info = validate_sqlalchemy_expression(expr_obj)
            results.append((expr_src, ok, info))

        except Exception as exc:
            results.append((expr_src, False, str(exc)))

    return results


# --- Example usage ---
if __name__ == "__main__":
    # Map variable names in the source file to import paths
    model_modules = {
        "User": "models.user.User",
        "Foo": "models.foo.Foo",
    }

    results = extract_and_validate("example.py", model_modules)

    for expr_src, ok, info in results:
        print("EXPRESSION:", expr_src)
        print("VALID:", ok)
        print("DETAIL:", info)
        print()
```

### Jinja Idioms
| Idiom | Example in Jinja Tests | Runtime / Compile Time | PEP URL |
|-------|------------------------|------------------------|---------|
| Duck typing / EAFP | Passing objects with only `__getitem__` or `__iter__` defined to simulate dict‑like behavior | Runtime | https://peps.python.org/pep-0020/ (EAFP principle in “Zen of Python”) |
| Dynamic attribute injection | Creating dummy classes and assigning attributes at runtime (`obj.foo = "bar"`) | Runtime | https://peps.python.org/pep-0487/ (Simpler customization of class creation) |
| Callable objects as filters | Using lambdas or callables (`lambda x: x.upper()`) as filters in environment setup | Runtime | https://peps.python.org/pep-0343/ (Context managers, callable idioms) |
| Truthiness shortcuts | Relying on empty lists/dicts evaluating to `False` in conditionals | Runtime | https://peps.python.org/pep-0008/ (Style guide mentions truthiness idioms) |
| Overriding `__getitem__` / `__iter__` | Custom mapping classes defined inline to mimic dict behavior | Runtime | https://peps.python.org/pep-0234/ (Iterators) |
| Use of `__missing__` in dict subclasses | Subclassing dict to define `__missing__` for key resolution | Runtime | https://peps.python.org/pep-0462/ (Dict enhancements, `__missing__`) |

### Utils
```
from collections import deque

class FooBarCommunicator:
    def __init__(self):
        # Simple in-memory cache
        self._cache = {}
        # Pub/Sub system: topic -> list of subscribers (callables)
        self._subscribers = {}
        # Dead letter queue for failed messages
        self._dead_letter_queue = deque()

    # --- Stub methods ---
    def foo(self, message):
        """Stub method representing producer."""
        print(f"foo produced: {message}")
        # Publish message to subscribers
        self.publish("foo_topic", message)

    def bar(self, message):
        """Stub method representing consumer."""
        print(f"bar consumed: {message}")

    # --- Utility methods ---
    def cache(self, key, value=None):
        """
        Cache method: store or retrieve values.
        If value is provided, store it. Otherwise, retrieve.
        """
        if value is not None:
            self._cache[key] = value
            print(f"Cached [{key}] = {value}")
        return self._cache.get(key)

    def publish(self, topic, message):
        """
        Pub/Sub method: publish a message to all subscribers of a topic.
        If no subscribers exist, send to dead letter queue.
        """
        if topic not in self._subscribers or not self._subscribers[topic]:
            print(f"No subscribers for topic '{topic}', sending to dead letter queue.")
            self._dead_letter_queue.append((topic, message))
            return

        for subscriber in self._subscribers[topic]:
            try:
                subscriber(message)
            except Exception as e:
                print(f"Subscriber failed: {e}, sending to dead letter queue.")
                self._dead_letter_queue.append((topic, message))

    def subscribe(self, topic, callback):
        """
        Subscribe a callback to a topic.
        """
        if topic not in self._subscribers:
            self._subscribers[topic] = []
        self._subscribers[topic].append(callback)
        print(f"Subscribed {callback.__name__} to topic '{topic}'")

    def dead_letter_queue(self):
        """
        Retrieve and inspect messages that failed delivery.
        """
        return list(self._dead_letter_queue)


# --- Example usage ---
if __name__ == "__main__":
    comm = FooBarCommunicator()

    # Subscribe bar to foo_topic
    comm.subscribe("foo_topic", comm.bar)

    # Use foo to publish a message
    comm.foo("Hello from foo!")

    # Cache usage
    comm.cache("last_message", "Hello from foo!")
    print("Retrieved from cache:", comm.cache("last_message"))

    # Dead letter queue inspection
    print("Dead letter queue contents:", comm.dead_letter_queue())
```

## Design Patterns
### Abstract Factory  

| Python Module | Date Created |
|--------------|-------------|
| **abc** | 2008 |

### Builder  

| Python Module | Date Created |
|--------------|-------------|
| **dataclasses** | 2017 |

### Factory Method  

| Python Module | Date Created |
|--------------|-------------|
| **abc** | 2008 |
| **multiprocessing** | 2008 |

### Prototype  

| Python Module | Date Created |
|--------------|-------------|
| **copy** | 2001 |
| **pickle** | 1994 |

### Singleton  

| Python Module | Date Created |
|--------------|-------------|
| **threading.local** | 2003 |
| **logging.getLogger** | 1996 |

### Adapter  

| Python Module | Date Created |
|--------------|-------------|
| **functools.wraps** | 2007 |

### Bridge  

| Python Module | Date Created |
|--------------|-------------|
| **abc** | 2008 |

### Composite  

| Python Module | Date Created |
|--------------|-------------|
| **xml.etree.ElementTree** | 2001 |

### Decorator  

| Python Module | Date Created |
|--------------|-------------|
| **functools.wraps** | 2007 |

### Facade  

| Python Module | Date Created |
|--------------|-------------|
| **os** | 1991 |
| **shutil** | 1999 |

### Flyweight  

| Python Module | Date Created |
|--------------|-------------|
| **sys.intern** | 1991 |
| **functools.lru_cache** | 2007 |

### Proxy  

| Python Module | Date Created |
|--------------|-------------|
| **urllib.request.ProxyHandler** | 1995 |

### Chain of Responsibility  

| Python Module | Date Created |
|--------------|-------------|
| **logging** | 1996 |

### Command  

| Python Module | Date Created |
|--------------|-------------|
| **cmd** | 2000 |
| **argparse** | 2007 |

### Interpreter  

| Python Module | Date Created |
|--------------|-------------|
| **ast** | 2006 |

### Iterator  

| Python Module | Date Created |
|--------------|-------------|
| **collections.abc.Iterator** | 2008 |
| **itertools** | 2001 |

### Mediator  

| Python Module | Date Created |
|--------------|-------------|
| **socketserver** | 1996 |

### Memento  

| Python Module | Date Created |
|--------------|-------------|
| **pickle** | 1994 |
| **json** | 2002 |

### Observer  

| Python Module | Date Created |
|--------------|-------------|
| **logging** | 1996 |

### State  

| Python Module | Date Created |
|--------------|-------------|
| **enum** | 2014 |

### Strategy  

| Python Module | Date Created |
|--------------|-------------|
| **operator** | 1994 |

### Template Method  

| Python Module | Date Created |
|--------------|-------------|
| **abc** | 2008 |

### Visitor  

| Python Module | Date Created |
|--------------|-------------|
| **ast.NodeVisitor** | 2006 |


## Minimalism

* Embrace asynchronous programming with `async` and `await`
* Use `lambda` for concise functional expressions
* Prefer `with` for resource management and context safety
* Leverage `yield` for memory-efficient iteration
* Use `assert` to enforce invariants and assumptions
* Always pair `try` and `except` with `finally` for cleanup
* Avoid traditional control flow constructs: for, while, break, continue, and, or, not
* Use generators with `yield` to model iteration
* Favor comprehensions for declarative data transformation
* Use pattern matching (Python 3.10+) for branching
* Compose functions using `lambda` and higher-order functions
* Structure I/O and concurrency using `async def` and `await`
* Use `asyncio.run` to execute async workflows
* Use `with` to manage files, locks, and network connections
* Replace loops with generator pipelines using `yield`
* Use `assert` to validate input types and assumptions
* Always include `finally` to guarantee cleanup after exceptions
* Use `lambda` for inline transformations and mapping
* Replace `for/while` with generator expressions or recursion
* Replace `and/or` with ternary expressions or chained if statements
* Replace `not` with explicit conditionals or negated logic
* Use `black` for formatting
* Use `mypy` for type checking
* Use `pytest` with assert-based tests
* Prefer `dataclasses` for structured data

| Name            | Stack Overflow Profile | Stack Overflow Profile Created | Current Blog Domain        | GitHub Profile | GitHub Profile Created | GitHub Public Repos (non-forks) | Popular Blog Post (Full URL) | Criteria for Domain Choice |
|-----------------|------------------------|--------------------------------|----------------------------|----------------|------------------------|---------------------------------|-------------------------------|----------------------------|
| Miguel Grinberg | https://stackoverflow.com/users/904393/miguel-grinberg | Oct 2011 | https://blog.miguelgrinberg.com | https://github.com/miguelgrinberg | Jan 2013 | 100+ | https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world | Redirected from miguelgrinberg.github.io to custom domain; blog widely indexed in Google/Bing |
| Martijn Pieters | https://stackoverflow.com/users/100297/martijn-pieters | May 2009 | https://www.zopatista.com       | https://github.com/mjpieters      | Jul 2008 | 150+ | https://www.zopatista.com/python/import-system.html | Uses GitHub Pages backend but redirects to zopatista.com; chosen because it is his active, indexed blog domain |

## TypeShed
* https://github.com/python/typeshed/tree/main/stdlib/_typeshed
* https://stackoverflow.com/questions/19330460/how-do-i-put-docstrings-on-enums/79229811#79229811
* https://typing.python.org/en/latest/guides/writing_stubs.html#the-any-trick

## REST API Search and CRUD

```
import requests
import boto3
import json

class careAPI:
    def __init__(self, secret_name: str, region_name: str = "us-west-2"):
        # Initialize AWS Secrets Manager client
        session = boto3.session.Session()
        client = session.client(service_name="secretsmanager", region_name=region_name)

        # Retrieve secret value
        secret_value = client.get_secret_value(SecretId=secret_name)
        secret_dict = json.loads(secret_value["SecretString"])

        self.public_key = secret_dict["public_key"]
        self.secret_key = secret_dict["secret_key"]
        self.base_url = "https://api.example.com"

    def _headers(self):
        return {
            "Accept": "application/vnd.care-v0.5+json",
            "Authorization": f"care.Simple {self.public_key}:{self.secret_key}"
        }

    def search_file_by_id(self, file_id: str):
        """Search for a file by its UUID (file ID)."""
        url = f"{self.base_url}/files/{file_id}/"
        response = requests.get(url, headers=self._headers())
        response.raise_for_status()
        return response.json()

    def delete_file_by_id(self, file_id: str):
        """Delete a single file by its UUID (file ID)."""
        url = f"{self.base_url}/files/{file_id}/"
        response = requests.delete(url, headers=self._headers())
        response.raise_for_status()
        return {"deleted": file_id, "status": response.status_code}

    def delete_all_matching(self, file_ids: list[str]):
        """Delete all files matching a list of IDs."""
        results = []
        for fid in file_ids:
            try:
                result = self.delete_file_by_id(fid)
                results.append(result)
            except requests.HTTPError as e:
                results.append({"deleted": fid, "error": str(e)})
        return results

# Example usage:
if __name__ == "__main__":
    SECRET_NAME = "care/keys"
    REGION = "us-west-2"

    api = careAPI(SECRET_NAME, REGION)

    # Search by ID
    file_id = "your-file-uuid"
    file_info = api.search_file_by_id(file_id)
    print("File info:", file_info)

    # Delete all matching IDs
    ids_to_delete = ["uuid1", "uuid2", "uuid3"]
    deletion_results = api.delete_all_matching(ids_to_delete)
    print("Deletion results:", deletion_results)
```

## SQLite Netcode

```
/*
ROLLBACK (predict, then correct)
+---------+        +---------+
| PlayerA | -----> | Predict |
+---------+        +---------+
      ^                 |
      |                 v
+---------+        +---------+
| PlayerB | <----- | Rollback|
+---------+        +---------+

User Story: Successful Prediction
---------------------------------
Frame 12: Player A presses "foo" (light punch).
Frame 12: Player B presses "bar" (block).
Prediction engine assumes foo+bar arrive correctly.
Simulation proceeds without rollback.
Outcome: Player B blocks successfully, no correction needed.

User Story: Unsuccessful Prediction
-----------------------------------
Frame 20: Player A presses "foo" (jump kick).
Frame 20: Player B input delayed; prediction assumes "bar" (block).
Actual input arrives later: "baz" (throw).
Rollback triggered: engine rewinds to frame 20,
applies foo+baz, then re-simulates forward.
Outcome: Player B’s throw connects, correcting the mismatch.

User Story: Ambiguous Prediction
--------------------------------
Frame 30: Player A presses "foo" (dash forward).
Frame 30: Player B’s input packet partially corrupted.
Prediction engine guesses "bar" (block), but data unclear.
Rollback triggered once actual input clarified: "bar" confirmed.
Outcome: Ambiguity resolved, but rollback still required to ensure
state consistency across both clients.
*/

CREATE TABLE inputs (
    frame INTEGER NOT NULL,
    player TEXT NOT NULL,
    input TEXT NOT NULL,
    PRIMARY KEY (frame, player)
);

CREATE TABLE predictions (
    frame INTEGER NOT NULL,
    predicted_state TEXT,
    PRIMARY KEY (frame)
);

CREATE TABLE rollbacks (
    rollback_id INTEGER PRIMARY KEY AUTOINCREMENT,
    frame INTEGER NOT NULL,
    reason TEXT,
    corrected_state TEXT
);

-- Example usage:
-- INSERT INTO inputs VALUES (12, 'A', 'foo');
-- INSERT INTO inputs VALUES (12, 'B', 'bar');
-- INSERT INTO predictions VALUES (12, 'foo+bar');
-- If mismatch, INSERT INTO rollbacks (frame, reason, corrected_state) ...
```

## Implicit Injection
```
"""
hello_modulino.py — minimal Injector modulino with:
- no annotations
- no @provider
- no binder.bind

Why this works:
Injector supports "implicit bindings" for any class that has a zero‑argument
constructor. When injector.get(Greeter) is called, Injector sees that Greeter
can be instantiated as Greeter() with no dependencies, so it automatically
treats the class itself as its own provider. No modules, no providers, and
no binding calls are required for this pattern.

Use case for binder.bind:
Use binder.bind when you need to control *what* gets injected — for example,
binding an interface to a concrete implementation, binding a class to a
pre‑constructed instance, or binding a class to a factory function. It is
used when implicit construction is not enough or when you want to override
the default behavior.

Use case for @provider:
Use @provider when you need to construct an object that cannot be created
by calling its constructor directly — for example, when the object requires
configuration, environment data, complex setup, or when you want to return
different implementations depending on runtime conditions. Providers give
fine‑grained control over how dependencies are created.
"""

from injector import Injector


class Greeter:
    def hello(self):
        return "Hello, world!"


def main():
    injector = Injector()
    greeter = injector.get(Greeter)
    print(greeter.hello())


if __name__ == "__main__":
    main()
```

### Test
```
# test_app.py
from injector import Injector
from app import Greeter, main


def test_injector_returns_greeter_instance():
    injector = Injector()
    greeter = injector.get(Greeter)
    assert greeter is not None
    assert hasattr(greeter, "hello")
    assert greeter.hello() == "Hello, world!"


def test_main_prints_hello(capsys):
    main()
    captured = capsys.readouterr()
    assert "Hello, world!" in captured.out
```

## SQLite Text Fixture
```
# conftest.py
import pytest
from injector import Injector
from sqlalchemy import create_engine
from sqlalchemy.exc import OperationalError
from db_module import DBModule, DBConfig, DBSession


POSTGRES_URL = "postgresql://user:pass@localhost/testdb"
SQLITE_URL = "sqlite:///:memory:"


def try_postgres(url: str) -> bool:
    """
    Attempts to connect to Postgres.
    Returns True if successful, False otherwise.
    """
    try:
        engine = create_engine(url)
        with engine.connect() as conn:
            conn.execute("SELECT 1")
        return True
    except OperationalError:
        return False


@pytest.fixture
def db_injector():
    """
    Tries Postgres first; falls back to SQLite if unavailable.
    """
    if try_postgres(POSTGRES_URL):
        url = POSTGRES_URL
    else:
        url = SQLITE_URL

    injector = Injector([DBModule()])
    config = injector.get(DBConfig)

    engine = config.configure_engine("default", url)
    config.configure_sessionmaker("default", engine)

    return injector


@pytest.fixture
def db_session(db_injector):
    return db_injector.get(DBSession)
```

## Constructor Injection
```
from injector import Injector, inject, Module, singleton, Binder
import inspect

class ConstructorOnlyInjector(Injector):
    def get(self, interface):
        # Prevent direct service locator usage
        if interface is Injector or interface is ConstructorOnlyInjector:
            raise RuntimeError("Service Locator anti-pattern: cannot inject the Injector itself.")
        return super().get(interface)

    def create_object(self, cls):
        # Inspect constructor for @inject usage
        init = cls.__init__
        if not getattr(init, '__inject__', False):
            raise RuntimeError(
                f"{cls.__name__} must use constructor injection (@inject on __init__)."
            )

        # Ensure no other methods are decorated with @inject
        for name, method in inspect.getmembers(cls, predicate=inspect.isfunction):
            if name != '__init__' and getattr(method, '__inject__', False):
                raise RuntimeError(
                    f"{cls.__name__}.{name} uses method injection, which is disallowed."
                )

        return super().create_object(cls)

# Example usage
class Config:
    pass

class App:
    @inject
    def __init__(self, config: Config):
        self.config = config

class BadApp:
    @inject
    def some_method(self, config: Config):
        self.config = config

if __name__ == "__main__":
    injector = ConstructorOnlyInjector()
    injector.binder.bind(Config, to=Config(), scope=singleton)

    app = injector.get(App)       # works
    bad = injector.get(BadApp)    # raises RuntimeError
```

### Injector Module Provider Dependency Graph
```
from injector import Injector, inject
from bar import Bar              # must import the CLASS, not the module
from baz import Baz              # same here
from modules.bar import BarModule
from modules.baz import BazModule
from attrs import define

injector = Injector()

@inject
@define
class Foo:
    # CAVEAT 1:
    # Bar MUST be defined as a proper Generic[T] class for Bar[Baz] to be a valid type.
    #
    # Example:
    #   class Bar(Generic[T]):
    #       @inject
    #       def __init__(self, value: T): ...
    #
    # If Bar is not generic, Bar[Baz] is not a valid annotation and Injector cannot resolve it.
    #
    # CAVEAT 2:
    # BarModule MUST provide a provider whose return annotation is EXACTLY Bar[Baz].
    #
    # Example inside BarModule:
    #   @provider
    #   def provide_bar(self, baz: Baz) -> Bar[Baz]:
    #       return Bar(baz)
    #
    # CAVEAT 3:
    # BazModule MUST provide Baz(), otherwise Bar[Baz] cannot be constructed.
    #
    bar: Bar[Baz]

if __name__ == '__main__':
    # CAVEAT 4:
    # Injector requires MODULE INSTANCES, not classes.
    # Passing BarModule or BazModule (the classes) does nothing.
    #
    # Correct:
    injector = Injector([BarModule(), BazModule()])

    # CAVEAT 5:
    # If BarModule or BazModule fail to provide the correct types,
    # this line will raise:
    #   Injector.UnknownProvider: Couldn't determine provider for Foo
    #
    bop = injector.get(Foo)
```

## CRUD Util Injector Template
```
"""
================================================================================
Directory Structure (DDD + Injector‑friendly)
================================================================================

/domain
    /models
        user.py
    /repositories
        user_repository.py

/infrastructure
    /db
        session.py
    /repositories
        user_repository_impl.py

/util
    crud_util.py   ← THIS FILE

/tests
    /util
        test_crud_util.py   ← INLINE BELOW AS COMMENT BLOCK


================================================================================
ASCII Architecture Diagram (Literate Programming Style)
================================================================================

+----------------------+        +---------------------------+
|   Domain Model       |        |   Domain Repository       |
|   (User, etc.)       |        |   Interface Only          |
+----------+-----------+        +-------------+-------------+
           |                                  |
           | implements                       | uses
           v                                  v
+----------------------+        +---------------------------+
| Infrastructure Repo  | -----> |   CrudUtil (this file)    |
| (SQLAlchemy binding) |        |   - create                |
|                      |        |   - get                   |
+----------+-----------+        |   - list                  |
           |                    |   - update                |
           | uses               |   - delete                |
           v                    +-------------+-------------+
+----------------------+                      |
| SQLAlchemy Session   | <--------------------+
+----------------------+


================================================================================
Inline Test Suite (Literate Programming Style)
================================================================================

Below is the full pytest + Injector test suite for this file.
Copy/paste into /tests/util/test_crud_util.py if desired,
but it is fully embedded here for literate programming.

--------------------------------------------------------------------------------
TEST CODE (INLINE)
--------------------------------------------------------------------------------

    import pytest
    from injector import Injector, Binder, singleton
    from sqlalchemy import create_engine, Column, Integer, String
    from sqlalchemy.orm import sessionmaker, Session, declarative_base

    from util.crud_util import CrudUtil, NotFoundError

    Base = declarative_base()

    class User(Base):
        __tablename__ = "user"
        id = Column(Integer, primary_key=True)
        name = Column(String)

    @pytest.fixture(scope="session")
    def engine():
        eng = create_engine("sqlite:///:memory:", future=True)
        Base.metadata.create_all(eng)
        return eng

    @pytest.fixture
    def session(engine) -> Session:
        SessionLocal = sessionmaker(bind=engine, expire_on_commit=False, future=True)
        with SessionLocal() as s:
            yield s

    def configure(binder: Binder, session: Session):
        util = CrudUtil()
        util.model = User
        util.session = session

        binder.bind(Session, to=session, scope=singleton)
        binder.bind(User, to=User, scope=singleton)
        binder.bind(CrudUtil, to=util, scope=singleton)

    @pytest.fixture
    def injector(session):
        return Injector(lambda binder: configure(binder, session))

    @pytest.fixture
    def util(injector) -> CrudUtil:
        return injector.get(CrudUtil)

    def test_create_and_get(util: CrudUtil):
        user = User(name="alice")
        user_id = util.create(user)

        fetched = util.get(user_id)
        assert fetched is not None
        assert fetched.name == "alice"

    def test_list(util: CrudUtil):
        util.create(User(name="bob"))
        util.create(User(name="carol"))

        users = util.list()
        names = {u.name for u in users}

        assert "bob" in names
        assert "carol" in names

    def test_update(util: CrudUtil):
        user = User(name="dave")
        user_id = util.create(user)

        def apply(obj):
            obj.name = "dave-updated"

        updated = util.update(user_id, apply)
        assert updated.name == "dave-updated"

    def test_delete(util: CrudUtil):
        user = User(name="erin")
        user_id = util.create(user)

        util.delete(user_id)
        assert util.get(user_id) is None

    def test_delete_missing(util: CrudUtil):
        with pytest.raises(NotFoundError):
            util.delete(9999)

--------------------------------------------------------------------------------
END OF INLINE TEST SUITE
--------------------------------------------------------------------------------


================================================================================
CRUD Utility Template (Implicit __init__, Annotated Attributes)
================================================================================
"""

from typing import Generic, TypeVar, List, Optional
from sqlalchemy import select
from sqlalchemy.orm import Session
from sqlalchemy.exc import (
    IntegrityError,
    ProgrammingError,
    OperationalError,
    NoResultFound,
    MultipleResultsFound,
)

T = TypeVar("T")  # ORM model
K = TypeVar("K")  # primary key type


class CrudError(Exception):
    pass


class NotFoundError(CrudError):
    pass


class MultipleRowsError(CrudError):
    pass


class DatabaseError(CrudError):
    pass


class CrudUtil(Generic[T, K]):
    """
    Generic CRUD utility using implicit __init__ and annotated attributes.

    Usage:

        util = CrudUtil()
        util.model = User
        util.session = session
    """

    model: type[T]
    session: Session

    # ----------------------------------------------------------------------
    # CREATE
    # ----------------------------------------------------------------------
    def create(self, obj: T) -> K:
        self.session.add(obj)
        self.session.flush()  # ensure PK is available

        try:
            stmt = select(self.model.id).where(self.model.id == obj.id)
            return self.session.scalar_one(stmt)

        except NoResultFound as exc:
            raise NotFoundError(f"{self.model.__name__} insert returned no row") from exc

        except MultipleResultsFound as exc:
            raise MultipleRowsError(f"{self.model.__name__} insert returned multiple rows") from exc

        except (IntegrityError, ProgrammingError, OperationalError) as exc:
            raise DatabaseError("Database error during insert") from exc

    # ----------------------------------------------------------------------
    # READ (single)
    # ----------------------------------------------------------------------
    def get(self, pk: K) -> Optional[T]:
        try:
            stmt = select(self.model).where(self.model.id == pk)
            return self.session.scalars(stmt).first()
        except Exception as exc:
            raise DatabaseError("Unexpected error during read") from exc

    # ----------------------------------------------------------------------
    # READ (list)
    # ----------------------------------------------------------------------
    def list(self) -> List[T]:
        try:
            stmt = select(self.model)
            return self.session.scalars(stmt).all()
        except Exception as exc:
            raise DatabaseError("Unexpected error during list") from exc

    # ----------------------------------------------------------------------
    # UPDATE
    # ----------------------------------------------------------------------
    def update(self, pk: K, apply) -> T:
        obj = self.get(pk)
        if obj is None:
            raise NotFoundError(f"{self.model.__name__} {pk} not found")

        apply(obj)
        self.session.flush()
        return obj

    # ----------------------------------------------------------------------
    # DELETE
    # ----------------------------------------------------------------------
    def delete(self, pk: K) -> None:
        obj = self.get(pk)
        if obj is None:
            raise NotFoundError(f"{self.model.__name__} {pk} not found")

        self.session.delete(obj)
        self.session.flush()
```
 
### History
#### Providers, Services, AND Decorators
Dependency Injection (DI) emerged as a formalized pattern in the early 2000s,
but its conceptual roots go back much further. The core idea — separating the
construction of an object from its use — appears in Smalltalk-80 patterns,
early Unix service registries, and even in the inversion-of-control principles
described by Ralph Johnson and the Gang of Four (1994). DI became widely
recognized when Martin Fowler published “Inversion of Control Containers and
the Dependency Injection Pattern” (2004), which gave the pattern its modern
name and taxonomy.

##### Providers
Providers originated as a way to externalize object creation logic. Instead of
a class instantiating its own dependencies, a provider function or factory
creates them. Java’s Spring Framework popularized provider-style factories in
the early 2000s, and later Guice (Google, 2006) formalized `@Provides` methods
as a first-class DI mechanism. Python's Injector library inherits this lineage:
a provider method declares *how* to build a dependency, while the DI container
decides *when* and *for whom* to build it.

##### Services
The term `service` predates DI and comes from distributed systems and
component-based architectures in the 1980s and 1990s. A `service` is simply a
long-lived, reusable component with a stable interface. DI frameworks adopted
the term to describe injectable application components. In AngularJS (2010),
`.service()` and `.factory()` formalized the distinction between constructor-
based services and provider-based factories. The Injector library in Python 
mirrors this concept: a service is any class that can be constructed and 
injected by the container.

##### Decorators
Decorators as a language feature originated in Python (PEP 318, 2004) and later
influenced annotation systems in Java, C#, and TypeScript. DI frameworks
quickly adopted decorators/annotations to mark constructors or functions as
injection points. Python’s @inject decorator follows this tradition: it signals
that the function’s parameters should be resolved by the DI container. This
mirrors JSR-330 from 2009.

SUMMARY
-------
Modern DI combines:
- *Inversion of Control* (objects do not build their own dependencies)
- *Providers* (explicit construction rules)
- *Services* (injectable components)
- *Decorators/annotations* (declarative injection points)

BarModule and BazModule have provider
methods that tell Injector exactly how to construct Bar[Baz] and Baz,
respectively. Foo's annotation `bar: Bar[Baz]` expresses the dependency graph,
and the Injector resolves it according to the provider rules defined in these
modules.
"""

### References: 
* https://stackoverflow.com/questions/3108023/passing-dependencies-of-dependencies-using-manual-constructor-injection-in-python 
* https://softwareengineering.stackexchange.com/questions/421212/dependency-injection-using-method-injection-vs-constructor-injection
* https://gist.github.com/mahmoodkhan/038a5358e96323dfe532bff690a1724c

### TypeAliasType
#### Code
```
# db_module.py
"""
A simple module showing how to use:
- TypeAliasType (PEP 695)
- SQLAlchemy
- injector
to build a small DB session system.

Includes a TODO comment warning against the anti-pattern of
referencing the TypeAliasType constructor at runtime.
"""

from typing import Any
from typing import TypeAliasType
from injector import Injector, Module, provider, singleton
from sqlalchemy import create_engine
from sqlalchemy.engine import Engine
from sqlalchemy.orm import sessionmaker, Session


# ---------------------------------------------------------
# Type aliases using TypeAliasType (PEP 695)
# ---------------------------------------------------------
# NOTE:
# These aliases are *typing-only*. They do NOT create runtime
# classes and must never be called or instantiated.
#
# TODO (anti-pattern warning):
#   Do NOT write code like:
#       s = SessionAlias()
#   or:
#       e = EngineAlias()
#   This is a misuse of TypeAliasType and will raise:
#       "TypeAliasType has no such method ..."
#
# Defensive check suggestion:
#   If you must validate values, check *isinstance(value, Session)*
#   or *isinstance(value, Engine)* — never against the alias.
EngineAlias = TypeAliasType("EngineAlias", Engine)
SessionAlias = TypeAliasType("SessionAlias", Session)


# ---------------------------------------------------------
# Registry for created engines and sessions
# ---------------------------------------------------------
class DBRegistry:
    """
    Stores engines and sessions created by DBConfig.
    """

    def __init__(self) -> None:
        self.engines: dict[str, EngineAlias] = {}
        self.sessions: dict[str, SessionAlias] = {}

    def add_engine(self, name: str, engine: EngineAlias) -> None:
        self.engines[name] = engine

    def add_session(self, name: str, session: SessionAlias) -> None:
        self.sessions[name] = session


# ---------------------------------------------------------
# Configurator for engine + sessionmaker
# ---------------------------------------------------------
class DBConfig:
    """
    Builds SQLAlchemy engines and sessionmakers.
    """

    def __init__(self, registry: DBRegistry) -> None:
        self.registry = registry

    def configure_engine(self, name: str, url: str, **kwargs: Any) -> EngineAlias:
        """
        Create an engine and return it as EngineAlias.
        This is a valid use of TypeAliasType: the alias is
        used only as a return type, not as a runtime object.
        """
        engine = create_engine(url, **kwargs)
        self.registry.add_engine(name, engine)
        return engine  # EngineAlias returned here

    def configure_sessionmaker(self, name: str, engine: EngineAlias) -> sessionmaker:
        maker = sessionmaker(bind=engine, expire_on_commit=False)
        # Store a sample session instance for visibility
        self.registry.add_session(name, maker())
        return maker


# ---------------------------------------------------------
# Injectable DB session wrapper
# ---------------------------------------------------------
class DBSession:
    """
    A simple injectable wrapper that yields a SQLAlchemy Session.
    """

    def __init__(self, maker: sessionmaker) -> None:
        self._maker = maker

    def session(self) -> SessionAlias:
        """
        Return a real SQLAlchemy Session instance.
        The return type is SessionAlias, but the object
        is still a real Session at runtime.
        """
        return self._maker()  # SessionAlias returned here


# ---------------------------------------------------------
# Injector module wiring everything together
# ---------------------------------------------------------
class DBModule(Module):

    @singleton
    @provider
    def provide_registry(self) -> DBRegistry:
        return DBRegistry()

    @singleton
    @provider
    def provide_config(self, registry: DBRegistry) -> DBConfig:
        return DBConfig(registry)

    @singleton
    @provider
    def provide_sessionmaker(self, config: DBConfig) -> sessionmaker:
        # Default engine for demonstration
        engine = config.configure_engine("default", "sqlite:///:memory:")
        return config.configure_sessionmaker("default", engine)

    @provider
    def provide_db_session(self, maker: sessionmaker) -> DBSession:
        return DBSession(maker)


# ---------------------------------------------------------
# Example usage
# ---------------------------------------------------------
if __name__ == "__main__":
    injector = Injector([DBModule()])
    db_session = injector.get(DBSession)

    with db_session.session() as s:
        print("Session opened:", s)
```

#### Test
```
import pytest
from injector import Injector
from sqlalchemy.engine import Engine
from sqlalchemy.orm import Session, sessionmaker

from db_module import (
    DBModule,
    DBRegistry,
    DBConfig,
    DBSession,
    EngineAlias,
    SessionAlias,
)


def test_engine_creation_and_registry_population():
    injector = Injector([DBModule()])
    config = injector.get(DBConfig)
    registry = injector.get(DBRegistry)

    engine = config.configure_engine("main", "sqlite:///:memory:")

    assert isinstance(engine, Engine)
    assert "main" in registry.engines
    assert registry.engines["main"] is engine


def test_sessionmaker_creation_and_registry_population():
    injector = Injector([DBModule()])
    config = injector.get(DBConfig)
    registry = injector.get(DBRegistry)

    engine = config.configure_engine("main", "sqlite:///:memory:")
    maker = config.configure_sessionmaker("main", engine)

    assert isinstance(maker, sessionmaker)
    assert "main" in registry.sessions
    assert isinstance(registry.sessions["main"], Session)


def test_db_session_provides_real_session():
    injector = Injector([DBModule()])
    db_session = injector.get(DBSession)

    s = db_session.session()

    assert isinstance(s, Session)
    assert isinstance(s, SessionAlias)  # type alias check


def test_type_alias_is_not_callable():
    """
    Ensures the anti-pattern described in the TODO comment is caught:
    TypeAliasType must NOT be called like a constructor.
    """

    # EngineAlias and SessionAlias are NOT runtime types.
    # Calling them should raise a TypeError.
    with pytest.raises(TypeError):
        EngineAlias()  # incorrect usage

    with pytest.raises(TypeError):
        SessionAlias()  # incorrect usage


def test_registry_stores_alias_types_correctly():
    injector = Injector([DBModule()])
    config = injector.get(DBConfig)
    registry = injector.get(DBRegistry)

    engine = config.configure_engine("alpha", "sqlite:///:memory:")
    maker = config.configure_sessionmaker("alpha", engine)
    session = maker()

    assert isinstance(registry.engines["alpha"], EngineAlias)
    assert isinstance(registry.sessions["alpha"], SessionAlias)
```
##  Dependency vs Metadata

| Aspect | Service Locator (Smalltalk perspective) | RADICORE Framework | How it avoids DI | Radicore Data Dictionary Example | Postgres Equivalent to Radicore Schema | Python Equivalent Idiom (PEP Quote) |
|--------|-----------------------------------------|--------------------|------------------|----------------------------------|----------------------------------------|-------------------------------------|
| Pattern Type | A global object that answers messages to supply collaborators, much like a shared dictionary of services. | Full RAD framework | RADICORE sidesteps DI entirely by not using containers or injection mechanisms. | A table definition in the data dictionary automatically generates CRUD scripts. | CREATE TABLE customer (cust_id SERIAL PRIMARY KEY, name TEXT, address TEXT); | PEP 20: `Explicit is better than implicit.` |
| Dependency Handling | Instead of declaring collaborators, objects send a message to the locator to fetch what they need, akin to asking the system dictionary for a class. | No DI container; dependencies explicit via database schema | Dependencies are derived directly from schema metadata, not injected. | Example: customer table with fields cust_id, name, address drives form and validation code. | CREATE TABLE customer (cust_id SERIAL PRIMARY KEY, name VARCHAR(100), address VARCHAR(255)); | PEP 20: `In the face of ambiguity, refuse the temptation to guess.` |
| Transparency | The object’s protocol doesn’t reveal its collaborators; you must read the message sends to the locator to know what’s required. | Dependencies visible in transaction scripts and schema | RADICORE makes dependencies explicit in generated transaction scripts. | Data dictionary entry shows field types, constraints, and relationships. | CREATE TABLE order (order_id SERIAL PRIMARY KEY, cust_id INT REFERENCES customer(cust_id), total NUMERIC); | PEP 20: `Readability counts.` |
| Coupling | Objects become coupled to the locator’s protocol, much like coupling to the global Smalltalk SystemDictionary. | Coupling to database schema, but framework is consistent | Avoids coupling to DI frameworks by anchoring logic in database definitions. | Example: order table links to customer via foreign key; RADICORE generates navigation automatically. | ALTER TABLE order ADD CONSTRAINT fk_customer FOREIGN KEY (cust_id) REFERENCES customer(cust_id); | PEP 20: `Special cases aren't special enough to break the rules.` |
| Testing | Configuration is driven by environment variables; objects read values at runtime instead of mocks, similar to how Smalltalk images rely on global settings. | Easier (tests can use schema-driven mocks) | Tests rely on schema-driven artifacts, not DI setup. | Schema metadata can be mocked to simulate different table states. | Use INSERT INTO customer ... with test data; Postgres schema enforces constraints automatically. | PEP 20: `Errors should never pass silently.` |
| Philosophy | Convenience through indirection, but at the cost of clarity — reminiscent of relying on globals in Smalltalk rather than explicit collaboration. | Pragmatic, database-first, avoids DI complexity | RADICORE's philosophy is "no DI needed" — schema drives everything. | Example: Data dictionary entry defines validation rules (e.g., email must match regex). | ALTER TABLE customer ADD CONSTRAINT email_chk CHECK (email ~* '^[^@]+@[^@]+$'); | PEP 20: `Simple is better than complex.` |

## Code Review
### FAQ: Why the Refactoring Rules Exist (GoF + PEP References)

#### Q1 — Why does the module default to the PostgreSQL dialect?
Because a single explicit default avoids ambiguity and keeps behavior predictable.  
**GoF:** Singleton — one authoritative dialect instance.  
**PEP:** PEP 20 — “There should be one obvious way to do it.”

#### Q2 — Why must the CLI use argparse?
Because argparse is the standard, batteries‑included interface for command‑line parsing.  
**GoF:** Facade — argparse wraps complex parsing behind a simple API.  
**PEP:** PEP 8 — Prefer the standard library.

#### Q3 — Why must CLI execution live under `if __name__ == "__main__"`?
Because imports should never trigger execution or side effects.  
**GoF:** Command — execution is invoked explicitly.  
**PEP:** PEP 299 — Main module execution should be explicit.

#### Q4 — Why must every `if` condition be a single predicate function call?
Because isolating conditions improves clarity, testability, and reuse.  
**GoF:** Strategy — each predicate is a strategy for evaluating a condition.  
**PEP:** PEP 20 — “Simple is better than complex.”

#### Q5 — Why must each conditional branch be handled by its own function?
Because branching logic becomes modular and easier to maintain.  
**GoF:** State — each branch is a state handler.  
**PEP:** PEP 20 — “Readability counts.”

#### Q6 — Why must all loops be moved into dedicated helper functions?
Because loops are control flow and should not be embedded inside unrelated logic.  
**GoF:** Iterator — iteration is encapsulated.  
**PEP:** PEP 20 — “Flat is better than nested.”

#### Q7 — Why must loops never appear inside conditionals?
Because mixing iteration and branching creates hidden complexity.  
**GoF:** Single Responsibility Principle — each block does one thing.  
**PEP:** PEP 20 — “Complex is better than complicated.”

#### Q8 — Why must predicate helpers be small, named, and reused?
Because naming conditions makes intent explicit and avoids magic booleans.  
**GoF:** Interpreter — predicates act like grammar rules.  
**PEP:** PEP 20 — “Explicit is better than implicit.”

#### Q9 — Why must the example SQLAlchemy statement be built in its own function?
Because object creation is a separate concern from SQL rendering.  
**GoF:** Factory Method — encapsulates construction.  
**PEP:** PEP 20 — “Separate concerns.”

#### Q10 — Why must rendering APIs be separated?
Because each API has a distinct purpose and should not be overloaded.  
**GoF:** Interface Segregation Principle — clients depend only on what they use.  
**PEP:** PEP 20 — “Do one thing well.”

#### Q11 — Why must parameter formatting be isolated?
Because formatting is a transformation, not part of SQL compilation.  
**GoF:** Decorator — formatting decorates raw values.  
**PEP:** PEP 20 — “Explicit is better than implicit.”

#### Q12 — Why must the dispatcher only route and never perform work?
Because dispatching is coordination, not computation.  
**GoF:** Mediator — coordinates without doing the work.  
**PEP:** PEP 20 — “Separation of concerns improves clarity.”

#### Q13 — Why must the public API remain import‑friendly and side‑effect‑free?
Because modules should be safe to import in any context.  
**GoF:** Proxy — stable interface without side effects.  
**PEP:** PEP 328 — Imports should not cause execution.

#### Q14 — Why must constraints and caveats be documented inline?
Because documentation is part of the interface contract.  
**GoF:** Design by Contract (conceptual) — document assumptions.  
**PEP:** PEP 257 — Docstring conventions.

## Dumps
### Env
```
import os

# ============================================================
# DECLARATIVE ENVIRONMENT VARIABLE DEFINITIONS
# ============================================================

ENV_VARS = [
    # ---- CORE AWS SETTINGS ----
    {
        "name": "AWS_REGION",
        "comment": "Region your code thinks it's running in"
    },
    {
        "name": "AWS_ACCESS_KEY_ID",
        "comment": "Mock or real AWS access key (task role or local dev)"
    },
    {
        "name": "AWS_SECRET_ACCESS_KEY",
        "comment": "Mock or real AWS secret key (task role or local dev)"
    },
    {
        "name": "AWS_SESSION_TOKEN",
        "comment": "Session token for temporary AWS credentials"
    },

    # ---- RUNTIME IDENTIFICATION ----
    {
        "name": "AWS_EXECUTION_ENV",
        "comment": "Identifies runtime: AWS_Lambda_*, AWS_ECS_FARGATE, AWS_ECS_EC2"
    },

    # ---- ECS METADATA ----
    {
        "name": "ECS_CONTAINER_METADATA_URI_V4",
        "comment": "Metadata endpoint for ECS/Fargate tasks"
    },

    # ---- LAMBDA-SPECIFIC ----
    {
        "name": "AWS_LAMBDA_FUNCTION_NAME",
        "comment": "Lambda function name (if running in Lambda)"
    },
    {
        "name": "AWS_LAMBDA_LOG_GROUP_NAME",
        "comment": "CloudWatch log group for Lambda"
    },
    {
        "name": "AWS_LAMBDA_LOG_STREAM_NAME",
        "comment": "CloudWatch log stream for Lambda"
    },

    # ---- APPLICATION CONFIG ----
    {
        "name": "QUEUE_URL",
        "comment": "Example: SQS queue URL for worker loops"
    },
    {
        "name": "LOG_LEVEL",
        "comment": "Application log level (DEBUG, INFO, etc.)"
    },
]


# ============================================================
# FUNCTIONS
# ============================================================

def list_declared_env_vars():
    """
    Print the declarative list of environment variables with comments.
    """
    print("=== DECLARED ENVIRONMENT VARIABLES ===")
    for item in ENV_VARS:
        name = item["name"]
        comment = item["comment"]
        value = os.environ.get(name, "<not set>")
        print(f"{name} = {value}    # {comment}")
    print()


def list_actual_env_vars():
    """
    Print all actual environment variables visible to the process.
    """
    print("=== ACTUAL ENVIRONMENT VARIABLES ===")
    for key, value in os.environ.items():
        print(f"{key}={value}")
    print()


# ============================================================
# MAIN
# ============================================================

if __name__ == "__main__":
    list_declared_env_vars()
    list_actual_env_vars()
```

## Tests
### Pytest /UnitTest Toggle
```
# ============================================================
# TEST ADAPTER PATTERN (PYTEST ↔ UNITTEST)
# ============================================================
"""
We provide a small adapter layer so the same inline tests can run
under either pytest or unittest without modification.

The adapter exposes a single function:

    assert_equal(a, b, message)

Internally, it chooses the correct assertion mechanism based on
which framework is active.

Detection rules:
- If pytest is imported, use pytest-style assertions.
- Otherwise, fall back to unittest.TestCase assertions.

This keeps the test code framework-agnostic.
"""

# Attempt to detect pytest
try:
    import pytest  # noqa: F401
    _USING_PYTEST = True
except Exception:
    _USING_PYTEST = False

# Prepare unittest fallback
import unittest
_unittest_case = unittest.TestCase()


def assert_equal(a, b, message=""):
    """
    Adapter assertion:
    - Under pytest: rely on Python's built-in assert (pytest rewrites it)
    - Under unittest: use TestCase.assertEqual
    """
    if _USING_PYTEST:
        # pytest rewrites assert statements to provide rich introspection
        assert a == b, message
    else:
        # unittest requires explicit method calls
        _unittest_case.assertEqual(a, b, message)

# Usage
# assert_equal(os.environ["AWS_REGION"], "test-region", "AWS_REGION override failed")
```

### Injector Pattern for Pytest/Unittest Toggle
```
# ============================================================
# TEST ADAPTER PATTERN USING PYTHON INJECTOR
# ============================================================
"""
We now replace the earlier if/else detection with a proper Adapter
Pattern implemented using the python-injector library.

The idea:

1. Define an abstract AssertionBackend interface.
2. Provide two concrete implementations:
      - PytestAssertionBackend
      - UnittestAssertionBackend
3. Use Injector to bind the correct backend at runtime.
4. Expose a single function: assert_equal(a, b, message)

This keeps the test code framework-agnostic and clean.
"""

from injector import Injector, Module, provider, singleton
import unittest

# ---- 1. Abstract interface ----

class AssertionBackend:
    """Abstract interface for assertion behavior."""
    def assert_equal(self, a, b, message=""):
        raise NotImplementedError


# ---- 2. Concrete implementations ----

class PytestAssertionBackend(AssertionBackend):
    """Uses pytest's rewritten assert statements."""
    def assert_equal(self, a, b, message=""):
        assert a == b, message


class UnittestAssertionBackend(AssertionBackend):
    """Uses unittest.TestCase assertions."""
    _case = unittest.TestCase()

    def assert_equal(self, a, b, message=""):
        self._case.assertEqual(a, b, message)


# ---- 3. Injector module that selects backend ----

class TestFrameworkModule(Module):
    """
    Chooses the assertion backend based on import availability.
    This is the Adapter Pattern: the client code never knows
    which backend is active.
    """
    @provider
    @singleton
    def provide_assertion_backend(self) -> AssertionBackend:
        try:
            import pytest  # noqa: F401
            return PytestAssertionBackend()
        except Exception:
            return UnittestAssertionBackend()


# ---- 4. Build injector and expose unified function ----

_injector = Injector([TestFrameworkModule()])
_assert_backend = _injector.get(AssertionBackend)

def assert_equal(a, b, message=""):
    """
    Unified assertion function.
    Delegates to whichever backend Injector selected.
    """
    _assert_backend.assert_equal(a, b, message)

# Usage
# assert_equal(os.environ["AWS_REGION"], "test-region", "AWS_REGION override failed")
```

## IP Proxy Setup and Teardown
```
"""
=pod

=head1 NAME

temp_ec2_proxy.py — A literate‑programming walkthrough for spinning up a
temporary EC2 instance with an Elastic IP, installing a proxy on it,
testing egress, and tearing everything down.

=head1 OVERVIEW

This script demonstrates the canonical pattern for testing an IP allowlist
without ever changing the local machine’s IP address.

Instead of spoofing packets, we:

1. Create a temporary EC2 instance.
2. Allocate an Elastic IP.
3. Associate the EIP with the instance.
4. Install Squid as a proxy.
5. Route a test request through that proxy.
6. Destroy all resources.

All logic is embedded inline with narrative explanation, in classic
literate‑programming style.

=cut
"""

import boto3
import time
import paramiko
import requests

#---------------------------------------------------------------------------
"""
=head1 SECTION 1: AWS CONFIGURATION

We begin by defining the AWS region, AMI, instance type, and the names of
temporary resources. These values are intentionally simple and disposable.

=cut
"""
#---------------------------------------------------------------------------

REGION = "us-east-1"
AMI = "ami-0c02fb55956c7d316"  # Amazon Linux 2
INSTANCE_TYPE = "t3.micro"
KEY_NAME = "temp-proxy-key"
SECURITY_GROUP_NAME = "temp-proxy-sg"

ec2 = boto3.resource("ec2", region_name=REGION)
client = boto3.client("ec2", region_name=REGION)

#---------------------------------------------------------------------------
"""
=head1 SECTION 2: KEYPAIR CREATION

We create a temporary keypair so we can SSH into the instance to install
the proxy. The private key is written to a local PEM file.

=cut
"""
#---------------------------------------------------------------------------

def create_keypair():
    print("Creating temporary keypair...")
    kp = client.create_key_pair(KeyName=KEY_NAME)
    with open("temp-proxy.pem", "w") as f:
        f.write(kp["KeyMaterial"])
    return "temp-proxy.pem"

#---------------------------------------------------------------------------
"""
=head1 SECTION 3: SECURITY GROUP CREATION

We create a security group that allows:

- SSH (22)
- Squid proxy port (3128)

This is intentionally permissive because the instance is temporary.

=cut
"""
#---------------------------------------------------------------------------

def create_security_group():
    print("Creating security group...")
    vpc_id = list(ec2.vpcs.all())[0].id
    sg = client.create_security_group(
        GroupName=SECURITY_GROUP_NAME,
        Description="Temporary proxy SG",
        VpcId=vpc_id
    )
    client.authorize_security_group_ingress(
        GroupId=sg["GroupId"],
        IpPermissions=[
            {"IpProtocol": "tcp", "FromPort": 22, "ToPort": 22,
             "IpRanges": [{"CidrIp": "0.0.0.0/0"}]},
            {"IpProtocol": "tcp", "FromPort": 3128, "ToPort": 3128,
             "IpRanges": [{"CidrIp": "0.0.0.0/0"}]},
        ],
    )
    return sg["GroupId"]

#---------------------------------------------------------------------------
"""
=head1 SECTION 4: INSTANCE LAUNCH

We launch a t3.micro instance using Amazon Linux 2. We wait until it is
running before proceeding.

=cut
"""
#---------------------------------------------------------------------------

def launch_instance(sg_id):
    print("Launching EC2 instance...")
    instance = ec2.create_instances(
        ImageId=AMI,
        InstanceType=INSTANCE_TYPE,
        KeyName=KEY_NAME,
        MinCount=1,
        MaxCount=1,
        SecurityGroupIds=[sg_id],
    )[0]

    instance.wait_until_running()
    instance.reload()
    print("Instance launched:", instance.id)
    return instance

#---------------------------------------------------------------------------
"""
=head1 SECTION 5: ELASTIC IP ALLOCATION

We allocate a fresh Elastic IP and associate it with the instance. This
becomes the egress IP for all proxy traffic.

=cut
"""
#---------------------------------------------------------------------------

def allocate_eip(instance):
    print("Allocating Elastic IP...")
    eip = client.allocate_address(Domain="vpc")
    client.associate_address(
        AllocationId=eip["AllocationId"],
        InstanceId=instance.id
    )
    print("Elastic IP:", eip["PublicIp"])
    return eip["PublicIp"]

#---------------------------------------------------------------------------
"""
=head1 SECTION 6: INSTALLING THE PROXY

We SSH into the instance and install Squid. This gives us a simple,
production‑standard HTTP proxy that will use the Elastic IP as its egress.

=cut
"""
#---------------------------------------------------------------------------

def ssh_and_install_proxy(ip, keyfile):
    print("Installing Squid proxy on instance...")
    key = paramiko.RSAKey.from_private_key_file(keyfile)
    ssh = paramiko.SSHClient()
    ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())

    # Wait for SSH to be ready
    while True:
        try:
            ssh.connect(ip, username="ec2-user", pkey=key, timeout=5)
            break
        except Exception:
            time.sleep(5)

    cmds = [
        "sudo yum install -y squid",
        "sudo systemctl enable squid",
        "sudo systemctl start squid",
    ]

    for cmd in cmds:
        ssh.exec_command(cmd)
        time.sleep(2)

    ssh.close()
    print("Squid proxy installed and running.")

#---------------------------------------------------------------------------
"""
=head1 SECTION 7: TESTING THE PROXY

We send a request through the proxy to a public IP‑echo service. The
response should show the Elastic IP, confirming that the allowlist test
is valid.

=cut
"""
#---------------------------------------------------------------------------

def test_proxy(ip):
    print("Testing proxy egress...")
    proxies = {
        "http": f"http://{ip}:3128",
        "https": f"http://{ip}:3128",
    }
    r = requests.get("https://api.ipify.org?format=json", proxies=proxies, timeout=10)
    print("Proxy egress IP:", r.json())

#---------------------------------------------------------------------------
"""
=head1 SECTION 8: CLEANUP

We terminate the instance, delete the security group, and delete the
temporary keypair. This ensures no AWS resources are left behind.

=cut
"""
#---------------------------------------------------------------------------

def cleanup(instance, sg_id):
    print("Cleaning up resources...")
    instance.terminate()
    instance.wait_until_terminated()
    client.delete_security_group(GroupId=sg_id)
    client.delete_key_pair(KeyName=KEY_NAME)
    print("Cleanup complete.")

#---------------------------------------------------------------------------
"""
=head1 SECTION 9: MAIN EXECUTION FLOW

This is the orchestrating function. It ties together all the steps above
into a single, readable narrative.

=cut
"""
#---------------------------------------------------------------------------

def main():
    keyfile = create_keypair()
    sg_id = create_security_group()
    instance = launch_instance(sg_id)
    ip = allocate_eip(instance)
    ssh_and_install_proxy(ip, keyfile)
    test_proxy(ip)
    cleanup(instance, sg_id)

#---------------------------------------------------------------------------
"""
=head1 EXECUTION

If this file is run as a script, we execute the main workflow. If it is
imported, the functions remain available for reuse.

=cut
"""
#---------------------------------------------------------------------------

if __name__ == "__main__":
    main()
```

## TDD CSS Port

### test_fizzbuzz_css_port.py

```
import pytest
from fizzbuzz_css_port import Checkbox, css_generated_content, fizzbuzz_css_sequence


def test_default_content():
    cb = Checkbox(7)
    cb.checked = True
    assert css_generated_content(cb) == "7"


@pytest.mark.parametrize("n", [5, 15, 25, 35, 45, 55, 65, 75, 85, 95])
def test_buzz(n):
    cb = Checkbox(n)
    cb.checked = True
    expected = "BUZZ" if str(n).endswith("5") else "FIZZBUZZ"
    assert css_generated_content(cb) == expected


@pytest.mark.parametrize("n", [3, 6, 9, 13, 16, 19, 23, 26, 29])
def test_fizz(n):
    cb = Checkbox(n)
    cb.checked = True
    assert css_generated_content(cb) == "FIZZ"


@pytest.mark.parametrize("n", [10, 20, 30, 40, 50, 60, 70, 80, 90, 100])
def test_fizzbuzz(n):
    cb = Checkbox(n)
    cb.checked = True
    assert css_generated_content(cb) == "FIZZBUZZ"


def test_sequence_length():
    seq = fizzbuzz_css_sequence(100)
    assert len(seq) == 100


def test_sequence_first_last():
    seq = fizzbuzz_css_sequence(100)
    assert seq[0] == "1"
    assert seq[-1] == "FIZZBUZZ"
```
### fizzbuzz_css_port.py
```
class Checkbox:
    """
    Represents the CSS checkbox element with a data-n attribute.
    """
    def __init__(self, n: int):
        self.n = n
        self.checked = False

    @property
    def data_n(self):
        return str(self.n)


def css_generated_content(checkbox: Checkbox) -> str:
    """
    Direct port of the CSS cascade:

    1. Default: content: attr(data-n)
    2. BUZZ: [data-n$="5"], [data-n$="0"]
    3. FIZZ: [data-n$="3"], [data-n$="6"], [data-n$="9"]
    4. FIZZBUZZ: [data-n$="0"] (overrides)
    """

    s = checkbox.data_n

    # CSS cascade order (bottom overrides top)
    content = s  # default

    # BUZZ
    if s.endswith(("5", "0")):
        content = "BUZZ"

    # FIZZ
    if s.endswith(("3", "6", "9")):
        content = "FIZZ"

    # FIZZBUZZ (final override)
    if s.endswith("0"):
        content = "FIZZBUZZ"

    return content


def fizzbuzz_css_sequence(limit=100):
    """
    Creates checkboxes 1..limit, marks them checked (like clicking),
    and returns the CSS-generated content for each.
    """
    seq = []
    for n in range(1, limit + 1):
        cb = Checkbox(n)
        cb.checked = True
        seq.append(css_generated_content(cb))
    return seq
```

## TDD Using Inline Assertions
### Decouple Branching and Looping into Pure Functions
```
"""
pure_transforms.py — modulino of pure functions

All functions here:
- have no side effects
- do not import zeep
- do not import requests
- do not touch the network
- are fully testable with inline assertions
"""

def build_list_metadata_query(type_name, folder=None):
    assert isinstance(type_name, str)
    if folder:
        return {"type": type_name, "folder": folder}
    return {"type": type_name}

def normalize_metadata_result(result):
    assert isinstance(result, list)
    for item in result:
        assert "fullName" in item
    return result


def main():
    # Inline self-test
    q = build_list_metadata_query("ApexClass")
    assert q == {"type": "ApexClass"}

    r = normalize_metadata_result([{"fullName": "X"}])
    assert r[0]["fullName"] == "X"

    print("pure_transforms modulino OK")


if __name__ == "__main__":
    main()
```

All logic that would have been mocked must be extracted into pure functions.

### Thin Client

```
"""
zeep_metadata_client.py — modulino

Thin SOAP shell with inline assertions.
"""

import requests
from zeep import Client
from zeep.transports import Transport

from metadata_client import MetadataClient
from pure_transforms import (
    build_list_metadata_query,
    normalize_metadata_result
)

class ZeepMetadataClient(MetadataClient):
    def __init__(self, wsdl_url, session_id, instance_url):
        assert wsdl_url.startswith("http")
        assert session_id
        assert instance_url.startswith("https://")

        session = requests.Session()
        session.headers.update({"Authorization": f"Bearer {session_id}"})

        self.client = Client(wsdl_url, transport=Transport(session=session))

        self.service = self.client.create_service(
            "{http://soap.sforce.com/2006/04/metadata}MetadataBinding",
            f"{instance_url}/services/Soap/m/60.0"
        )

    def list_metadata(self, type_name, folder=None):
        query = build_list_metadata_query(type_name, folder)
        result = self.service.listMetadata([query], 60.0)
        return normalize_metadata_result(result)

    def create_metadata(self, metadata_type, body):
        assert "fullName" in body
        md = [{"fullName": body["fullName"], **body}]
        return self.service.createMetadata(metadata_type, md)

    def update_metadata(self, metadata_type, body):
        assert "fullName" in body
        md = [{"fullName": body["fullName"], **body}]
        return self.service.updateMetadata(metadata_type, md)

    def retrieve(self, package_xml):
        assert "<" in package_xml
        return self.service.retrieve({"unpackaged": package_xml})


def main():
    print("ZeepMetadataClient modulino loaded. Inline assertions active.")


if __name__ == "__main__":
    main()
```

All assertions must reference arguments to avoid side effects since:
* You can't isolate dependencies.
* You can't fake the network.
* You can't stub the external API signature.
* You can't mock the external HTTP request/response

### Git Submodule Setup
```
"""
literate_submodule_manager.py

───────────────────────────────────────────────────────────────────────────────
SECTION 0 — Why This Exists: Submodule vs. Global Symlink
───────────────────────────────────────────────────────────────────────────────

Before diving into the mechanics, it helps to understand *why* this module uses
a Git submodule instead of a global symlink.

A global symlink is the simplest possible way to “point” one folder at another.
It creates a shortcut on your machine that says:

    “Whenever you look at folder A, actually use folder B.”

This works fine for a single developer on a single machine, but it breaks down
as soon as you need:

• reproducibility  
• version control  
• collaboration  
• CI/CD  
• pinned versions  
• cross‑platform behavior  
• a history of which version was used when  

A global symlink is *local state*.  
It is invisible to Git, invisible to teammates, and invisible to automation.

A Git submodule, by contrast, is:

• versioned  
• recorded in the repository  
• portable across machines  
• pinned to a specific commit  
• visible to every collaborator  
• compatible with CI/CD  
• reproducible forever  

A submodule says:

    “This shared repository depends on *this exact version* of the main project.”

And because Git tracks that relationship, every clone of the shared repository
can reproduce the same state — something a symlink can never guarantee.

This module exists to automate the submodule workflow so it is as easy as a
symlink, but with all the benefits of proper version tracking.

───────────────────────────────────────────────────────────────────────────────
SECTION 1 — Imports and Helpers
───────────────────────────────────────────────────────────────────────────────
"""

from __future__ import annotations

import subprocess
from pathlib import Path
from typing import Optional


def _run(cmd: list[str], cwd: Optional[Path] = None) -> None:
    """
    Run a shell command using subprocess, raising an error if it fails.

    This is the single place where we actually invoke external commands.
    All higher-level functions describe *intent*; this function performs it.
    """
    print(f"→ Running: {' '.join(cmd)} (cwd={cwd or Path.cwd()})")
    subprocess.run(cmd, cwd=str(cwd) if cwd else None, check=True)


"""
───────────────────────────────────────────────────────────────────────────────
SECTION 2 — Adding the Submodule
───────────────────────────────────────────────────────────────────────────────
"""

def add_submodule_foo(
    repo_url: str,
    path: str = "foo",
    branch: str = "main",
    name: str = "foo",
) -> None:
    """
    Add the main project as a Git submodule using `git submodule add`.

    This corresponds to the conceptual step:
    “Attach the main project to the shared repository as a submodule.”

    Command (conceptual):

        git submodule add \
            --name foo \
            --branch main \
            --force \
            <repo_url> \
            foo
    """
    cmd = [
        "git",
        "submodule",
        "add",
        "--name",
        name,
        "--branch",
        branch,
        "--force",
        repo_url,
        path,
    ]
    _run(cmd)


"""
───────────────────────────────────────────────────────────────────────────────
SECTION 3 — Initializing and Updating Submodules
───────────────────────────────────────────────────────────────────────────────
"""

def init_and_update_submodules(recursive: bool = True) -> None:
    """
    Initialize and update all submodules in the shared repository.

    Command (conceptual):

        git submodule update --init --recursive
    """
    cmd = ["git", "submodule", "update", "--init"]
    if recursive:
        cmd.append("--recursive")
    _run(cmd)


"""
───────────────────────────────────────────────────────────────────────────────
SECTION 4 — Updating the Submodule to the Latest Version
───────────────────────────────────────────────────────────────────────────────
"""

def update_submodule_foo_to_latest(
    path: str = "foo",
    remote: bool = True,
    recursive: bool = False,
) -> None:
    """
    Update the `foo` submodule to the latest commit on its tracked branch.

    Command (conceptual):

        git submodule update --remote -- foo
    """
    cmd = ["git", "submodule", "update"]
    if remote:
        cmd.append("--remote")
    if recursive:
        cmd.append("--recursive")
    cmd.extend(["--", path])
    _run(cmd)


"""
───────────────────────────────────────────────────────────────────────────────
SECTION 5 — Pinning the Submodule to a Specific Commit
───────────────────────────────────────────────────────────────────────────────
"""

def checkout_specific_commit_in_foo(commit: str, path: str = "foo") -> None:
    """
    Pin the `foo` submodule to a specific commit.

    Conceptual commands:

        cd foo
        git checkout <commit>
    """
    submodule_dir = Path(path)
    _run(["git", "checkout", commit], cwd=submodule_dir)


"""
───────────────────────────────────────────────────────────────────────────────
SECTION 6 — Refreshing the Poetry Environment
───────────────────────────────────────────────────────────────────────────────
"""

def poetry_install() -> None:
    """
    Reinstall dependencies using Poetry.

    Conceptual command:

        poetry install
    """
    _run(["poetry", "install"])


def poetry_rebuild_env(python_executable: str = "python") -> None:
    """
    Force a full rebuild of the Poetry environment.

    Conceptual sequence:

        poetry env remove python
        poetry install
    """
    _run(["poetry", "env", "remove", python_executable])
    _run(["poetry", "install"])


"""
───────────────────────────────────────────────────────────────────────────────
SECTION 7 — High-Level Flows
───────────────────────────────────────────────────────────────────────────────
"""

def flow_add_and_init_foo(repo_url: str) -> None:
    """
    First-time setup:

    1. Add the main project as a submodule.
    2. Initialize and update submodules.
    3. Install dependencies via Poetry.
    """
    add_submodule_foo(repo_url=repo_url)
    init_and_update_submodules(recursive=True)
    poetry_install()


def flow_update_foo_to_latest_and_refresh_env() -> None:
    """
    Routine maintenance:

    1. Update the submodule to the latest version.
    2. Refresh the Poetry environment.
    """
    update_submodule_foo_to_latest(path="foo", remote=True, recursive=False)
    poetry_install()


def flow_pin_foo_to_specific_commit_and_rebuild_env(commit: str) -> None:
    """
    Exact version pinning:

    1. Pin the submodule to a specific commit.
    2. Rebuild the Poetry environment from scratch.
    """
    checkout_specific_commit_in_foo(commit=commit, path="foo")
    poetry_rebuild_env()
```

### Shell Script Persistence
```
# git init ~/.dotfiles
# cd ~/.dotfiles
# touch shell_functions.sh
# echo 'pylintn() { pylint --reports=n --score=n "$@"; }' >> shell_functions.sh
# git add shell_functions.sh
# git commit -m "add pylintn function"
# git branch -M main
# git remote add origin <YOUR_REMOTE_URL>
# git push -u origin main
# echo 'source ~/.dotfiles/shell_functions.sh' >> ~/.bashrc
# On a new machine:
# git clone <YOUR_REMOTE_URL> ~/.dotfiles
# echo 'source ~/.dotfiles/shell_functions.sh' >> ~/.bashrc

pylintn() {
    pylint --reports=n --score=n "$@"
}
```

### Fn w/ Side Effects vs Pure Fn Testing
```def foo(bar, monkeypatch) -> None:
    # bar:
    #     A regular argument or pytest fixture used by the test.
    #     Its meaning depends on your test design. It is not related
    #     to monkeypatching unless you explicitly use it that way.

    # monkeypatch:
    #     This is pytest's monkeypatch fixture. It allows you to
    #     temporarily modify attributes, environment variables, or
    #     imported objects during a test.
    #
    #     You SHOULD use monkeypatch when:
    #       - You need to replace a function or method for the duration of the test
    #       - You need to override an environment variable
    #       - You need to replace a module-level constant
    #       - You need to stub out I/O, network calls, or database access
    #       - You want to isolate the unit under test from external dependencies
    #
    #     You should NOT use monkeypatch when:
    #       - You can pass dependencies directly into the function (dependency injection)
    #       - You only need a simple mock object (use unittest.mock instead)
    #       - You are testing pure functions with no external side effects
    #       - You are modifying global state that should instead be refactored
    #
    #     Monkeypatch is temporary:
    #       All changes revert automatically after the test finishes.

    # -> None:
    #     This return annotation means the function is expected to return
    #     nothing. In pytest, test functions typically return None implicitly.
    #     The annotation is optional but can make intent clearer in typed code.
    #
    #     It does NOT:
    #       - Affect pytest's behavior
    #       - Change how the test is executed
    #       - Prevent you from raising exceptions inside the test
    #
    #     It simply documents that the function does not produce a return value.

    # This test currently does nothing. Add assertions or monkeypatch usage
    # here to validate behavior.
    pass
```

## pytest

`pytest tests --cov -n 12 --cov-report=term-missing`

`coverage run -m pytest`

`poetry run pytest`

### Using ABC in lieu of monkeypatching
```
# csv_to_sqlite_abc.py

"""
BLOCK COMMENT: HOW ABC REPLACES PARTS OF PYTEST

This module uses an Abstract Base Class (ABC) to introduce explicit seams
for testability. The ABC does NOT replace pytest itself; pytest still runs
the tests. What the ABC replaces are pytest mechanisms that normally
compensate for tightly coupled code.

Exact substitution mapping:

1. pytest monkeypatch  →  ABC subclass override
2. pytest DI fixtures  →  ABC injection boundary
3. pytest mock.patch for I/O  →  ABC method override
4. pytest plugin-style indirection  →  ABC abstract methods

Summary:
pytest monkeypatch                → replaced by ABC subclass overrides
pytest DI fixtures                → replaced by ABC injection boundary
pytest mock.patch for I/O         → replaced by ABC method overrides
pytest plugin-style indirection   → replaced by ABC abstract methods
"""

"""
BLOCK COMMENT: HOW ABC REMOVES THE NEED FOR DEPENDENCY INJECTION

Traditional dependency injection (DI) frameworks or patterns are used when
functions or classes have hard-coded dependencies that must be replaced in
tests. DI introduces factories, providers, containers, or constructor
injection to supply alternate implementations.

Using an ABC eliminates the need for DI entirely because:

1. The ABC *is* the dependency boundary.
   - Instead of injecting dependencies, tests subclass the ABC and override
     only the methods they need. No container, no wiring, no factories.

2. Each abstract method is a natural injection point.
   - DI frameworks create injection points artificially.
   - ABCs provide them structurally and natively.

3. No constructor injection is required.
   - DI would normally require passing fake DB connections, fake CSV readers,
     or fake type inference logic into the constructor.
   - With an ABC, tests override the method that uses the dependency instead
     of injecting the dependency itself.

4. No service locator or container is needed.
   - DI containers resolve dependencies at runtime.
   - ABC subclassing resolves dependencies at definition time.

5. The concrete implementation becomes optional.
   - DI tries to decouple code from concrete implementations.
   - ABCs enforce decoupling by design: the concrete class is never required
     for testing.

Summary:
DI container → unnecessary
DI constructor injection → unnecessary
DI provider/factory → unnecessary
DI service locator → unnecessary
ABC subclass override → sufficient for all test seams
"""

import sqlite3
import pandas as pd
from pathlib import Path
from abc import ABC, abstractmethod


class CSVToSQLiteBase(ABC):
    """
    Abstract base class defining the contract for CSV→SQLite loaders.

    TESTABILITY BENEFITS:
    - Tests can substitute a fake or stub implementation without touching real I/O.
    - Each abstract method becomes a seam where mocks can be injected.
    - Enforces consistent behavior across multiple loader implementations.
    """

    @abstractmethod
    def infer_sqlite_type(self, series: pd.Series) -> str:
        """
        TESTABILITY:
        - Allows unit tests to override type inference logic independently.
        - Makes type inference testable without requiring a database.
        """
        pass

    @abstractmethod
    def create_table_from_dataframe(self, df: pd.DataFrame, table_name: str, conn: sqlite3.Connection):
        """
        TESTABILITY:
        - Enables mocking the DB connection to verify generated DDL.
        - Prevents tests from needing a real SQLite file.
        """
        pass

    @abstractmethod
    def import_csv_to_sqlite(self, csv_path: str, sqlite_path: str, table_name: str):
        """
        TESTABILITY:
        - Allows end‑to‑end behavior to be tested with in‑memory SQLite or mocks.
        - Lets tests override CSV reading or DB writing independently.
        """
        pass


class CSVToSQLite(CSVToSQLiteBase):

    def infer_sqlite_type(self, series: pd.Series) -> str:
        if pd.api.types.is_integer_dtype(series):
            return "INTEGER"
        if pd.api.types.is_float_dtype(series):
            return "REAL"
        if pd.api.types.is_bool_dtype(series):
            return "INTEGER"
        return "TEXT"

    def create_table_from_dataframe(self, df: pd.DataFrame, table_name: str, conn: sqlite3.Connection):
        columns = []
        for col in df.columns:
            col_type = self.infer_sqlite_type(df[col])
            columns.append(f'"{col}" {col_type}')

        ddl = (
            f'CREATE TABLE IF NOT EXISTS "{table_name}" (\n"
            + "    " + ",\n    ".join(columns)
            + "\n);"
        )

        cur = conn.cursor()
        cur.execute(ddl)
        conn.commit()

    def import_csv_to_sqlite(self, csv_path: str, sqlite_path: str, table_name: str):
        csv_path = Path(csv_path)
        sqlite_path = Path(sqlite_path)

        df = pd.read_csv(csv_path)
        conn = sqlite3.connect(sqlite_path)

        self.create_table_from_dataframe(df, table_name, conn)
        df.to_sql(table_name, conn, if_exists="append", index=False)

        conn.close()


if __name__ == "__main__":
    loader = CSVToSQLite()
    loader.import_csv_to_sqlite(
        csv_path="input.csv",
        sqlite_path="output.db",
        table_name="my_table"
    )
```

### Pattern Matching in lieu of injector binding
```
"""
BLOCK COMMENT: HOW PYTHON 3.10 PATTERN MATCHING FURTHER DECOUPLES CODE
FROM THE INJECTOR MODULE

Python 3.10 structural pattern matching (`match` / `case`) provides a
compile‑time, language‑level dispatch mechanism. This eliminates the need
for Injector-based runtime dispatch, factories, or provider lookups.

Injector-based dispatch:
- Requires binding keys, providers, modules, and runtime resolution.
- Couples code to the Injector container and its configuration.
- Introduces failure modes: missing bindings, incorrect scopes, provider drift.

Pattern matching-based dispatch:
- Uses pure Python syntax; no container, no bindings, no providers.
- Dispatch is explicit, local, and statically visible.
- No runtime lookup, no DI graph, no external configuration.

Example conceptual comparison:

    # Injector-style (runtime, container-coupled)
    handler = injector.get(HandlerInterface)
    handler.handle(event)

    # Pattern matching (compile-time, container-free)
    match event:
        case {"type": "create", "payload": p}:
            handle_create(p)
        case {"type": "update", "payload": p}:
            handle_update(p)
        case _:
            handle_default(event)

Benefits of pattern matching for decoupling:

1. Removes dependency on Injector’s runtime graph.
   - No need for injector.get(), no provider lookup, no module wiring.

2. Eliminates DI configuration drift.
   - Pattern matching is local and explicit; DI bindings are global and fragile.

3. Reduces brittleness in both tests and runtime code.
   - Tests do not need Injector containers, fake providers, or DI scaffolding.
   - Runtime code does not depend on external wiring or binding order.

4. Makes control flow visible and deterministic.
   - Injector hides dispatch behind configuration.
   - Pattern matching exposes dispatch directly in the code.

5. Replaces polymorphic DI with structural dispatch.
   - Instead of injecting different handler classes, pattern matching selects
     behavior based on data shape, not DI configuration.

6. Enables pure-ABC design without DI.
   - ABC defines the behavioral contract.
   - Pattern matching defines the dispatch logic.
   - No Injector module required anywhere.

Summary:
Injector-based dispatch → runtime, container-coupled, brittle
Pattern matching dispatch → compile-time, container-free, explicit
ABC + pattern matching → maximum decoupling, minimum configuration
"""
```

### GUI Based Development

```
+--------------------------------------------------------------------------------+
|                           STATIC-ONLY PYTHON WORKFLOW                          |
|                     (No interpreter, GitHub GUI + Actions)                     |
+--------------------------------------------------------------------------------+

                          +------------------------------+
                          |   GitHub Web Editor (GUI)    |
                          |------------------------------|
                          |  - Edit Python files         |
                          |  - Commit changes            |
                          |  - No local environment      |
                          +---------------+--------------+
                                          |
                                          v
+--------------------------------------------------------------------------------+
|                             STATIC PYTHON CODEBASE                             |
|--------------------------------------------------------------------------------|
|  Classes are purely declarative:                                               |
|                                                                                |
|      class User:                                                               |
|          id: int                                                               |
|          name: str                                                             |
|          email: str                                                            |
|                                                                                |
|  - No __init__                                                                 |
|  - No methods                                                                  |
|  - No runtime logic                                                            |
|  - Only PEP 526 annotations                                                     |
|                                                                                |
|  Purpose: act as a static schema / DSL                                         |
+--------------------------------------------------------------------------------+
                                          |
                                          v
+--------------------------------------------------------------------------------+
|                             STATIC ANALYSIS TOOLS                              |
|--------------------------------------------------------------------------------|
|  Tools that parse AST only (no execution):                                     |
|                                                                                |
|      - black     (formatting)                                                  |
|      - ruff      (linting)                                                     |
|      - pylint    (static analysis)                                             |
|      - mypy      (type checking)                                               |
|      - pyright   (type checking)                                               |
|      - flake8    (linting)                                                     |
|                                                                                |
|  These tools validate:                                                         |
|      - structure                                                               |
|      - types                                                                    |
|      - style                                                                    |
|      - unused names                                                             |
|      - naming conventions                                                       |
|                                                                                |
|  None of them require running Python.                                          |
+--------------------------------------------------------------------------------+
                                          |
                                          v
+--------------------------------------------------------------------------------+
|                               GITHUB ACTIONS CI                                |
|--------------------------------------------------------------------------------|
|  Acts as the “interpreter” for the project:                                    |
|                                                                                |
|      +--------------------------------------+                                  |
|      |  On push / PR:                       |                                  |
|      |--------------------------------------|                                  |
|      |  - Checkout code                     |                                  |
|      |  - Install static tools              |                                  |
|      |  - Run black --check                 |                                  |
|      |  - Run ruff                          |                                  |
|      |  - Run pylint                        |                                  |
|      |  - Run mypy                          |                                  |
|      |  - Run pyright                       |                                  |
|      +--------------------------------------+                                  |
|                                                                                |
|  Output = feedback loop for development.                                       |
+--------------------------------------------------------------------------------+
                                          |
                                          v
+--------------------------------------------------------------------------------+
|                           OPTIONAL: CODE GENERATION                             |
|--------------------------------------------------------------------------------|
|  Static classes can be used to generate:                                       |
|      - SQL schemas                                                             |
|      - JSON schemas                                                            |
|      - OpenAPI docs                                                            |
|      - ORM models                                                              |
|      - Client SDKs                                                             |
|                                                                                |
|  Still no interpreter required.                                                |
+--------------------------------------------------------------------------------+
                                          |
                                          v
+--------------------------------------------------------------------------------+
|                           COMPLETE STATIC DEVELOPMENT                           |
|--------------------------------------------------------------------------------|
|  - No local Python installation                                                |
|  - No runtime execution                                                        |
|  - All edits in GitHub GUI                                                     |
|  - All validation via GitHub Actions                                           |
|  - Python used purely as a declarative DSL                                     |
+--------------------------------------------------------------------------------+
```

## IntegreSQL Integration
```
"""
run_integresql.py — a Python modulino that runs the IntegreSQL container.

Non‑Python steps (literate programming):

1. IntegreSQL requires the templates directory to be mounted at /templates.
   Docker does NOT infer this from env vars, so we must explicitly mount it:

       docker run \
         --name integresql \
         -p 5000:5000 \
         -v $INTEGRESQL_TEMPLATES:/templates \
         ghcr.io/allaboutapps/integresql:latest

2. The environment variable INTEGRESQL_TEMPLATES must point to a host directory
   containing template subdirectories. Example:

       export INTEGRESQL_TEMPLATES=/var/lib/integresql/templates

3. This modulino simply shells out to Docker with the correct arguments.
"""

import os
import subprocess
import sys


def run():
    """Run the IntegreSQL Docker container using the correct flags."""
    templates = os.environ.get("INTEGRESQL_TEMPLATES")
    if not templates:
        raise RuntimeError(
            "INTEGRESQL_TEMPLATES is not set. "
            "Export it before running this modulino."
        )

    cmd = [
        "docker", "run",
        "--name", "integresql",
        "-p", "5000:5000",
        "-v", f"{templates}:/templates",
        "ghcr.io/allaboutapps/integresql:latest",
    ]

    print("Running:", " ".join(cmd))
    subprocess.check_call(cmd)


if __name__ == "__main__":
    sys.exit(run())
```