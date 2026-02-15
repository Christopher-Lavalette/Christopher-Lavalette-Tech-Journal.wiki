### Docker Project: Flask Python Website Tool

This guide will cover how to begin using the Flask website creation tool which is entirely customable using python coding. For the purposes of this guide and project the website will only have the functionality of a list which can have names added to it through the website URL. This project utalizes both a website front and an SQL database back end.

[Video Demo Link](https://drive.google.com/file/d/1aT5UHHllGNu9WWuY33csuJUR5PEoit_w/view)

### LOCATION: Do Everything From Your Home Directory

```bash
cd ~
```

### 1. Create Project Directory

This will create:

```
/home/YOUR_USER/flask-docker-app
```

```bash
mkdir flask-docker-app
cd flask-docker-app
```

Everything below must be created inside:

```
/home/YOUR_USER/flask-docker-app
```

Verify:

```bash
pwd
```

You should see:

```
/home/YOUR_USER/flask-docker-app
```

### 2. Create `requirements.txt`


[Link to requirements.txt file](https://github.com/Christopher-Lavalette/Christopher-Lavalette-Tech-Journal/blob/main/SYS265/docker01/requirements.txt)

Location:

```
/home/YOUR_USER/flask-docker-app/requirements.txt
```

```bash
cat > requirements.txt <<EOF
flask
psycopg2-binary
EOF
```

### 3. Create `app.py`



[Link to app.py file](https://github.com/Christopher-Lavalette/Christopher-Lavalette-Tech-Journal/blob/main/SYS265/docker01/app.py)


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
```

### 4. Create `Dockerfile`



[Link to Dockerfile file](https://github.com/Christopher-Lavalette/Christopher-Lavalette-Tech-Journal/blob/main/SYS265/docker01/Dockerfile)

Location:

```
/home/YOUR_USER/flask-docker-app/Dockerfile
```

```bash
cat > Dockerfile <<EOF
FROM python:3.9

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
EOF
```

### 5. Create `docker-compose.yml`



[Link to docker-compose.yml](https://github.com/Christopher-Lavalette/Christopher-Lavalette-Tech-Journal/blob/main/SYS265/docker01/docker-compose.yml)

Location:

```
/home/YOUR_USER/flask-docker-app/docker-compose.yml
```

```bash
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
```


### 6. Final Directory Structure Must Look Like This

From:

```
/home/YOUR_USER/flask-docker-app
```

Run:

```bash
ls
```

You must see:

```
app.py
Dockerfile
docker-compose.yml
requirements.txt
```


### 7. Build and Run (Run From Same Directory)

You MUST be inside:

```
/home/YOUR_USER/flask-docker-app
```

Then run:

```bash
docker-compose up --build -d
```


### 8 Access It

From browser:

```
http://SERVER_IP:8080
```

Add:

```
http://SERVER_IP:8080/?name=Chris
```

