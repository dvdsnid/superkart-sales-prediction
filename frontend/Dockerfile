FROM python:3.9-slim

# Set the working directory inside the container
WORKDIR /app

# Copy all frontend files into the container
COPY . .

# Install the Python dependencies
RUN pip3 install -r requirements.txt

# Start the Streamlit app on port 8501, reachable from outside the container
CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0", "--server.enableXsrfProtection=false"]
