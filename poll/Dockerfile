FROM python:3.11-slim

WORKDIR /app

COPY . .

RUN pip3 install --no-cache-dir -r requirements.txt
    # how to install the application's dependencies 

EXPOSE 80

# CMD ["flask", "run", "--host=0.0.0.0", "--port=80"] 

CMD ["python", "app.py"]