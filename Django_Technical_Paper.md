# Django Technical Review Paper

## Core Concepts, Security, ORM, Database Transactions, and Application Architecture

**Target audience:** Beginner to intermediate Django developers\
**Documentation baseline:** Django 6.1\
**Purpose:** A structured technical paper for revision, interviews, code
reviews, and practical development.

> **Version note:** Examples use modern Django conventions. Check the
> documentation for the exact Django version installed in your project
> before applying version-sensitive settings or APIs.

------------------------------------------------------------------------



# 1. Django at a Glance

Django is a high-level Python web framework used to build web
applications. It provides ready-made components for common
web-development requirements, including URL routing, database access,
authentication, sessions, forms, an admin interface, security
protections, and testing utilities.

Django follows the **Model--Template--View (MTV)** architectural
pattern:

-   **Model:** Defines the data structure and database interactions.
-   **Template:** Defines how information is presented, usually as HTML.
-   **View:** Receives a request, executes application logic, and
    returns a response.

A simplified request flow is:

``` text
Browser / API Client
        |
        | HTTP request
        v
   Django Server
        |
    Middleware
        |
     urls.py
        |
       View
      /    \
  Model   Template
    |        |
 Database   HTML
      \     /
      HTTP response
           |
        Browser
```

Django is often described as having a "batteries-included" philosophy
because many common web features are included rather than requiring
separate packages.

## 1.1 Project vs application

-   A **project** is the complete Django website or service
    configuration.
-   An **application** is a module that performs a particular function,
    such as polls, users, payments, or analytics.
-   A project can contain multiple applications.
-   An application can be reusable across projects if designed
    appropriately.

Example:

``` text
django_project/
├── manage.py
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── polls/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   ├── apps.py
│   ├── tests.py
│   └── migrations/
└── requirements.txt
```

------------------------------------------------------------------------

# 2. Project Structure and Request Lifecycle

Important files:

  File            Responsibility
  --------------- ---------------------------------------------
  `manage.py`     Command-line utility for the Django project
  `settings.py`   Project configuration
  `urls.py`       Maps URL patterns to views
  `models.py`     Defines database models
  `views.py`      Contains request-handling logic
  `admin.py`      Registers models with Django admin
  `apps.py`       Application configuration
  `tests.py`      Contains automated tests
  `wsgi.py`       WSGI application entry point
  `asgi.py`       ASGI application entry point
  `migrations/`   Database schema change history

## 2.1 What happens when a request reaches Django?

1.  A browser sends an HTTP request.
2.  The web server passes the request to Django through WSGI or ASGI.
3.  Django runs request middleware.
4.  Django's URL resolver matches the requested path.
5.  The matching view executes.
6.  The view may validate input, call business logic, and query the
    database through models/ORM.
7.  The view returns an HTTP response, often rendered using a template
    or serialized as JSON.
8.  Response middleware processes the response.
9.  The response is sent to the client.

**Important distinction:** URL routing does not normally execute
business logic. It selects the view responsible for handling the
request.

------------------------------------------------------------------------

# 3. The Settings File

`settings.py` is the central configuration module of a Django project.
It tells Django how the project should behave.

Common settings include:

  -----------------------------------------------------------------------
  Setting                             Purpose
  ----------------------------------- -----------------------------------
  `SECRET_KEY`                        Cryptographic signing key used by
                                      Django

  `DEBUG`                             Enables detailed debugging behavior

  `ALLOWED_HOSTS`                     Hosts/domains allowed to serve the
                                      application

  `INSTALLED_APPS`                    Applications enabled in the project

  `MIDDLEWARE`                        Middleware components enabled in
                                      the request/response pipeline

  `ROOT_URLCONF`                      Root URL configuration module

  `TEMPLATES`                         Template engine configuration

  `DATABASES`                         Database connection configuration

  `AUTH_PASSWORD_VALIDATORS`          Password validation rules

  `LANGUAGE_CODE`                     Default language

  `TIME_ZONE`                         Default time zone

  `USE_TZ`                            Enables timezone-aware date/time
                                      handling

  `STATIC_URL`                        URL prefix for static files

  `STATIC_ROOT`                       Destination for collected static
                                      files

  `MEDIA_URL`                         URL prefix for user-uploaded media

  `MEDIA_ROOT`                        Filesystem location for uploaded
                                      media

  `DEFAULT_AUTO_FIELD`                Default primary-key field type
  -----------------------------------------------------------------------

## 3.1 `DEBUG`

During local development:

``` python
DEBUG = True
```

For production:

``` python
DEBUG = False
```

When `DEBUG=True`, Django may display detailed error pages containing
implementation details. These pages must not be exposed publicly.

## 3.2 `ALLOWED_HOSTS`

This setting is a list of host/domain names that Django may serve.

``` python
ALLOWED_HOSTS = [
    "example.com",
    "www.example.com",
]
```

It is not a list of URLs: do not include `https://` or URL paths.

## 3.3 `DATABASES`

Example using SQLite:

``` python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}
```

Django also supports database backends such as PostgreSQL, MySQL, and
Oracle, subject to version and backend requirements.

## 3.4 `STATIC_ROOT` vs `STATICFILES_DIRS`

-   `STATICFILES_DIRS` identifies additional directories where Django
    looks for static assets during development.
-   `STATIC_ROOT` is the destination directory used by `collectstatic`
    to gather static files for deployment.
-   `STATIC_URL` is the URL prefix used to reference static files.

Do not confuse static files (CSS, JavaScript, logos) with media files
uploaded by users.

------------------------------------------------------------------------

# 4. Secret Key and Environment Configuration

## 4.1 What is `SECRET_KEY`?

`SECRET_KEY` is a secret cryptographic value used by Django for
signing-related operations. It contributes to security features such as
signed cookies, password-reset tokens, and other cryptographic signing
mechanisms.

It is **not** a database password, an encryption key for every database
field, or a user password.

Example of the setting's shape:

``` python
SECRET_KEY = "a-long-random-secret-value"
```

The value generated for a real project must be random, long, private,
and unique to that deployment.

## 4.2 Why must it remain secret?

If an attacker obtains the production secret key, they may be able to
forge data that relies on Django's signing mechanism. The impact depends
on which signed features the application uses.

Never: - Commit a production secret key to Git. - Paste it into public
issue trackers. - Put it in frontend JavaScript. - Reuse the same key
across unrelated production applications.

## 4.3 Use environment variables

A common pattern is:

``` python
import os

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
DEBUG = os.environ.get("DJANGO_DEBUG", "False") == "True"
```

Set the environment variable outside the source code. A `.env` file can
be used locally with an appropriate environment-variable package, but it
should not be committed if it contains secrets.

