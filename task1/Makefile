CROSS_COMPILE ?=
CC := $(CROSS_COMPILE)gcc
AR := $(CROSS_COMPILE)ar
LD := $(CROSS_COMPILE)ld
STRIP := $(CROSS_COMPILE)strip
CFLAGS ?= -Wall -Wextra -g
BUILD_DIR := build

SHARED_LIB := $(BUILD_DIR)/libmessage.so
TARGET := $(BUILD_DIR)/hello

.PHONY: all clean

all: $(TARGET)

$(BUILD_DIR):
	mkdir -p $(BUILD_DIR)

$(SHARED_LIB): message.c | $(BUILD_DIR)
	$(CC) $(CFLAGS) -fPIC -shared $< -o $@

$(TARGET): main.c $(SHARED_LIB) | $(BUILD_DIR)
	$(CC) $(CFLAGS) $< -L$(BUILD_DIR) -lmessage -Wl,-rpath,'$$ORIGIN' -o $@

clean:
	rm -rf $(BUILD_DIR)