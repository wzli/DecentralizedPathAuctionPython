# DecentralizedPathAuctionPython

`decentralized_path_auction_python` provides [pybind11](https://github.com/pybind/pybind11) Python bindings for the C++ [`DecentralizedPathAuction`](https://github.com/wzli/DecentralizedPathAuction) library, packaged as a [catkin](https://wiki.ros.org/catkin) package.

## Overview

The compiled extension module `bindings` (`src/bindings.cpp`) is re-exported from the top-level Python package (`src/decentralized_path_auction_python/__init__.py` via `from .bindings import *`). It exposes 3D points, graph/R-tree nodes, visits, `PathSearch`, `PathSync`, opaque C++ container bindings, and supporting enums and constants.

### API Summary

All symbols below are defined in [`src/bindings.cpp`](src/bindings.cpp) and available directly under `decentralized_path_auction_python`.

| Symbol | Kind | Bound Signatures / Members |
| --- | --- | --- |
| `FLT_MAX` | Constant | C++ `FLT_MAX` float limit |
| `Nodes` | Container (`bind_vector`) | Opaque vector binding for `Nodes` (accepts sequences of `Node`, supports `len`, indexing, `append`, etc.) |
| `Path` | Container (`bind_vector`) | Opaque vector binding for `Path` (sequence of `Visit`); defines `__str__()` |
| `Paths` | Container (`bind_map`) | Opaque map binding for `PathSync::Paths` (`agent_id` → `PathSync.PathInfo`) |
| `Point` | Class | `Point(x=0, y=0, z=0)`; read/write properties `x`, `y`, `z`; `tup()`, `__str__()` |
| `Node` | Class | `Node(position, state=Node.DEFAULT, edges=Nodes())`; read-only `position`; read/write `state`, `edges`; read/write `custom_data` (`size_t`) |
| `Node.State` | Enum | `DEFAULT`, `NO_FALLBACK`, `NO_PARKING`, `NO_STOPPING`, `DISABLED`, `DELETED` (values also exported onto `Node`) |
| `Visit` | Class | `Visit(node, price=0, duration=0, base_price=0, cost_estimate=0, time_estimate=0)`; read/write `node`, `price`, `duration`, `base_price`, `cost_estimate`, `time_estimate` |
| `NodeRTree` | Class | `NodeRTree()`; `insertNode(node)`, `removeNode(node)`, `clearNodes()`, `findNode(position)`, `findNearestNode(position, criterion)`, `findAnyNode(criterion)`, `containsNode(node)` |
| `Graph` | Class (inherits `NodeRTree`) | `Graph()`; `clearNodes()`, `insertNode(position)`, `removeNode(node)` (overloaded for `Node` and `Point`; both overloads use keyword name `node`) |
| `PathSearch` | Class | `PathSearch(config)`; `getConfig()` (returns reference), `getDestinations()`, `setDestinations(destinations, duration=FLT_MAX)`, `selectSource(sources)`, `iterate(path, iterations=0)`, `iterate(path, iterations, fallback_cost)`, `resetCostEstimates()` |
| `PathSearch.Config` | Class | `Config(agent_id, cost_limit=FLT_MAX, price_increment=1, time_exchange_rate=1, travel_time=PathSearch::travelDistance)`; read/write `agent_id`, `cost_limit`, `price_increment`, `time_exchange_rate`, `travel_time`; `validate()` |
| `PathSearch.Error` | Enum | `SUCCESS`, `FALLBACK_DIVERTED`, `COST_LIMIT_EXCEEDED`, `ITERATIONS_REACHED`, `PATH_EXTENDED`, `PATH_CONTRACTED`, `DESTINATION_DURATION_NEGATIVE`, `DESTINATION_NODE_INVALID`, `DESTINATION_NODE_NO_PARKING`, `DESTINATION_NODE_DUPLICATED`, `SOURCE_NODE_NOT_PROVIDED`, `SOURCE_NODE_INVALID`, `SOURCE_NODE_DISABLED`, `SOURCE_NODE_PRICE_INFINITE`, `CONFIG_AGENT_ID_EMPTY`, `CONFIG_COST_LIMIT_NON_POSITIVE`, `CONFIG_PRICE_INCREMENT_NON_POSITIVE`, `CONFIG_TIME_EXCHANGE_RATE_NON_POSITIVE`, `CONFIG_TRAVEL_TIME_MISSING` (values also exported onto `PathSearch`) |
| `PathSync` | Class | `PathSync()`; `updatePath(agent_id, path, path_id)`, `updateProgress(agent_id, progress_min, progress_max, path_id)`, `removePath(agent_id)`, `clearPaths()`, `getPaths()` (returns reference), `checkWaitStatus(agent_id)`, `__str__()` |
| `PathSync.PathInfo` | Class | `PathInfo(path, path_id=0, progress_min=0, progress_max=0)`; read/write `path`, `path_id`, `progress_min`, `progress_max` |
| `PathSync.WaitStatus` | Class | `WaitStatus(error, blocked_progress, remaining_duration)`; read/write `error`, `blocked_progress`, `remaining_duration`; `__str__()` |
| `PathSync.Error` | Enum | `SUCCESS`, `REMAINING_DURATION_INFINITE`, `SOURCE_NODE_OUTBID`, `DESTINATION_NODE_NO_PARKING`, `VISIT_NODE_INVALID`, `VISIT_NODE_DISABLED`, `VISIT_DURATION_NEGATIVE`, `VISIT_PRICE_ALREADY_EXIST`, `VISIT_PRICE_LESS_THAN_START_PRICE`, `VISIT_BID_ALREADY_REMOVED`, `PATH_EMPTY`, `PATH_VISIT_DUPLICATED`, `PATH_CAUSES_CYCLE`, `PATH_ID_STALE`, `PATH_ID_MISMATCH`, `AGENT_ID_EMPTY`, `AGENT_ID_NOT_FOUND`, `PROGRESS_DECREASE_DENIED`, `PROGRESS_EXCEED_PATH_SIZE`, `PROGRESS_MIN_EXCEED_MAX`, `PROGRESS_RANGE_CONFLICT` (values also exported onto `PathSync`) |

> Note: `Node.auction` and `Node.validate` are present as commented-out lines in [`src/bindings.cpp`](src/bindings.cpp) and are not currently exposed to Python.

## Requirements

Declared in [`CMakeLists.txt`](CMakeLists.txt), [`package.xml`](package.xml), and [`setup.py`](setup.py):

- **CMake** >= 3.16 and a **C++17** compiler
- **catkin** (`<buildtool_depend>catkin</buildtool_depend>`, `catkin_pkg` for `setup.py`)
- **pybind11** via `pybind11_catkin`
- **`decentralized_path_auction`** ([`wzli/DecentralizedPathAuction`](https://github.com/wzli/DecentralizedPathAuction))
- **Python** with development libraries (`find_package(PythonLibs REQUIRED)`); no specific Python version is pinned in this repository (`setup.py` imports `distutils.core`)
- **nose** (`catkin_add_nosetests(test)`) when building/running tests with `CATKIN_ENABLE_TESTING`

## Build & Run

Clone this repository along with its catkin dependencies (`decentralized_path_auction` and `pybind11_catkin`) into the `src/` directory of a catkin workspace, then build and source the workspace:

```bash
# Using catkin_tools
catkin build decentralized_path_auction_python
source devel/setup.bash
```

Or with `catkin_make`:

```bash
catkin_make --pkg decentralized_path_auction_python
source devel/setup.bash
```

`CMakeLists.txt` compiles `src/bindings.cpp` via `pybind11_add_module(bindings src/bindings.cpp)`, outputs the shared library into `${CATKIN_DEVEL_PREFIX}/${CATKIN_PACKAGE_PYTHON_DESTINATION}`, installs it to `${PYTHON_INSTALL_DIR}/decentralized_path_auction_python`, and uses `catkin_python_setup()` to install the Python package from `src/`.

Once `devel/setup.bash` is sourced, import the package in Python:

```bash
python -c "import decentralized_path_auction_python"
```

## Usage

Minimal example based on [`test/test_bindings.py`](test/test_bindings.py):

```python
from decentralized_path_auction_python import (
    Graph,
    Nodes,
    Path,
    PathSearch,
    PathSync,
    Point,
    Visit,
)

# Build a linear graph of 10 nodes with bidirectional edges
graph = Graph()
nodes = [graph.insertNode(Point(0, 0, 0))]
for i in range(1, 10):
    node = graph.insertNode(Point(i, 0, 0))
    nodes[-1].edges.append(node)
    node.edges.append(nodes[-1])
    nodes.append(node)

# Configure and run path search from node 3 to node 7
config = PathSearch.Config("A")
path_search = PathSearch(config)
path_search.getConfig().price_increment = 2
assert path_search.setDestinations(Nodes([nodes[7]])) == PathSearch.Error.SUCCESS

path = Path([Visit(nodes[3])])
assert path_search.iterate(path, 100) == PathSearch.Error.SUCCESS
assert [visit.node.position.x for visit in path] == list(range(3, 8))

# Synchronize two agent paths and check wait status
path_a = Path([Visit(n, price=1) for n in nodes])
path_b = Path([Visit(n, price=2) for n in nodes[6:]])
path_sync = PathSync()
assert path_sync.updatePath("A", path_a, path_id=0) == PathSync.Error.SUCCESS
assert path_sync.updatePath("B", path_b, path_id=0) == PathSync.Error.SUCCESS
assert (
    path_sync.updateProgress("A", progress_min=2, progress_max=3, path_id=0)
    == PathSync.Error.SUCCESS
)

wait_a = path_sync.checkWaitStatus("A")
assert wait_a.error == PathSync.Error.SUCCESS
assert wait_a.blocked_progress == 6

wait_b = path_sync.checkWaitStatus("B")
assert wait_b.error == PathSync.Error.SUCCESS
assert wait_b.blocked_progress == 4

print(path_sync)
```

## Project Structure

| Path | Purpose |
| --- | --- |
| [`CMakeLists.txt`](CMakeLists.txt) | CMake/catkin build configuration (C++17, `pybind11_add_module`, install target, `catkin_add_nosetests`) |
| [`package.xml`](package.xml) | Catkin package manifest (format 3) declaring dependencies on `catkin`, `pybind11_catkin`, and `decentralized_path_auction` |
| [`setup.py`](setup.py) | `distutils` / `catkin_pkg` Python setup script for `decentralized_path_auction_python` |
| [`src/bindings.cpp`](src/bindings.cpp) | pybind11 module definition (`bindings`) and stream formatting helpers |
| [`src/decentralized_path_auction_python/__init__.py`](src/decentralized_path_auction_python/__init__.py) | Package entrypoint re-exporting all symbols from `.bindings` |
| [`test/test_bindings.py`](test/test_bindings.py) | `nose` unit tests (`test_point`, `test_graph`, `test_path_search`, `test_path_sync`) |
| [`README.md`](README.md) | Project documentation |

## Testing

Tests are registered via `catkin_add_nosetests(test)` in [`CMakeLists.txt`](CMakeLists.txt) when `CATKIN_ENABLE_TESTING` is enabled:

```bash
# Using catkin_tools
catkin test decentralized_path_auction_python

# Or using catkin_make
catkin_make run_tests_decentralized_path_auction_python
```

After building and sourcing `devel/setup.bash`, the test file can also be invoked directly with `nose`:

```bash
nosetests test/test_bindings.py
```

> Note: `test_path_sync` in [`test/test_bindings.py`](test/test_bindings.py) currently contains an unconditional `assert False` right after `print(path_sync)`, so running the full test suite will fail on `test_path_sync` on `master`.

## Related Repos

- [`wzli/DecentralizedPathAuction`](https://github.com/wzli/DecentralizedPathAuction) — C++ library wrapped by these bindings
- [`wzli/SwarmSim`](https://github.com/wzli/SwarmSim) — related simulation repository
