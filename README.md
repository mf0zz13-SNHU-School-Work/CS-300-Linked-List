# Bid Management with a Singly Linked List

**Status:** Supporting CS-300 lab. This academic C++ project demonstrates a custom linked list and currently needs removal-edge-case fixes before reuse.

The program stores bid records in a singly linked list with explicit head and tail pointers. Its console menu can enter one bid, load bids from a CSV file, display the list, find a bid, and remove a bid.

## Implemented behavior

- Models each bid with an ID, title, fund, and amount.
- Appends records in constant time by maintaining a tail pointer.
- Includes prepend, traversal, linear search, removal, and size operations.
- Loads the supplied eBid data through the course CSV parser.
- Measures load and lookup time with the C runtime clock.
- Accepts an optional CSV path and lookup ID as command-line arguments.

## Complexity

| Operation | Cost |
| --- | --- |
| Append with the tail pointer | O(1) |
| Prepend | O(1) |
| Search by bid ID | O(n) |
| Remove by bid ID | O(n) |
| Display all bids | O(n) |

The list preserves insertion order and does not provide the ordered lookup behavior of a tree or the typical constant-time lookup of a well-distributed hash table.

## Repository layout

- [LinkedList.cpp](./Linked_List/LinkedList.cpp) — list implementation, CSV loading, and console menu
- [CSVparser.cpp](./Linked_List/CSVparser.cpp) and [CSVparser.hpp](./Linked_List/CSVparser.hpp) — course CSV-parser support
- [eBid_Monthly_Sales.csv](./Linked_List/eBid_Monthly_Sales.csv) — sample input
- [Linked_List.sln](./Linked_List/Linked_List.sln) — Visual Studio solution

## Build and run

The committed project targets the Visual Studio v143 toolset and Windows 10 SDK.

1. Install Visual Studio 2022 with the **Desktop development with C++** workload.
2. Open [Linked_List.sln](./Linked_List/Linked_List.sln).
3. Build the x64 Debug configuration.
4. Run with the working directory set to the data folder, or pass a CSV path and optional bid ID to the executable.

The default lookup ID is `98109`. This documentation is based on source inspection; no fresh compile, automated test, or runtime result is claimed.

## Known limitations

- There is no automated test suite.
- Removing an ID that is not present can dereference a null next pointer.
- Removal unlinks nodes without deleting them and does not update the tail when the final node is removed.
- CSV parsing assumes the supplied dataset's column layout.
- Generated Visual Studio files and build outputs are currently tracked.

## Academic context

This repository contains work completed for SNHU CS-300. The source identifies Michael Foster as the author and SNHU COCE as the copyright holder. Course scaffolding includes the CSV parser, project structure, and data files.

See the [canonical CS-300 course planner and reflection](https://github.com/mf0zz13-SNHU-School-Work/CS-300-Reflection) for the final project and broader comparison of data structures.
