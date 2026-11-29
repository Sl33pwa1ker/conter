FROM debian:bookworm-slim

ARG CXX=g++

RUN case "$CXX" in \
        g++) set -- g++ ;; \
        clang++) set -- clang libstdc++-12-dev ;; \
        *) echo "Supported compilers: g++, clang++" >&2; exit 1 ;; \
    esac \
    && apt-get update \
    && apt-get install -y --no-install-recommends "$@" \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY selection_sort.cpp parallel_for_each.cpp ./
RUN "$CXX" --version \
    && "$CXX" -std=c++17 -O2 -Wall -Wextra -pedantic -pthread selection_sort.cpp -o selection_sort \
    && "$CXX" -std=c++17 -O2 -Wall -Wextra -pedantic -pthread parallel_for_each.cpp -o parallel_for_each

CMD ["/bin/sh", "-c", "./selection_sort && exec ./parallel_for_each"]
