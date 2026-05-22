FROM python:3.12-slim
 
EXPOSE 8080
 
WORKDIR /app
 
COPY app.py .
 
RUN useradd --no-create-home --shell /bin/false appuser
USER appuser

ENV PYTHONUNBUFFERED=1
 
CMD ["python", "app.py"]
