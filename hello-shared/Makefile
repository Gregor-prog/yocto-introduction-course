CROSS_COMPILE ?=
CC = $(CROSS_COMPILE)gcc
CFLAGS = -Wall -Wextra

.PHONY: all clean

all: libmessage.so hello

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c message.c -o message.o

libmessage.so: message.o
	$(CC) -shared message.o -o libmessage.so

main.o: main.c message.o
	$(CC) $(CFLAGS) -c main.c -o main.o

hello: main.o libmessage.so
	$(CC) main.o -L. -lmessage -o hello

clean:
	rm -f hello libmessage.so main.o message.o