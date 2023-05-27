<a id="OpenAIAuth"></a>

# OpenAIAuth

<a id="OpenAIAuth.Auth0"></a>

## Auth0 Objects

```python
class Auth0()
```

<a id="OpenAIAuth.Auth0.__init__"></a>

#### \_\_init\_\_

```python
def __init__(email: str,
             password: str,
             proxy: str = None,
             use_cache: bool = True,
             mfa: str = None)
```

Initializes an instance of the Auth0 class.

**Arguments**:

  - email (str): The email address of the user.
  - password (str): The password of the user.
  - proxy (str, optional): The proxy server to use for requests. Defaults to None.
  - use_cache (bool, optional): Flag indicating whether to use cache for access token. Defaults to True.
  - mfa (str, optional): The multi-factor authentication method. Defaults to None.

<a id="OpenAIAuth.Auth0.auth"></a>

#### auth

```python
def auth() -> str
```

Authenticates the user and returns the access token.

**Returns**:

  - str: The access token.

