# File
cp .env.example .env
cp docker-compose.yml.example docker-compose.yml

# Start
docker-compose up -d

# Table structure initialization
docker exec -ti archery /bin/bash
cd /opt/archery
source /opt/venv4archery/bin/activate
python3 manage.py makemigrations sql  
python3 manage.py migrate

# Data initialization
python3 manage.py dbshell<sql/fixtures/auth_group.sql
python3 manage.py dbshell<src/init_sql/mysql_slow_query_review.sql

# Create management user
python3 manage.py createsuperuser

# Exit the container.
exit