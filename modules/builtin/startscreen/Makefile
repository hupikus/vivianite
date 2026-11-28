NAME="$(OUTPUT_DIR)/module.so"
CXX ?= g++

CXX_SRC = startscreen.cpp
CXX_INCLUDE = -I"$(INCLUDE_VIVIANITE_H)" -I/usr/include/GL/
PKG_LIBS = $(shell pkg-config --cflags-only-I freetype2)

.PHONY: all clean
all: $(NAME)
$(NAME): $(CXX_SRC)
	$(CXX) -fPIC -shared $(CXX_INCLUDE) $(CXX_LINK) $(PKG_LIBS) $(CXX_SRC) -o $(NAME)

clean:
	rm $(NAME)
