# Create Project Directory
This will create:


/home/YOUR_USER/flask-docker-app


bash
mkdir flask-docker-app
cd flask-docker-app


Everything below must be created inside:
/home/YOUR_USER/flask-docker-app

Verify:

bash
pwd

You should see:
/home/YOUR_USER/flask-docker-app

Create “requirements.txt”

Location:
/home/YOUR_USER/flask-docker-app/requirements.txt


cat > requirements.txt <<EOF
flask
psycopg2-binary
EOF



Create `app.py`

Location:

```
/home/YOUR_USER/flask-docker-app/app.py
```

```bash
cat > app.py <<EOF
from flask import Flask, request
import psycopg2

app = Flask(__name__)

def get_db_connection():
    conn = psycopg2.connect(
        host="db",
        database="mydatabase",
        user="myuser",
        password="mypassword"
    )
    return conn

@app.route('/')
def home():
    conn = get_db_connection()
    cur = conn.cursor()
    cur.execute("CREATE TABLE IF NOT EXISTS visitors (name TEXT);")
    conn.commit()

    name = request.args.get('name')
    if name:
        cur.execute("INSERT INTO visitors (name) VALUES (%s);", (name,))
        conn.commit()

    cur.execute("SELECT name FROM visitors;")
    rows = cur.fetchall()
    cur.close()
    conn.close()

    names = [row[0] for row in rows]
    return f"Visitors: {names}<br>Add ?name=YourName to URL"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
EOF

Create `Dockerfile`

Location:
/home/YOUR_USER/flask-docker-app/Dockerfile


cat > Dockerfile <<EOF
FROM python:3.9

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
EOF


Create `docker-compose.yml`

Location:

/home/YOUR_USER/flask-docker-app/docker-compose.yml

cat > docker-compose.yml <<EOF
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8080:5000"
    depends_on:
      - db

  db:
    image: postgres:13
    environment:
      POSTGRES_DB: mydatabase
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: mypassword
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
EOF

Final Directory Structure Must Look Like This

./flask-docker-app

app.py
Dockerfile
docker-compose.yml
requirements.txt



Build and Run

You MUST be inside:
/home/YOUR_USER/flask-docker-app

Then run:
docker-compose up --build -d

Access It
From browser:
http://SERVER_IP:8080

Add:
http://SERVER_IP:8080/?name=Chris

