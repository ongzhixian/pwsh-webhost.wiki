# Usage

1. Start a web site using default settings

    ```Start-WebHost```

    Default to using 127.0.0.1 (localhost), port 2194 to host the web site.  
    The directory that command was executed from is used as the root of web site content.

2. Start a web site using custom port

    ```Start-WebHost -Port 4848```

    Uses 127.0.0.1 (localhost) and port that user specified to host the web site.  
    The directory that command was executed from is used as the root of web site content.


