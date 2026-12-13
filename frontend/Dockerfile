FROM --platform=arm64 python:3.9 AS build
WORKDIR /src
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .

EXPOSE 5050
CMD ["python", "app.py"]