For key rotation, Django supports `SECRET_KEY_FALLBACKS` in supported
versions. Keep old keys only as long as required for validation of
previously signed data, then remove them according to a planned rotation
process.

------------------------------------------------------------------------

# 5. Installed Django Applications

`INSTALLED_APPS` is a list of applications that Django loads into the
project.

A typical new project includes these built-in applications:

``` python
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
]
```

  -----------------------------------------------------------------------
  Application                         Purpose
  ----------------------------------- -----------------------------------
  `django.contrib.admin`              Automatically generated
                                      administrative interface

  `django.contrib.auth`               Users, groups, authentication, and
                                      permissions

  `django.contrib.contenttypes`       Tracks installed models and their
                                      content types

  `django.contrib.sessions`           Stores session data between
                                      requests

  `django.contrib.messages`           One-time notifications between
                                      requests

  `django.contrib.staticfiles`        Finds and manages static assets
  -----------------------------------------------------------------------

There are more Django-contributed applications and third-party
applications. Examples include:

-   `django.contrib.sites` --- multi-site support.
-   `django.contrib.humanize` --- human-friendly template filters.
-   `django.contrib.postgres` --- PostgreSQL-specific features.
-   Django REST Framework --- third-party toolkit for building APIs.
-   Application packages installed using `pip`.

To use an application, install its package if necessary and add its
application configuration or package path to `INSTALLED_APPS`.

**Remember:** `INSTALLED_APPS` and `MIDDLEWARE` are different. An
application provides functionality and models; middleware participates
in request/response processing.

------------------------------------------------------------------------

# 6. Middleware

## 6.1 What is middleware?

Middleware is a component that runs during Django's request/response
processing. It can inspect or modify a request before the view runs and
inspect or modify a response before it reaches the client.

Middleware can also return a response early, preventing the view from
running.

Think of middleware as layers around a view:

``` text
Request
  |
  v
Middleware A
  |
Middleware B
  |
Middleware C
  |
  v
View
  |
  v
Response
  |
Middleware C
  |
Middleware B
  |
Middleware A
  |
  v
Client
```

During the request phase, middleware is entered in the order listed in
`MIDDLEWARE`. During the response phase, it is unwound in reverse order.

## 6.2 Common built-in middleware

A common default configuration contains:

``` python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]
```

  -----------------------------------------------------------------------
  Middleware                          Responsibility
  ----------------------------------- -----------------------------------
  `SecurityMiddleware`                Adds security-related protections
                                      and headers; supports HTTPS-related
                                      settings

  `SessionMiddleware`                 Enables access to session data
                                      through `request.session`

  `CommonMiddleware`                  Provides common conveniences such
                                      as URL normalization and configured
                                      host handling

  `CsrfViewMiddleware`                Provides CSRF protection for unsafe
                                      requests

  `AuthenticationMiddleware`          Associates the current user with
                                      the request as `request.user`

  `MessageMiddleware`                 Enables the messages framework

  `XFrameOptionsMiddleware`           Adds the `X-Frame-Options` response
                                      header to help prevent clickjacking
  -----------------------------------------------------------------------

Other middleware available in Django or commonly used in projects
includes:

-   `GZipMiddleware` --- compresses eligible responses.
-   `ConditionalGetMiddleware` --- supports conditional GET handling.
-   `LocaleMiddleware` --- activates language selection based on request
    information.
-   `CacheMiddleware` --- provides site-wide caching behavior when
    configured.
-   `RemoteUserMiddleware` --- supports authentication delegated to a
    web server.
-   Custom middleware --- application-specific request/response
    behavior.

Not every middleware is enabled by default. Middleware order matters.
For example, `AuthenticationMiddleware` depends on session support and
must be placed after `SessionMiddleware`.

## 6.3 A simple custom middleware

``` python
class RequestTimingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        # Code before the view
        response = self.get_response(request)
        # Code after the view
        return response
```

Register it using its dotted Python path in `MIDDLEWARE`.

------------------------------------------------------------------------

# 7. Django Security

Security is not a single setting. It is a combination of safe framework
configuration, secure application code, infrastructure, and operational
practices.

Django provides useful protections, but developers must use them
correctly.

## 7.1 CSRF --- Cross-Site Request Forgery

**Problem:** A malicious website may try to make a user's browser send
an unwanted request to another website where the user is already
authenticated.

For example, a user is logged into a banking site. They visit a
malicious page in another tab. That page attempts to submit an unwanted
transfer request using the user's browser.

**Django protection:** - Enable `CsrfViewMiddleware`. - Include
`{% csrf_token %}` in internal POST forms. - Send the CSRF token
correctly for AJAX/fetch requests. - Do not casually exempt sensitive
views from CSRF protection.

HTML form:

``` html
<form method="post">
    {% csrf_token %}
    <input type="text" name="title">
    <button type="submit">Save</button>
</form>
```

For JavaScript requests, obtain the token using Django's documented CSRF
approach and send it in the `X-CSRFToken` header.

CSRF protection is not a replacement for authentication or
authorization. It protects against a different threat.

## 7.2 XSS --- Cross-Site Scripting

**Problem:** An attacker causes a website to execute malicious
JavaScript in another user's browser, usually by injecting untrusted
content into a page.

Common categories: - **Stored XSS:** Malicious content is saved (for
example, in a database) and shown to other users. - **Reflected XSS:**
Malicious input is immediately reflected in a response. - **DOM-based
XSS:** Client-side JavaScript handles untrusted data in an unsafe way.

**Django protection and safe practices:** - Django templates escape
variable output by default in normal HTML contexts. - Avoid using
`|safe` on untrusted input. - Avoid marking user-controlled content as
safe. - Validate input, but remember that validation alone does not
replace output encoding. - In JavaScript, avoid inserting untrusted
values through unsafe HTML APIs such as `innerHTML`; prefer safe text
APIs such as `textContent`. - Use a Content Security Policy (CSP) as an
additional defense where appropriate.

Example:

``` django
<p>{{ comment.body }}</p>
```

The template engine normally escapes special HTML characters in this
variable.

Do not assume that HTML escaping is automatically correct for every
context, such as JavaScript, CSS, or URL contexts. Use
context-appropriate safe APIs.

## 7.3 Clickjacking

**Problem:** An attacker embeds a legitimate website inside a hidden or
disguised frame and tricks a user into clicking something on that
website without realizing it.

**Django protection:** - Enable `XFrameOptionsMiddleware`. - Use the
appropriate `X_FRAME_OPTIONS` policy, commonly `DENY` or `SAMEORIGIN`. -
If the application must be embedded by trusted external sites, define a
deliberate framing policy rather than disabling protection broadly.

Example:

