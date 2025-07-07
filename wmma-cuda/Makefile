#===============================================================================
# User Options
#===============================================================================

# Compiler can be set below, or via environment variable
CC        = cncc
OPTIMIZE  = yes
DEBUG     = no
ARCH      = compute_30
LAUNCHER  =

#===============================================================================
# Program name & source code list
#===============================================================================

program = main

source = main.mlu

obj = $(source:.mlu=.o)

#===============================================================================
# Sets Flags
#===============================================================================

# Standard Flags
CFLAGS := $(EXTRA_CFLAGS) -std=c++17 -Wall --bang-arch=$(ARCH)

# Linker Flags
LDFLAGS = -lstdc++ -lm -lcnrt

# Debug Flags
ifeq ($(DEBUG),yes)
  CFLAGS += -g -DDEBUG
  LDFLAGS  += -g
endif

# Optimization Flags
ifeq ($(OPTIMIZE),yes)
  CFLAGS += -O3
endif
#===============================================================================
# Targets to Build
#===============================================================================

$(program): $(obj) Makefile
	$(CC) $(obj) -o $@ $(LDFLAGS)

%.o: %.mlu reference.h Makefile
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -rf $(program) $(obj)

run: $(program)
	$(LAUNCHER) ./$(program) 256 256 256 100 1
	$(LAUNCHER) ./$(program) 512 512 512 100 1
	$(LAUNCHER) ./$(program) 1024 1024 1024 100 0
	$(LAUNCHER) ./$(program) 4096 4096 4096 100 0