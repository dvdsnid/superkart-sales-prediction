FROM python:3.9-slim

# Set the working directory inside the container
WORKDIR /app

# Copy all backend files into the container
COPY . .

# Install the Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Start the API with gunicorn on port 7860
# -w 4            -> 4 worker processes
# -b 0.0.0.0:7860 -> listen on port 7860
# app:superkart_api -> file app.py, Flask object named superkart_api
CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:7860", "app:superkart_api"]