``` python
X_FRAME_OPTIONS = "DENY"
```

Modern applications may also use Content Security Policy's
`frame-ancestors` directive for more flexible framing control.

## 7.4 Other important security risks

  -----------------------------------------------------------------------
  Risk                    What can go wrong       Practical defense
  ----------------------- ----------------------- -----------------------
  SQL injection           Untrusted input changes Use ORM
                          the meaning of a SQL    parameterization; avoid
                          query                   building SQL by string
                                                  concatenation

  Insecure password       Passwords are exposed   Use Django's
  storage                 if stored as plain text password-hashing APIs;
                          or weak hashes          never store raw
                                                  passwords

  Session hijacking       An attacker obtains a   HTTPS, secure cookie
                          valid session           settings, session
                          identifier              expiry, and careful
                                                  session handling

  Man-in-the-middle       Network traffic is      HTTPS/TLS; configure
  attacks                 intercepted or modified secure redirects and
                                                  HSTS carefully

  Host header attacks     Untrusted host          Configure
                          information influences  `ALLOWED_HOSTS`;
                          application behavior    validate proxy
                                                  configuration

  Unsafe file uploads     Uploaded files contain  Restrict size/type,
                          malicious content or    validate content,
                          are served unsafely     isolate storage, and
                                                  serve carefully

  Open redirects          Users are redirected to Validate redirect
                          attacker-controlled     destinations
                          websites                

  Broken access control / Users access records    Enforce object-level
  IDOR                    belonging to other      authorization in every
                          users by changing an    relevant view/API
                          identifier              

  Clickjacking            Users are tricked into  Frame protections such
                          interacting with an     as X-Frame-Options/CSP
                          embedded page           

  XSS                     Untrusted data executes Context-aware output
                          as script in a browser  escaping and safe DOM
                                                  APIs

  CSRF                    A browser sends an      CSRF tokens and correct
                          unwanted authenticated  cookie/origin
                          request                 configuration
  -----------------------------------------------------------------------

## 7.5 Production security settings to understand

Important settings include:

-   `DEBUG = False`
-   Correct `ALLOWED_HOSTS`
-   `CSRF_COOKIE_SECURE = True` when served over HTTPS
-   `SESSION_COOKIE_SECURE = True` when served over HTTPS
-   `SECURE_SSL_REDIRECT = True` when HTTPS redirection is correctly
    handled by the deployment
-   `SECURE_HSTS_SECONDS` and related HSTS settings, enabled only after
    HTTPS is correctly configured
-   `SECURE_CONTENT_TYPE_NOSNIFF = True`
-   `SECURE_REFERRER_POLICY`
-   `X_FRAME_OPTIONS`
-   Secure proxy/SSL header configuration when operating behind a
    trusted reverse proxy

Do not copy production security settings blindly into local development.
HSTS can have long-lived effects in browsers, so understand the
consequences before enabling it for a domain.

Run Django's deployment checks:

``` bash
python manage.py check --deploy
```

This is a useful checklist, not a complete security audit.

------------------------------------------------------------------------

# 8. WSGI and ASGI

## 8.1 What is WSGI?

**WSGI** stands for **Web Server Gateway Interface**. It is a Python
standard interface between a web server and a Python web application.

It allows compatible web servers and Python frameworks to communicate
using a common contract.

In Django, `wsgi.py` exposes the WSGI application:

``` python
application = get_wsgi_application()
```

A WSGI server (for example, Gunicorn or uWSGI) can load this application
and serve requests.

WSGI is traditionally synchronous in its request-handling model.

## 8.2 What is ASGI?

**ASGI** stands for **Asynchronous Server Gateway Interface**. It is a
newer interface designed to support asynchronous Python applications and
protocols beyond ordinary HTTP, including WebSockets.

Django exposes an ASGI application through `asgi.py`:

``` python
application = get_asgi_application()
```

## 8.3 WSGI vs ASGI

  -----------------------------------------------------------------------
  WSGI                                ASGI
  ----------------------------------- -----------------------------------
  Traditional Python web application  Newer asynchronous
  interface                           server/application interface

  Primarily synchronous request       Supports asynchronous request
  handling                            handling

  HTTP-focused                        Supports HTTP, WebSockets, and
                                      other protocols through the ASGI
                                      ecosystem

  Commonly used with synchronous      Useful for async views and
  Django deployments                  long-lived connections
  -----------------------------------------------------------------------

ASGI does not automatically make every part of a Django project
asynchronous. The database driver, middleware, views, and other
dependencies must be considered.

------------------------------------------------------------------------

# 9. Models and Database Design

A Django model is a Python class that represents data stored in a
database. In most cases, each model maps to a database table, and each
model field maps to a database column.

Example:

``` python
from django.db import models

class Team(models.Model):
    name = models.CharField(max_length=100, unique=True)
    city = models.CharField(max_length=100)

    def __str__(self):
        return self.name
```

This model describes a `Team` table with fields for `name` and `city`.

## 9.1 Primary key

A primary key uniquely identifies each row in a database table.

Django automatically creates a primary key if you do not define one. The
default field type is controlled by `DEFAULT_AUTO_FIELD`.

``` python
id = models.BigAutoField(primary_key=True)
```

You usually do not need to write this field manually.

## 9.2 Relationships

### One-to-one

One record is associated with at most one record in another table.

``` python
class Profile(models.Model):
    user = models.OneToOneField(
        "auth.User",
        on_delete=models.CASCADE,
    )
```

### Many-to-one using `ForeignKey`

Many records can point to one parent record.

``` python
class Player(models.Model):
    team = models.ForeignKey(
        Team,
        on_delete=models.CASCADE,
        related_name="players",
    )
    name = models.CharField(max_length=100)
```

Many players can belong to one team.

### Many-to-many

Many records on one side can be associated with many records on the
other side.

``` python
class Student(models.Model):
    name = models.CharField(max_length=100)
    courses = models.ManyToManyField("Course")
```

Django creates an intermediate join table by default. Use an explicit
intermediary model when the relationship itself needs extra data.

## 9.3 What does `on_delete=models.CASCADE` mean?

`on_delete` defines what Django's deletion collector should do to
related objects when the referenced object is deleted.

With `CASCADE`, deleting the referenced parent causes related objects to
be deleted as part of the cascading deletion behavior.

Example:

``` python
class Player(models.Model):
    team = models.ForeignKey(
        Team,
        on_delete=models.CASCADE,
    )
```

If a team is deleted, its related player records are also deleted
through Django's cascade handling.

