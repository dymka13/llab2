CXX = g++
CXXFLAGS = -Iinclude -Wall -Wextra -std=c++17

LIB = libcalculator.a
OBJ = calculator.o

all: $(LIB) app

$(LIB): src/calculator.cpp
	$(CXX) $(CXXFLAGS) -c src/calculator.cpp
	ar rcs $(LIB) $(OBJ)

app: src/main.cpp $(LIB)
	$(CXX) $(CXXFLAGS) src/main.cpp -L. -lcalculator -o app

clean:
	rm -f *.o *.a app
