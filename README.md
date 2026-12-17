# django-session-refresh
A simple Django middleware to refresh user sessions periodically (24h by default) to prevent timeout during user activity.

This middleware updates a timestamp in the session data at specified intervals, effectively extending the session's lifetime as long as the user is active.

* Since this middleware depends on user information, it should be placed after Django's `AuthenticationMiddleware` in the middleware stack.

## Installation
1. Run `pip install django-session-refresh`
2. Add `django_session_refresh.middleware.SessionRefreshMiddleware` to `settings.py` ass bellow

```python
MIDDLEWARE = [
    ...
    'django.contrib.auth.middleware.AuthenticationMiddleware',  # Django default AuthenticationMiddleware
    'django_session_refresh.middleware.SessionRefreshMiddleware',  # django-session-refresh
    ...
]
```

## Configuration (optional)
The dictionary settings bellow are optional and if not defined in `settings.py` the default values will be used.

```python
DJANGO_SESSION_REFRESH = {
    # The interval in seconds to refresh the session
    'REFRESH_INTERVAL': 86400,  # 24 hours in seconds

    # The name of the session key to store the last refresh timestamp
    'SESSION_KEY_NAME': 'django_session_refreshed_at',

    # The name of the request attribute to store session refresh information
    'REQUEST_ATTR_NAME': 'django_session_refresh',

    # Skips session refresh for is_staff users
    'SKIP_STAFF_USERS': False,

    # Skips session refresh for is_superuser users
    'SKIP_SUPERUSER_USERS': True,

    # Skips session refresh for static and media file requests
    'SKIP_STATIC_AND_MEDIA': True,

    # Skips session refresh for unauthenticated users
    'SKIP_UNAUTHENTICATED_USERS': True,

    # A callable or dotted import path for a custom skip condition
    'SKIP_USER_IF': None,
}
```

### Custom skip condition

Set `SKIP_USER_IF` to a synchronous callable that takes the request. Return
`True` to skip the session refresh or `False` to let the middleware check the
refresh interval. The middleware calls this function only after the built-in
URL and user checks allow the request to proceed. The default is `None`.

For example, define a condition for a custom user field in `myproject/session_refresh.py`.

```python
def skip_user_if(request):
    return getattr(request.user, 'is_service_account', False)
```

Reference the function in `settings.py` by its dotted import path or pass the
callable itself as the value of `SKIP_USER_IF`.

```python
DJANGO_SESSION_REFRESH = {
    'SKIP_USER_IF': 'myproject.session_refresh.skip_user_if',
}
```

## Request features
After a successful session refresh, the middleware adds the following dictionary attribute to the `request` object:

- `request.django_session_refresh['refreshed']`: A boolean indicating whether the session was refreshed during the current request.
- `request.django_session_refresh['refreshed_at']`: A datetime object representing the timestamp when the session was last refreshed.
