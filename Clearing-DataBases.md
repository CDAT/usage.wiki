    sudo env LD_LIBRARY_PATH=/usr/local/mysql/lib/mysql python manage.py sqlclear app | sudo env LD_LIBRARY_PATH=/usr/local/mysql/lib/mysql python manage.py dbshell

Will clear then run:

    sudo env LD_LIBRARY_PATH=/usr/local/mysql/lib/mysql python manage.py syncdb

