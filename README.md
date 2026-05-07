# PAP2025Z-Z18

## Finance Tracker
This project aims to gather payment data about it's registered users, run it through some categorization process and display it in the client in a visual and interactive way. It also keeps track of the current balance.

## How to run?
### PostgreSQL
Make sure you have posgresql installed and running on your system.
You can do so with this command:
```
sudo systemctl start postgresql
```
If it doesn't work or says it's not enabled.
Install (if not done already):
```
sudo apt update
sudo apt install postgresql postgresql-contrib
```
Then start it with:
```
sudo systemctl start postgresql
sudo systemctl enable postgresql
```
Check status again and now it should say that it's active.
Next, you should create an new database:
```
sudo -u postgres createdb mydb
```
And set a password for the default user:
```
sudo -u postgres psql
ALTER USER postgres PASSWORD 'yourpassword';
```
After that, rename .env.example to .env and edit the variables to reflect you current setup i.e.:
```
PG_HOST=127.0.0.1
PG_PORT=5432
PG_DB=mydb
PG_USER=postgres
PG_PASS=yourpassword
```
Alternatively you can instead try directly modifiying application.properties (at src/main/resources).

### Backend (Spring Boot)
Run using maven wrapper:
```
./mvnw spring-boot:run
```
If everything worked correctly you should have the backend server ready and running on http://localhost:8080.

### Frontend (React + Vite)
Make sure you have node.js installed:
```
node -v
npm -v
```
If no, try running:
```
sudo apt install nodejs npm
```
Then change directory to frontend/ and run:
```
npm install
npm run dev
```
That should run the React server locally and now you should be able to
open the app by going to the displayed http://localhost:5173/ (or else).

## Developers
- Michał Gołowacz
- Kuba Wojtczuk
- Szymon Frelik
- Maksim Lubentsov
