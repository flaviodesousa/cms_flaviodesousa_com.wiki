# Hand script for upgrading production #

    git pull
    source /var/www/.virtualenv/flaviodesousa/bin/activate
    pip install --upgrade -r requirements/project.txt
    grep 'env *= *CMS' /etc/uwsgi/apps-available/flaviodesousa-uwsgi.ini |
        sed -re 's/env *= (.*)=(.*)/export \1="\2"/g'
    # the two lines below come from the lines above
    export CMS_DJANGO_SECRET_KEY="xxx...xxx"
    export CMS_FLAVIODESOUSA_ADMIN_URL="xxx...xxx"
    ./manage.py validate
    ./manage.py migrate
    ./manage.py syncdb
    ./manage.py collectstatic
    touch uwsgi_reload