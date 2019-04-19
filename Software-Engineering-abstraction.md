
Software Engineering comprises of a number of standard methods that allow you to write reliable code. Typically there are four main aspects of software engineering that will be covered here:

- logging
- Unit testing
- API generation
- Virtual Environment maintenance 
- version control  

Each of these will be detailed in the following paragraphs

## Logging

Logging is an essential feature of long-running programs. This abstraction comes with a library that makes logging very easy. This system uses the standard system [logger](https://docs.python.org/3/library/logging.html), which is converted into a set of decorators for meaningful use. The library is located in `src\logs\logDecorator.py` file and comprises of two decorators. You will typically only need one of these called `log(base)`. 

### Logger Configuration

Details of the configuration may be found [here](wiki/Logging-Configuration)

### Using the logger

A simple example of its use is shown in the snippet below. You would load



```python
from logs import logDecorator as lD
import json

config = json.load(open('../config/config.json'))
logBase = config['logging']['logBase'] + '.lib.testLib.simpleLib'

@lD.log(logBase + '.simpleTestFunction')
def simpleTestFunction(logger, a, b):
    try:
        result = a+b
    except Exception as e:
        logger.error('Unable to add the two values [{}] and [{}]:\n{}'.format(
            a, b, str(e)))
        raise

    return result
```

It is used by decorating a function that you would want to log by providing a string to the function. The logger adds information about the fact that the function has been called at what time and passes a `logging.logger` instance into the program. 



