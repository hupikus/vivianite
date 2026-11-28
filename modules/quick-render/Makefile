NAME="$(OUTPUT_DIR)/module.so"
CXX ?= g++

CXX_SRC = render.cpp
CXX_INCLUDE = -I"$(INCLUDE_VIVIANITE_H)" -I/usr/include/GL/

.PHONY: all clean
all: $(NAME)
$(NAME): $(CXX_SRC)
	$(CXX) -fPIC -shared $(CXX_INCLUDE) $(CXX_SRC) -o $(NAME)

clean:
	rm $(NAME)
