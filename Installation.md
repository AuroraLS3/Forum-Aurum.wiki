# Forum Aurum

## Installation

Installing the program on local machine can be done using the following commands inside the main repository folder

```
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

> Commands for activating virtual environment may be different based on operating system.  
> [Check here for other OS:es than Ubuntu](https://virtualenv.pypa.io/en/stable/userguide/#activate-script)

Program can then be run inside the virtual environment by starting `run.py`

```
(venv) user:/Forum-Aurum$ python3 run.py
```

### Changing to use PostGreSQL

Include following parameters via environ (For example via Heroku config variables)

Parameter|Value
--|--
HEROKU|1
SQLALCHEMY_DATABASE_URI|Your database url