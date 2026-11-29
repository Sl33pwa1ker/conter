FROM ubuntu:16.04

RUN apt-get update \
    && apt-get install -y --no-install-recommends gcc libc6-dev nano \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY hello.c ./
RUN gcc -std=c11 -Wall -Wextra -pedantic hello.c -o hello

CMD ["./hello"]
