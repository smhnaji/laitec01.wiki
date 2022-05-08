# Setup instructions

    cd ~/python

    git clone https://github.com/MohammadNPak/laitec01.git

    cd laitec01

    python -m venv .venv
    source .venv/bin/activate

Now the terminal prompt line should be prefixed with `(.venv)`

    pip install django-debug-toolbar
    pip install ipython

Now setup the project

    cd Firstproject
    python manage.py runserver &

And the web-server will run

    python manage.py makemigrations
    python manage.py migrate
    python manage.py createsuperuser