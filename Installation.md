Welcome to the chess-opening-generator wiki!
By the end of this tutorial, you should be able to run my chess repertoire API in your local computer.

1. Check if you have python installed with `python -V` . If not, download it from https://www.python.org/downloads/ 
Preferably it should be > 3.7

***

2. Clone the repository in a new folder. `git clone https://github.com/emanuelbrea/chess-opening-generator.git`

***

3. Install the dependencies with `pip install -r requirements.txt`

***
4. Install postgreSQL from https://www.postgresql.org/download/ if not already.

***
5. Import the database from the dump file.

***

6. Check that .env file points to the database. Usually the URL of the database is something like: postgresql://username:password@localhost:5432/postgres

***
7. Run `flask --app opening_generator --debug run` . It will start on port 5000.

