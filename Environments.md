[Home](./)
<hr>

## Overview

There are two environments that come with the program:

 - [OpenAI Gym](https://gym.openai.com/)
 - [Unity](https://unity3d.com/machine-learning)

These are very similar. However, they way in which they are used is very different. Hence a wrapper utility is provided which will be used for converting the environments into something that is easy to use. These are [`envGym`](../blob/master/src/lib/envs/envGym.py) and [`envUnity`](../blob/master/src/lib/envs/envUnity.py) respectively within the [`src/lib`](../blob/master/src/lib) folder.

```
├── src
│   ├── lib
│   │   ├── envs
│   │   │   ├── envGym.py
│   │   │   ├── envUnity.py
│   │   │   └── __init__.py
...
```

## OpenAI Gym and [`envGym`](../blob/master/src/lib/envs/envGym.py)

OpenAI Gym is the default set of environments that can be used for training your models. The gym library has to be cloned to your folder and installed separately. This is done in the file [vEnv.sh](../blob/master/bin/vEnv.sh). This clones the [gym environment](https://github.com/openai/gym) and installs that in the current virtual environment.

A description of the [OpenAI Gym](https://gym.openai.com/) environment, and how to use it is shown in this [Notebook](../blob/master/notebooks/Environments%20-%20OpenAI.ipynb).

The [`envGym`](../blob/master/src/lib/envs/envGym.py) utility allows one to generate a simple wrapper which will allow the user to use the OpenGym AI in a meaningful manner. A notebook describing its action is shown in this [Notebook](../blob/master/notebooks/Environments%20-%20envGym.Env.ipynb)

## Unity

Binaries for installing the Unity environment are present in the [`installers/python`](../tree/master/installers) folder

