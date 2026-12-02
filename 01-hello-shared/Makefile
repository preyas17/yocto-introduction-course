CROSS_COMPILE ?=
CC := $(CROSS_COMPILE)gcc
CFLAGS ?= -Wall -Wextra -O2

TARGET := hello
LIB := libmessage.so

.PHONY: all clean

all: $(LIB) $(TARGET)

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c $< -o $@

$(LIB): message.o
	$(CC) -shared -Wl,-soname,$(LIB) -o $@ $<

main.o: main.c message.h
	$(CC) $(CFLAGS) -c $< -o $@

$(TARGET): main.o $(LIB)
	$(CC) -o $@ $< -L. -lmessage -Wl,-rpath,'$$ORIGIN'

clean:
	rm -f $(TARGET) $(LIB) main.o message.o
