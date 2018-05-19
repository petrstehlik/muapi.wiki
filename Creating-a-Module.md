You register URL routes that should be recognized by the Flask server and define set of HTTP methods that should be supported for that routes. You also define which of your own python methods will be executed when somebody requests that route with the correct HTTP method. In the end, your python method must create a response, either ApiException (lgui specific) or some relevant data for your application (use JSON objects).

We will create two core files for the backend part - `__init__.py` which contains route registration and `base.py` which contains all methods that can be executed by visiting the routes.
Starting with `__init__.py`, it should look like this:
```py
from liberouterapi.modules.module import Module

# Register a blueprint
module_bp = Module('example', __name__, url_prefix = '/example', no_version=True)

from .base import *

module_bp.add_url_rule('/unprotected_data', view_func = unprotected_data, methods=['GET'])
module_bp.add_url_rule('/protected_data', view_func = protected_data, methods=['GET'])
```

As you can see, we had registered new module called `example`, residing on route `/example`. Then we
had registered two url routes: `/example/unprotected_data` and `/example/protected_data` that will
respond to any GET request. The protected route will drop any unauthorized connection.

Now we can mode to the `base.py`:
```py
from liberouterapi import auth

import json

def unprotected_data():
    return json.dumps({'data': 'hello_world'})

@auth.required()
def protected_data():
    return json.dumps({'data': 'hello_user'})
```

As you can see, these methods don't do much. They only send back a json response with a single exception. `unprotected_data()` returns data always whereas `protected_data()` will return data only
when http requrest contains login credentials. These credentials can be of anybody - guest, user or admin. More on roles and authorizations can be found [here](https://github.com/CESNET/liberouter-gui/wiki/API---Authorization).

This is all for backend that is required by this guide. As a last step we have to somehow send the http request from frontend to backend and wait for the response.