Other common options:

  -----------------------------------------------------------------------
  Option                              Behavior
  ----------------------------------- -----------------------------------
  `CASCADE`                           Delete related objects

  `PROTECT`                           Prevent deletion when protected
                                      related objects exist

  `RESTRICT`                          Restrict deletion when related
                                      objects exist, subject to Django's
                                      cascade-collector rules

  `SET_NULL`                          Set the foreign key to `NULL`;
                                      field must allow `null=True`

  `SET_DEFAULT`                       Set the foreign key to its default
                                      value

  `SET(value)`                        Set the foreign key to a specified
                                      value or callable result

  `DO_NOTHING`                        Take no action at the Django level;
                                      database constraints may still
                                      reject deletion
  -----------------------------------------------------------------------

**Important:** `on_delete` is not simply a synonym for choosing a SQL
`ON DELETE` clause. Understand Django's deletion behavior and the
database constraints involved.

------------------------------------------------------------------------

# 10. Fields and Validators

## 10.1 Common model fields

  Field                    Use
  ------------------------ --------------------------------------------------
  `CharField`              Short strings; requires `max_length`
  `TextField`              Longer text
  `IntegerField`           Integer values
  `BigIntegerField`        Large integer values
  `PositiveIntegerField`   Positive integer values
  `FloatField`             Floating-point numbers
  `DecimalField`           Fixed-precision decimal values, useful for money
  `BooleanField`           True/false values
  `DateField`              Calendar date
  `DateTimeField`          Date and time
  `TimeField`              Time
  `EmailField`             Email-shaped text with email validation
  `URLField`               URL-shaped text with URL validation
  `SlugField`              URL-friendly identifier
  `UUIDField`              UUID values
  `FileField`              Uploaded file reference
  `ImageField`             Uploaded image reference
  `JSONField`              JSON-compatible data
  `ForeignKey`             Many-to-one relationship
  `OneToOneField`          One-to-one relationship
  `ManyToManyField`        Many-to-many relationship

## 10.2 Important field options

  Option               Meaning
  -------------------- ------------------------------------------------------
  `null=True`          Database column may store SQL NULL
  `blank=True`         Field may be empty during form/model validation
  `default=...`        Default value when one is not supplied
  `unique=True`        Enforces uniqueness
  `primary_key=True`   Makes field the primary key
  `db_index=True`      Requests a database index
  `choices=...`        Restricts expected choices in forms/model validation
  `related_name=...`   Names the reverse relationship accessor
  `verbose_name=...`   Human-readable field label
  `help_text=...`      Additional explanatory text

### `null` vs `blank`

-   `null` concerns database storage.
-   `blank` concerns validation.

For example, a text field with `blank=True` can be left empty in a form.
For ordinary string fields, Django conventionally uses an empty string
rather than SQL NULL to represent no data. Avoid setting both without a
specific reason.

## 10.3 Validators

Validators are functions or callable objects that check whether a value
meets a rule. They raise `ValidationError` when the value is invalid.

Common validators include:

-   `MinValueValidator`
-   `MaxValueValidator`
-   `MinLengthValidator`
-   `MaxLengthValidator`
-   `RegexValidator`
-   `EmailValidator`
-   `URLValidator`
-   `validate_slug`
-   `validate_email`
-   `FileExtensionValidator`

Example:

``` python
from django.core.validators import MinValueValidator, MaxValueValidator
from django.db import models

class Player(models.Model):
    age = models.IntegerField(
        validators=[
            MinValueValidator(16),
            MaxValueValidator(60),
        ]
    )
```

**Important validation distinction:** - Validators are generally run by
Django validation workflows, such as `full_clean()` and ModelForms. -
Calling `save()` on a model instance does not automatically call
`full_clean()`. - Database constraints such as `unique=True`,
`CheckConstraint`, and `UniqueConstraint` provide database-level
integrity enforcement for supported databases.

For important business rules, decide whether validation belongs in the
form/API layer, model validation, database constraints, or more than one
layer.

------------------------------------------------------------------------

# 11. Python Modules, Classes, and Objects

These are Python concepts that are important when reading Django
projects.

## 11.1 What is a Python module?

A module is a Python file that can contain variables, functions,
classes, and executable statements.

Example file: `models.py`

``` python
class Team:
    pass

def get_team_count():
    return 10
```

Here, `models.py` is a module.

Importing it:

``` python
import models
```

## 11.2 What is a Python class?

A class is a blueprint for creating objects. It defines attributes and
behavior.

``` python
class Team:
    def __init__(self, name):
        self.name = name

    def display(self):
        return self.name
```

## 11.3 What is an object?

An object is an instance of a class.

``` python
team = Team("Mumbai")
```

-   `models.py` is a module.
-   `Team` is a class.
-   `team` is an object (an instance of `Team`).

In Django, a model such as `Team` is a Python class. `Team.objects` is
its model manager, and `Team.objects.get(...)` returns a model instance
when a matching row exists.

------------------------------------------------------------------------

# 12. Django ORM

ORM stands for **Object-Relational Mapper**.

Django ORM allows developers to interact with relational database
records using Python objects and QuerySets instead of writing SQL for
every operation.

Example SQL:

``` sql
SELECT * FROM team;
```

Equivalent Django ORM:

``` python
Team.objects.all()
```

The ORM translates supported QuerySet operations into database queries.

## 12.1 Model manager

A manager is the interface through which database queries are performed.
Django provides a default manager named `objects`, unless the model
defines a different manager configuration.

``` python
Team.objects.all()
```

## 12.2 QuerySet

A QuerySet represents a collection of database results.

Common methods:

  -----------------------------------------------------------------------
  Method                              Purpose
  ----------------------------------- -----------------------------------
  `all()`                             Return all matching records

  `filter()`                          Return records matching conditions

  `exclude()`                         Exclude records matching conditions

  `get()`                             Return exactly one matching object;
                                      raises exceptions otherwise

  `create()`                          Create and save an object

  `get_or_create()`                   Get an object or create it

  `update_or_create()`                Update an object or create it

  `order_by()`                        Sort results

  `values()`                          Return dictionaries of selected
                                      field values

  `values_list()`                     Return tuples or flat values

  `count()`                           Count matching rows

  `exists()`                          Check whether any matching row
                                      exists

  `first()` / `last()`                Get first/last result

  `distinct()`                        Remove duplicate result rows

  `delete()`                          Delete matching records

  `update()`                          Update matching records in bulk
  -----------------------------------------------------------------------

## 12.3 `get()` vs `filter()`

``` python
Team.objects.get(name="Mumbai")
```

-   Returns one object.
-   Raises `Team.DoesNotExist` if there is no match.
-   Raises `Team.MultipleObjectsReturned` if more than one match exists.

``` python
Team.objects.filter(city="Mumbai")
```

-   Returns a QuerySet.
-   Can return zero, one, or many objects.
-   Does not raise `DoesNotExist` simply because no rows match.

