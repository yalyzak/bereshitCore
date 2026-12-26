# Bereshit

Bereshit is a 3D physics and simulation engine written in Python with a C++ core (`bereshitCore`).

## Installation

### Prerequisites

- Git
- Python 3 and pip

### 1. Clone the main repository

```bash
git clone https://github.com/yalyzak/bereshit.git
cd bereshit
```

### 2. Clone the C++ core

From inside the `bereshit` directory, run:

```bash
git clone https://github.com/yalyzak/bereshitCore.git
cd bereshitCore
```

Your directory structure should now look like this:

```text
bereshit/
├── requirements.txt
└── bereshitCore/
    └── requirements.txt
```

### 3. Install the dependencies

From the root of the `bereshit` repository, install the requirements for both repositories:

```bash
python -m pip install -r bereshitCore/requirements.txt
```

It is recommended to use a Python virtual environment before installing the dependencies.

From the root of the `bereshit` repository, compile bereshitCore:

### 4. compile with cmake

```bash
for /f "delims=" %i in ('python -m pybind11 --cmakedir') do cmake -S bereshitCore -B bereshitCore/build_python -DBUILD_PYTHON=ON "-Dpybind11_DIR=%i" && cmake --build bereshitCore/build_python --config Release
```

## Repositories

- [Bereshit](https://github.com/yalyzak/bereshit)
- [BereshitCore](https://github.com/yalyzak/bereshitCore)
