Agents are written in Python so you can install and run it whenever Python is supported.

Agents need to be configured editing _nidan.cfg_ file:

    [Agent]
    apiKey=[api key]
    serverUrl=https://localhost/rest

Inside Web controller, Agents page, before use an agent you should configure it and get the API key. Then copy it to _nidan.cfg_ file and check if _serverUrl_ was correctly pointing to Web controller URL.

Then you can run agent with _./nidan.py_ or _python nidan.py_