## 12.4 Field lookups

``` python
Team.objects.filter(name__exact="Mumbai")
Team.objects.filter(name__icontains="mum")
Team.objects.filter(id__gt=5)
Team.objects.filter(id__gte=5)
Team.objects.filter(id__lt=10)
Team.objects.filter(id__in=[1, 2, 3])
Team.objects.filter(name__startswith="M")
Team.objects.filter(name__endswith="s")
```

Common lookup suffixes:

-   `exact`, `iexact`
-   `contains`, `icontains`
-   `gt`, `gte`, `lt`, `lte`
-   `in`
-   `startswith`, `istartswith`
-   `endswith`, `iendswith`
-   `isnull`
-   `range`
-   `date`, `year`, `month`, `day` (where supported for relevant fields)

## 12.5 Combining conditions with `Q`

``` python
from django.db.models import Q

Team.objects.filter(
    Q(city="Mumbai") | Q(city="Chennai")
)
```

`Q` objects support complex conditions such as OR, AND, and NOT.

## 12.6 Create, update, and delete

``` python
# Create
Team.objects.create(name="Mumbai", city="Mumbai")

# Read
teams = Team.objects.all()

# Update one object
team = Team.objects.get(name="Mumbai")
team.city = "Navi Mumbai"
team.save()

# Bulk update
Team.objects.filter(name="Mumbai").update(city="Mumbai")

# Delete
Team.objects.filter(name="Mumbai").delete()
```

`QuerySet.update()` performs a bulk SQL update and does not call each
model instance's `save()` method or emit the normal per-instance save
signals.

------------------------------------------------------------------------

# 13. Using ORM in Django Shell

Django shell is an interactive Python environment with the Django
project configured.

Start it:

``` bash
python manage.py shell
```

Import a model:

``` python
from polls.models import Question, Choice
```

Examples:

``` python
# All questions
Question.objects.all()

# One question by primary key
Question.objects.get(pk=1)

# Filter questions
Question.objects.filter(question_text__icontains="django")

# Count questions
Question.objects.count()

# Check for records
Question.objects.filter(pk=1).exists()

# Sort newest first
Question.objects.order_by("-pub_date")

# Select specific fields
Question.objects.values("id", "question_text")

# Create a question
Question.objects.create(question_text="Favourite framework?")

# Update matching rows
Question.objects.filter(pk=1).update(question_text="Updated question")
```

## 13.1 Related-object queries

Suppose `Choice` has a foreign key to `Question`.

``` python
question = Question.objects.get(pk=1)

# Forward relationship
question.choice_set.all()

# Create a related object
question.choice_set.create(choice_text="Django", votes=0)
```

If a `related_name="choices"` was specified on the foreign key, use
`question.choices.all()` instead.

## 13.2 Useful shell commands

``` python
# Inspect model fields
Question._meta.get_fields()

# Inspect SQL generated by a QuerySet
qs = Question.objects.filter(pk=1)
print(qs.query)

# Inspect the database connection
from django.db import connection
print(connection.settings_dict)
```

`print(qs.query)` is useful for learning and debugging. It is not a
universal replacement for database query logging or query-plan analysis.

------------------------------------------------------------------------

# 14. Understanding the SQL Generated by ORM

The ORM is an abstraction, not magic. Understanding the SQL helps
developers debug and optimize queries.

Example:

``` python
qs = Team.objects.filter(city="Mumbai").order_by("name")
print(qs.query)
```

Conceptual SQL:

``` sql
SELECT *
FROM team
WHERE city = 'Mumbai'
ORDER BY name ASC;
```

The exact SQL varies by database backend, table naming, quoting,
selected columns, and Django version.

## 14.1 `sqlmigrate`

To see the SQL associated with a migration:

``` bash
python manage.py sqlmigrate polls 0001
```

This differs from `print(queryset.query)`: - `queryset.query` inspects a
query used to retrieve/update data. - `sqlmigrate` shows SQL for schema
operations in a migration.

## 14.2 Query execution and laziness

Many QuerySet operations are lazy. Constructing a QuerySet does not
necessarily execute a database query.

``` python
qs = Team.objects.filter(city="Mumbai")
```

The query is typically executed when the QuerySet is evaluated, for
example by: - Iterating over it. - Calling `list(qs)`. - Calling
`len(qs)`. - Calling `bool(qs)`. - Accessing a result through indexing
in ways that require database access.

`count()` and `exists()` can issue specialized queries rather than
fetching every object.

------------------------------------------------------------------------

# 15. Aggregation and Annotation

Both aggregation and annotation use database expressions, often with
functions such as `Count`, `Sum`, `Avg`, `Min`, and `Max`.

## 15.1 What is aggregation?

Aggregation calculates a summary value across a set of records and
returns a result dictionary.

Example: total number of teams.

``` python
from django.db.models import Count

Team.objects.aggregate(total_teams=Count("id"))
```

Possible result:

``` python
{"total_teams": 10}
```

More examples:

``` python
from django.db.models import Avg, Max, Min, Sum

Player.objects.aggregate(
    average_age=Avg("age"),
    oldest_player=Max("age"),
    youngest_player=Min("age"),
)
```

Aggregation is useful when the question asks for an overall summary.

## 15.2 What is annotation?

Annotation adds a calculated value to each object in a QuerySet. The
value is generally calculated by the database as part of the query.

Example: count players for every team.

``` python
from django.db.models import Count

teams = Team.objects.annotate(
    player_count=Count("players")
)

for team in teams:
    print(team.name, team.player_count)
```

This assumes the `Player.team` foreign key uses
`related_name="players"`.

## 15.3 Aggregation vs annotation

  -----------------------------------------------------------------------
  Aggregation                         Annotation
  ----------------------------------- -----------------------------------
  Produces summary value(s) for the   Adds calculated value(s) to each
  queried set                         returned row/object

  Commonly returns a dictionary       Commonly returns a QuerySet

  Example: total players across all   Example: player count for every
  teams                               team
  -----------------------------------------------------------------------

A useful mental model: - **Aggregate:** "How many players are there in
total?" - **Annotate:** "How many players does each team have?"

## 15.4 Grouping with `values()` and `annotate()`

Example: number of players per city.

``` python
Team.objects.values("city").annotate(
    team_count=Count("id")
).order_by("city")
```

The order and grouping fields in a QuerySet can affect the generated SQL
and grouping behavior. Inspect the SQL when a complex aggregate produces
unexpected results.

## 15.5 Conditional aggregation

``` python
from django.db.models import Count, Q

Team.objects.annotate(
    active_player_count=Count(
        "players",
        filter=Q(players__is_active=True),
    )
)
```

