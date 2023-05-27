<a id="OpenAIAuth"></a>

# OpenAIAuth

<a id="OpenAIAuth.Error"></a>

## Error Objects

```python
class Error(Exception)
```

Base error class

<a id="OpenAIAuth.Authenticator"></a>

## Authenticator Objects

```python
class Authenticator()
```

OpenAI Authentication Reverse Engineered

<a id="OpenAIAuth.Authenticator.url_encode"></a>

#### url\_encode

```python
@staticmethod
def url_encode(string: str) -> str
```

URL encode a string

**Arguments**:

- `string`: 

<a id="OpenAIAuth.Authenticator.begin"></a>

#### begin

```python
def begin() -> None
```

In part two, We make a request to https://chat.openai.com/api/auth/csrf and grab a fresh csrf token

<a id="OpenAIAuth.Authenticator.get_access_token"></a>

#### get\_access\_token

```python
def get_access_token()
```

Gets access token

