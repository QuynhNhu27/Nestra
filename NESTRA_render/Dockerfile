FROM python:3.11-slim

RUN apt-get update && apt-get install -y --no-install-recommends g++ \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY . .

# build solver cho Linux (file .exe trong bin chi chay tren Windows)
RUN g++ -std=c++20 -O2 -DNDEBUG -pthread -Iengines/dgqt/include -Iengines/dgqt/third_party \
    engines/dgqt/src/main.cpp engines/dgqt/src/geometry.cpp engines/dgqt/src/spatial.cpp \
    engines/dgqt/src/io.cpp engines/dgqt/src/validator.cpp engines/dgqt/src/packing.cpp \
    engines/dgqt/src/solver.cpp -o /app/dgqt

RUN pip install --no-cache-dir -r requirements.txt

ENV NESTRA_SOLVER_PATH=/app/dgqt
CMD uvicorn backend.main:app --app-dir demo --host 0.0.0.0 --port ${PORT:-10000}