This counts only related players satisfying the condition.

------------------------------------------------------------------------

# 16. Migrations

## 16.1 What is a migration file?

A migration is a Python file that describes a database schema change. It
records operations such as creating a table, adding a field, changing a
field, or deleting a model.

Migrations allow a team to evolve the database schema in a controlled,
repeatable way.

Think of migrations as **version control for the database schema**.

## 16.2 Why are migrations needed?

Suppose a model initially has:

``` python
class Team(models.Model):
    name = models.CharField(max_length=100)
```

Later, a `city` field is added:

``` python
class Team(models.Model):
    name = models.CharField(max_length=100)
    city = models.CharField(max_length=100)
```

Django needs to update the actual database table. A migration describes
that change.

## 16.3 Three-step workflow

``` bash
# 1. Create migration files from model changes
python manage.py makemigrations

# 2. Inspect migrations
python manage.py showmigrations

# 3. Apply migrations to the database
python manage.py migrate
```

These commands do different jobs: - `makemigrations` creates migration
files. - `migrate` applies unapplied migrations. - `showmigrations`
shows migration status. - `sqlmigrate` displays SQL for a migration.

## 16.4 Migration dependencies

Migrations can depend on other migrations. For example, if an
application creates a foreign key to a model in another app, its
migration may depend on the migration that creates the referenced model.

Migration files should generally be committed to version control and
shared with the application code.

Do not delete migration files casually in a shared or production
project. Do not treat deleting the database as a normal migration fix.

------------------------------------------------------------------------

# 17. SQL Transactions and Atomic Transactions

## 17.1 What is a database transaction?

A database transaction is a group of database operations treated as one
logical unit of work.

A transaction is commonly described using ACID properties:

  -----------------------------------------------------------------------
  Property                            Meaning
  ----------------------------------- -----------------------------------
  Atomicity                           All operations succeed together or
                                      the transaction is rolled back

  Consistency                         Constraints and rules remain
                                      satisfied

  Isolation                           Concurrent transactions are
                                      controlled according to the
                                      database's isolation behavior

  Durability                          Committed changes persist
  -----------------------------------------------------------------------

Example: transferring money between two accounts requires: 1.
Subtracting money from account A. 2. Adding money to account B.

If the first operation succeeds but the second fails, the database
should not leave the system in a partially completed state.

## 17.2 What is an atomic transaction in Django?

Django provides `transaction.atomic()` to group database operations into
a transaction.

``` python
from django.db import transaction

with transaction.atomic():
    account_a.balance -= 100
    account_a.save()

    account_b.balance += 100
    account_b.save()
```

If an exception causes the atomic block to fail, Django rolls back the
database changes made within that transaction (subject to database and
transaction behavior).

## 17.3 Decorator form

``` python
from django.db import transaction

@transaction.atomic
def transfer_money(account_a, account_b, amount):
    account_a.balance -= amount
    account_a.save()

    account_b.balance += amount
    account_b.save()
```

## 17.4 Nested atomic blocks and savepoints

Django supports nested `atomic()` blocks. Inner blocks generally use
savepoints when supported by the database.

A savepoint allows part of a transaction to be rolled back while the
outer transaction can continue, depending on how exceptions are handled.

## 17.5 Important transaction practices

-   Keep transactions as short as practical.
-   Do not perform slow network calls while holding database locks.
-   Catch exceptions outside the relevant atomic block when a rollback
    is required.
-   Be careful with external side effects such as sending emails: a
    database rollback cannot unsend an email.
-   Use `transaction.on_commit()` for work that should happen only after
    a successful commit.

Example:

``` python
from django.db import transaction

with transaction.atomic():
    order = Order.objects.create(status="paid")
    transaction.on_commit(lambda: send_order_confirmation(order.id))
```

## 17.6 `atomic()` vs `save()`

-   `save()` persists an individual model instance.
-   `atomic()` defines a transaction boundary for one or more database
    operations.
-   Calling `save()` does not by itself mean that a multi-step business
    operation is atomic.

------------------------------------------------------------------------

# 18. URLs, Views, and HTTP

## 18.1 URL configuration

Django URL patterns map URL paths to views.

``` python
from django.urls import path
from . import views

urlpatterns = [
    path("teams/", views.team_list, name="team-list"),
]
```

A project's root URL configuration can include application URL
configurations:

``` python
from django.urls import include, path

urlpatterns = [
    path("api/", include("api.urls")),
]
```

## 18.2 Function-based view

``` python
from django.http import JsonResponse

def team_list(request):
    return JsonResponse({"teams": []})
```

## 18.3 Class-based view

``` python
from django.views import View
from django.http import JsonResponse

class TeamListView(View):
    def get(self, request):
        return JsonResponse({"teams": []})
```

Class-based views can encourage reuse through inheritance and mixins.
Function-based views can be simpler for small, focused operations.

## 18.4 HTTP methods

  Method   Common purpose
  -------- ----------------------------------
  GET      Retrieve data
  POST     Submit data or create a resource
  PUT      Replace a resource
  PATCH    Partially update a resource
  DELETE   Delete a resource

Do not use GET for operations that change server state.

## 18.5 HTTP status codes

  Status      Meaning
  ----------- ----------------------------------------
  200         OK
  201         Created
  204         No Content
  301 / 302   Redirect
  400         Bad Request
  401         Unauthorized / authentication required
  403         Forbidden
  404         Not Found
  405         Method Not Allowed
  409         Conflict
  500         Internal Server Error

The precise choice depends on the API or web application's contract.

------------------------------------------------------------------------

# 19. Templates, Static Files, and Media Files

## 19.1 Templates

Django templates combine HTML with template variables, tags, and
filters.

``` django
<h1>{{ title }}</h1>

{% for team in teams %}
    <p>{{ team.name }}</p>
{% empty %}
    <p>No teams found.</p>
{% endfor %}
```

A view can render a template:

``` python
from django.shortcuts import render

def team_page(request):
    return render(
        request,
        "teams/index.html",
        {"title": "Teams"},
    )
```

## 19.2 Static files

Static files are application assets such as: - CSS - JavaScript -
Logos - Fonts - Icons

Use Django's static template tag:

``` django
{% load static %}
<link rel="stylesheet" href="{% static 'css/style.css' %}">
```

## 19.3 Media files

Media files are files uploaded by users, such as profile pictures or
documents.

Typical settings:

``` python
MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"
```

Production media storage should be designed deliberately. User-uploaded
files are untrusted input and should not automatically be served as
executable content.

------------------------------------------------------------------------

# 20. Forms, Validation, and Serialization

## 20.1 Django Forms

Forms handle input parsing, validation, and cleaned data.

