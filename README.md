# CS-244 Data Structures (C++)

Coursework from **2024 Summer** at **UW-Stout**.

C++ programs from a data structures course: stacks, queues, singly and
doubly linked lists, a custom linked list with iterators, file input and
output, and class design with the "rule of three" (copy constructor,
assignment operator, destructor).

## Contents

| Folder | Topic | Concepts practiced |
|--------|-------|--------------------|
| [`MessageEncoder/`](MessageEncoder) | Encode a letter using a stack | `std::stack`, string processing, file I/O |
| [`PlayerRecords/`](PlayerRecords) | Soccer player records from a file | Structs, `vector`, sorting with a comparator, reading and writing text files |
| [`ArrayStack/`](ArrayStack) | Template stack backed by a dynamic array | Templates, dynamic resizing (grow and shrink), rule of three |
| [`ArrayQueue/`](ArrayQueue) | Template queue backed by a circular array | Circular buffer, modular arithmetic, dynamic expansion, `operator<<` |
| [`LinkedLists/`](LinkedLists) | Singly and doubly linked lists | Template nodes, sentinel nodes, copy constructor and assignment, list operators |
| [`VehicleInventory/`](VehicleInventory) | Vehicle rental inventory | Custom doubly linked list with iterators, operator overloading, exceptions, recursion |
| [`Battleship/`](Battleship) | Console Battleship game | Classes with dynamic memory, composition, rule of three, random numbers |

## Project details

### MessageEncoder
Reads a multi-line message from the keyboard (press Enter twice to finish),
reverses every other word on each line, then uses a stack to write the lines
out in reverse order. The encoded result is printed and saved to
`encoded.txt`.

### PlayerRecords
Stores player data (name, rating, team, jersey number, goals scored) in a
text file, reads it back, sorts players by goals scored, and prints a
formatted report. Expects `players.txt` in the working directory, in groups
of five lines per player.

### ArrayStack
A generic stack that starts at 10 slots, grows by 25% when full, and shrinks
when it becomes less than half full. Includes a copy constructor, assignment
operator, and destructor.

### ArrayQueue
A generic queue stored in a circular array. `front` and `last` wrap around
using modular arithmetic, and the array grows by 25% when full. Includes
`printQueue()` and a stream insertion operator.

### LinkedLists
- **`SLinkedList.cpp`:** singly linked list with head and tail pointers,
  copy constructor, assignment operator, a count of how many times a value
  appears, and an intersection operator (`*`).
- **`DLinkedList.cpp`:** doubly linked list with header and trailer
  sentinel nodes, plus a test driver that checks copying and assignment.

### VehicleInventory
An inventory of vehicles stored in a custom doubly linked list
(`NodeList<T>`) with iterator support. Each `Vehicle` has its own list of
extra features. Supports printing all, available, and reserved vehicles,
reserving and returning vehicles (with exceptions for invalid or repeated
requests), searching by seat count, and saving to a file.
`vehicles.txt` is sample input data.

**Status: work in progress.** Sorting, ID checking, and loading from
`vehicles.txt` are not implemented yet.

### Battleship
A one-player console game on a 6x6 grid. The program places six ships at
random, and you enter `x y` coordinates until every ship is sunk. Results
are reported as Miss, Hit and sunk, or Already sunk.

## How to Run

Compile and run from each project folder using `g++` (C++17):

```bash
# MessageEncoder
cd MessageEncoder && g++ -std=c++17 app.cpp -o message_encoder && ./message_encoder

# PlayerRecords (expects players.txt in the working directory)
cd PlayerRecords && g++ -std=c++17 app.cpp -o player_records && ./player_records

# LinkedLists (SLinkedList compiles with g++; DLinkedList requires the template friend note below)
cd LinkedLists && g++ -std=c++17 SLinkedList.cpp -o slist && ./slist

# Battleship
cd Battleship && g++ -std=c++17 battleship.cpp game.cpp -o battleship && ./battleship

# VehicleInventory (work in progress; Project6_OldVersion.cpp has an earlier main())
cd VehicleInventory && g++ -std=c++17 impFile.cpp Project6_OldVersion.cpp -o vehicle_inventory && ./vehicle_inventory
```

> **Note on `ArrayStack/` and `ArrayQueue/`:** `ArrayStack/project5 pt 2.cpp` and `ArrayQueue/project5 pt3.cpp` contain the template class implementations without a `main()` driver. `ArrayQueue` and `LinkedLists/DLinkedList.cpp` also trigger the Visual Studio `friend` template error on GCC/Clang (see below).

## Compiler notes

- The code was written in **Visual Studio**. `ArrayQueue` and `DLinkedList`
  use a template `friend` declaration that reuses the class's own template
  parameter name. Visual Studio accepts this, but GCC and Clang reject it.
  Renaming the friend's parameter (for example `template <class U>`) fixes it.
- Text files created on Windows use CRLF line endings. A `.gitattributes`
  file in this repo normalizes them.

## Notes

- Program output files such as `original.txt`, `encoded.txt`, and
  `inventory.txt` are generated by the programs and are not committed.
- Starter code, test harnesses, and assignment text provided by the
  instructor are not included.

## Author

Christopher Medina