``` python
from django import forms

class TeamForm(forms.Form):
    name = forms.CharField(max_length=100)
    city = forms.CharField(max_length=100)
```

Usage:

``` python
form = TeamForm(request.POST)

if form.is_valid():
    name = form.cleaned_data["name"]
    city = form.cleaned_data["city"]
```

## 20.2 ModelForms

A ModelForm is connected to a model and can generate form fields from
model fields.

``` python
from django import forms
from .models import Team

class TeamForm(forms.ModelForm):
    class Meta:
        model = Team
        fields = ["name", "city"]
```

## 20.3 Validation lifecycle

A typical form validation flow includes: 1. Field-level input conversion
and validation. 2. Field validators. 3. `clean_<fieldname>()` methods,
if defined. 4. Form-wide `clean()` validation. 5. For ModelForms,
model-related validation and uniqueness checks as applicable.

## 20.4 Serialization

Serialization converts data into a transferable representation, commonly
JSON.

Django REST Framework provides serializers that can: - Convert model
instances or querysets to primitive data. - Validate incoming data. -
Create or update objects when configured to do so.

Serialization is not the same as database migration. Serialization
concerns data representation; migrations concern database schema
evolution.

------------------------------------------------------------------------

# 21. Authentication, Authorization, and Permissions

## 21.1 Authentication vs authorization

-   **Authentication:** Who are you?
-   **Authorization:** What are you allowed to do?

A user may be authenticated but still not have permission to edit a
particular object.

## 21.2 Django authentication features

Django includes: - User model and authentication backends. - Password
hashing. - Login and logout utilities. - Groups. - Model permissions. -
Session-based authentication.

Use Django's password APIs and authentication system rather than writing
password-storage logic yourself.

## 21.3 Permissions

Django creates default model permissions such as: - `add` - `change` -
`delete` - `view`

Example:

``` python
from django.contrib.auth.decorators import permission_required

@permission_required("teams.change_team", raise_exception=True)
def edit_team(request, team_id):
    ...
```

Object-level authorization may require additional logic or a suitable
third-party package. A user having permission to change the `Team` model
does not automatically mean they should be allowed to change every team
record.

------------------------------------------------------------------------

# 22. Django REST Framework (DRF)

Django REST Framework is a third-party toolkit for building Web APIs
with Django.

Common concepts:

  DRF concept            Purpose
  ---------------------- ----------------------------------------------------
  Serializer             Converts data and validates input
  ModelSerializer        Serializer based on a Django model
  APIView                Class-based API endpoint
  GenericAPIView         Base class for reusable generic API behavior
  Generic views          Common list/create/retrieve/update/delete patterns
  ViewSet                Groups related resource operations
  Router                 Generates URL patterns for ViewSets
  Authentication class   Identifies the caller
  Permission class       Controls access
  Throttling             Limits request rates
  Pagination             Splits large result sets into pages

Example API view:

``` python
from rest_framework.views import APIView
from rest_framework.response import Response

class HealthAPIView(APIView):
    def get(self, request):
        return Response({"status": "ok"})
```

A serializer example:

``` python
from rest_framework import serializers
from .models import Team

class TeamSerializer(serializers.ModelSerializer):
    class Meta:
        model = Team
        fields = ["id", "name", "city"]
```

Important API design topics: - Request validation. - Correct HTTP
methods and status codes. - Authentication and permissions. - Pagination
and filtering. - Consistent error responses. - Avoiding N+1 database
queries. - API versioning and documentation. - Rate limiting and
security.

------------------------------------------------------------------------

# 23. Testing and Debugging

Django includes a test framework built on Python's `unittest` ecosystem.

Example:

``` python
from django.test import TestCase
from .models import Team

class TeamModelTests(TestCase):
    def test_team_can_be_created(self):
        team = Team.objects.create(
            name="Mumbai",
            city="Mumbai",
        )

        self.assertEqual(team.name, "Mumbai")
```

Run tests:

``` bash
python manage.py test
```

Useful testing types: - Unit tests --- test a small unit of logic. -
Model tests --- test model behavior and constraints. - View/API tests
--- test request and response behavior. - Integration tests --- test
components working together. - Permission tests --- ensure users cannot
access unauthorized resources.

Useful debugging commands:

``` bash
python manage.py check
python manage.py check --deploy
python manage.py showmigrations
python manage.py sqlmigrate app_name migration_number
python manage.py shell
```

Test both successful and failure cases, including invalid input, missing
records, unauthenticated users, and users without permission.

------------------------------------------------------------------------

# 24. Performance and ORM Optimization

A correct application can still be slow if it performs unnecessary
database queries.

## 24.1 N+1 query problem

Suppose a page loads 100 players and accesses each player's team
separately. The application may execute: - One query to fetch players. -
One additional query per player to fetch the team.

This is the N+1 query problem.

## 24.2 `select_related()`

Use `select_related()` for single-valued relationships such as
`ForeignKey` and `OneToOneField`.

``` python
players = Player.objects.select_related("team")
```

It uses SQL joins to fetch related objects in the same query.

## 24.3 `prefetch_related()`

Use `prefetch_related()` for multi-valued relationships such as reverse
foreign keys and many-to-many relationships.

``` python
teams = Team.objects.prefetch_related("players")
```

It performs additional queries and joins the results in Python.

## 24.4 Other optimization practices

-   Use `values()` or `values_list()` when full model instances are
    unnecessary.
-   Use `only()` and `defer()` carefully for large fields.
-   Use `exists()` when only checking whether a record exists.
-   Use `count()` when only the count is needed.
-   Add indexes based on actual query patterns and measurements.
-   Avoid evaluating the same QuerySet repeatedly.
-   Paginate large result sets.
-   Inspect query counts and database query plans.
-   Cache expensive results when appropriate, while considering cache
    invalidation.

Do not add indexes or caching without understanding the query patterns
and trade-offs.

------------------------------------------------------------------------

# 25. Deployment Checklist

Before deploying a Django application:

-   [ ] Set `DEBUG = False`.
-   [ ] Configure `ALLOWED_HOSTS`.
-   [ ] Keep `SECRET_KEY` outside source control.
-   [ ] Use production database credentials from secure environment
    configuration.
-   [ ] Configure HTTPS/TLS.
-   [ ] Review secure cookie settings.
-   [ ] Review CSRF trusted origins if cross-origin deployment requires
    them.
-   [ ] Configure static file collection and serving.
-   [ ] Configure media storage safely.
-   [ ] Apply database migrations.
-   [ ] Run automated tests.
-   [ ] Run `python manage.py check --deploy`.
-   [ ] Configure logging and error monitoring.
-   [ ] Configure backups and test restoration.
-   [ ] Review dependency versions and security updates.
-   [ ] Confirm secrets are not exposed in frontend bundles or Git
    history.
-   [ ] Use a production WSGI or ASGI server rather than Django's
    development server.

The Django development server is intended for development, not
production deployment.

------------------------------------------------------------------------

# 26. Common Commands and Interview Revision

## 26.1 Project commands

``` bash
# Create project
django-admin startproject config .

# Create application
python manage.py startapp polls

# Start development server
python manage.py runserver

# Check project
python manage.py check
```

## 26.2 Database commands

``` bash
# Create migration files
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# List migration status
python manage.py showmigrations

# Show SQL for a migration
python manage.py sqlmigrate polls 0001

# Open database shell
python manage.py dbshell

# Open Django shell
python manage.py shell
```

## 26.3 User and admin commands

``` bash
# Create admin user
python manage.py createsuperuser
```

## 26.4 Quick comparison table

  -----------------------------------------------------------------------
  Concept A               Concept B               Difference
  ----------------------- ----------------------- -----------------------
  Project                 App                     Project is the whole
                                                  site; app is a
                                                  functional component

  Module                  Class                   Module is a Python
                                                  file; class is a
                                                  blueprint defined in
                                                  Python

  Model                   Object                  Model is a class;
                                                  object is an instance
                                                  representing a record

  `get()`                 `filter()`              `get()` expects one
                                                  result; `filter()`
                                                  returns a QuerySet

  `null`                  `blank`                 Database NULL allowance
                                                  vs validation allowance

  `makemigrations`        `migrate`               Create migration files
                                                  vs apply them

  Aggregate               Annotate                Summary across a set vs
                                                  calculated value per
                                                  returned row

  `select_related`        `prefetch_related`      SQL join for
                                                  single-valued
                                                  relationships vs
                                                  separate-query prefetch
                                                  for related collections

  Authentication          Authorization           Identity verification
                                                  vs access control

  WSGI                    ASGI                    Traditional synchronous
                                                  interface vs
                                                  asynchronous-capable
                                                  interface

  Static                  Media                   Application assets vs
                                                  user-uploaded files

  `save()`                `atomic()`              Save a model instance
                                                  vs define a transaction
                                                  boundary
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 27. Practice Questions

Use these questions to check conceptual understanding. Try answering
them without looking at the explanations first.

## Settings and architecture

1.  What is the role of `settings.py`?
2.  Why should `DEBUG` be false in production?
3.  What is `SECRET_KEY`, and what could happen if it is exposed?
4.  What is the difference between `INSTALLED_APPS` and `MIDDLEWARE`?
5.  What happens when a request enters Django?
6.  What is the difference between a Django project and an application?

## Middleware and security

7.  What is middleware?
8.  Why does middleware order matter?
9.  What does `SessionMiddleware` do?
10. Why must `AuthenticationMiddleware` run after `SessionMiddleware`?
11. What is CSRF? How does Django protect against it?
12. What is XSS? How does Django template autoescaping help?
13. What is clickjacking? What does `XFrameOptionsMiddleware` do?
14. What is SQL injection, and how does ORM parameterization help?
15. What does `python manage.py check --deploy` check?

## Models and Python

16. What is a Django model?
17. What is a primary key?
18. Explain `ForeignKey`, `OneToOneField`, and `ManyToManyField`.
19. What does `on_delete=models.CASCADE` mean?
20. What is the difference between `null=True` and `blank=True`?
21. What is a validator?
22. What is the difference between a Python module, class, and object?

## ORM and database

23. What is an ORM?
24. What is a QuerySet?
25. What is the difference between `get()` and `filter()`?
26. What does QuerySet laziness mean?
27. How can you inspect SQL generated by a QuerySet?
28. What is the difference between aggregation and annotation?
29. What is a migration file?
30. Why are `makemigrations` and `migrate` separate commands?
31. What is a database transaction?
32. Explain ACID.
33. What does `transaction.atomic()` do?
34. What is the difference between `save()` and `atomic()`?

## APIs, testing, and performance

35. What is the difference between authentication and authorization?
36. What is a serializer?
37. What is the N+1 query problem?
38. When should you use `select_related()`?
39. When should you use `prefetch_related()`?
40. Why should Django's development server not be used in production?
41. What is the purpose of automated tests?
42. What is the difference between WSGI and ASGI?

------------------------------------------------------------------------

# 28. Official References

Use the official documentation as the source of truth. Documentation is
versioned; select the version matching your installed Django release.

1.  **Django documentation overview** --- project structure, models,
    views, templates, forms, testing, deployment, and security.
2.  **Settings reference** --- every Django setting and its default
    behavior.
3.  **Middleware documentation** --- middleware lifecycle, ordering, and
    built-in middleware.
4.  **Django security documentation** --- CSRF, XSS, clickjacking,
    HTTPS, host validation, and deployment security.
5.  **Model field reference** --- field types, field options, and
    relationships.
6.  **Validators reference** --- built-in validators and custom
    validation.
7.  **QuerySet API reference** --- ORM operations and QuerySet behavior.
8.  **Aggregation documentation** --- aggregate expressions and
    annotations.
9.  **Migration documentation** --- migration files, dependencies, and
    schema changes.
10. **Database transaction documentation** --- `atomic()`, savepoints,
    commit hooks, and transaction behavior.
11. **Deployment documentation** --- WSGI, ASGI, static files, and
    production deployment.
12. **Django REST Framework documentation** --- serializers, views,
    authentication, permissions, and API design.
13. **Python documentation** --- modules, classes, and objects.
14. **WSGI specification** --- the Python Web Server Gateway Interface.
15. **ASGI specification** --- the Asynchronous Server Gateway
    Interface.

Suggested reading order: 1. Django tutorial and project structure. 2.
Settings and applications. 3. Middleware and security. 4. Models and
field types. 5. QuerySets and ORM. 6. Aggregation and annotations. 7.
Migrations and transactions. 8. Views, forms, and templates. 9.
Authentication and permissions. 10. DRF, testing, optimization, and
deployment.

------------------------------------------------------------------------

## Final Revision Advice

Do not memorize Django APIs in isolation. For each concept, be able to
explain:

1.  **What it is** --- define it in simple language.
2.  **Why it exists** --- identify the problem it solves.
3.  **How it works** --- describe the flow or mechanism.
4.  **Where it is used** --- identify the relevant Django file or layer.
5.  **How to demonstrate it** --- write a small example or run a shell
    command.
6.  **What can go wrong** --- explain common mistakes and
    security/performance implications.

A strong Django developer should be able to trace a request from URL
routing to a view, understand how the view interacts with models and the
database, explain the security layers around the request, and test the
behavior.
