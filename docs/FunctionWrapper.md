# FunctionWrapper.hpp

## NumpyArrayRef
### Constructor
Attributes are initialized and we use `Py_INCREF`.
- `arr` is a pointer to a NumPy array that already exists in Python.
- `take_ownership` is the way of saying *I want this `NumpyArrayRef` to be responsible of this array.
- if `take_ownership` is true, construction calls `Py_INCREF`. This way now `NumpyArrayRef` claims ownership. This tells python: *Python, I have a new reference to this array. Don't delete it until I'm done.*
Without `Py_INCREF`, python might delete the array while the struct still has a pointer to it, which could cause a crash.

```cpp
    explicit NumpyArrayRef(PyArrayObject* arr, bool take_ownership = true) 
        : array(arr), owns_data(take_ownership) {
        if (take_ownership) {
            Py_INCREF(arr);
        }
    }
```

### Destructor
```cpp
    ~NumpyArrayRef() {
        if (owns_data && array) {
Py_DECREF(array);
        }
    }
```
- If it own the array, it decreases the reference count.
- It the count reaches zero, python will free the array.

### Copying is disabled
```cpp
    // No copy constructor - prevent accidental copying
    NumpyArrayRef(const NumpyArrayRef&) = delete;
    NumpyArrayRef& operator=(const NumpyArrayRef&) = delete;
```
This means:
```
NumpyArrayRef a = b; // ❌ copying
a = b; // ❌ copying
```

#### Why disable copying?
Because copying would mean two objects think they own the same Python array.

This could lead to:
- **double Py_DECREF** -> Python freeing memory twice -> crash.
- Accidental premature deletion of the array.

### Moving is allowed (ownership transfer)
Now look at the move constructor:
```cpp
    // Move constructor and assignment
    NumpyArrayRef(NumpyArrayRef&& other) noexcept
        : array(other.array), owns_data(other.owns_data) {
        other.array = nullptr;
        other.owns_data = false;
    }
```
1. **Steals** the array pointer `other`.
2. Turns `other` into an empty holder so it no longer owns anything.

Think it as:
- You take the contents of the box (`array`).
- You leave the old box empty so it doesn't accidentally throw the content away when it's destroyed.

### Move assignment operator
```cpp
    NumpyArrayRef& operator=(NumpyArrayRef&& other) noexcept {
        if (this != &other) {
            if (owns_data && array) {
                Py_DECREF(array);
            }
            array = other.array;
            owns_data = other.owns_data;
            other.array = nullptr;
            other.owns_data = false;
        }
        return *this;
    }
```

This is used when you do:
```
a = std::move(b);
```
#### What it does:
1. If `a` currently owns and array, it releases it (`Py_DECREF`).
2. It **takes ownership** of `b`'s array.
3. It **empties** `b`, so it won't touch the array anymore.


### Give Pointer to the raw data
Gives a pointer to the raw data inside the NumPy array.
```cpp
    template<typename T>
    T* data() const {
        return static_cast<T*>(PyArray_DATA(array));
    }
```
`PyArray_DATA` returns a void* pointer to those numbers. Gives a raw pointer to the first element. But it's a **void pointer**, whichs means: "I point to something, but I don't know the type.".
So you cast it to the type you want:
```
static_cast<T*>(...)
```

#### Fast C++ loops over a Numpy Array
```
double* d = ref.data<double>();
for (int i = 0; i < ref.size(); i++) {
    d[i] *= 2.0;   // double every element
}
```
Which is much faster thatn accessing elements through the Python API.

#### Writing into the Numpy array from C++
```
float* out = ref.data<float>();
for (int i = 0; i < ref.size(); i++) {
    out[i] = std::sin(i * 0.1);
}
```

This modifies the NumpyArray in place, visible to Python inmediately.

### What is `std::function<Ret(Args...)>`?
**C++ object that store ANY callable** that matches this signature:
```
Ret(Args...)
```
So we can have something like this:
```
std::function<int(double, int)> f;
```
Which means: "`f` can hold ANY function that takes (double, int) and returns int".

Function can be:
- normal function
- lambda
- functor (object with operator())
- member function (with `std::bind`)
- another std::function


## FunctionWrapper
### Convert Arg
- Python passes arguments as `PyObject*`.
- Your C++ function wants real **C++ types** like:
    - int
    - double
    - `std::vector<double>`
    - `NumpyArrayRef`

`convert_arg` is the the translator.

It takes a generic Python object (`PyObject*`) and converts it into the exact **C++ type** your function expects.

Then *Given a python object, convert it into a c++ object of type `T`*.

#### Step 1: Normalize the type (`std::decay_t`)
```
using U = std::decay_t<T>;
```
What this does (simple terms):
- `int` -> `int`
- `const int&` -> `int`
- `double&&` -> `double`

This line cleans up the type so comparisons are easier.

#### Step 2: Compile-time type checking (`if constexpr`)
```
if constexpr (std::is_same_v<U, int>) {
```
`if constexpr` is checked at *compile time*, not runtime.

That means:
- Only one branch exists in the compiled program
- All other branches are ignored completely

Therefore this function behaves like multuple specialized versions, one per type.



### Functor Example
A functor is an object that acts like a function because it defines:
```cpp
T operator() (Args...);
```
Example:
```cpp
struct Scaler {
    int factor;
    int operator() (double x, int y) const {
        return x * factor + y;
    }
};
```
You use it likea a function:
```
Scaler s{3};
int result = s(2.0, 5);
```
And if stored in `std::function`:
```cpp
std::function<int(double, int)> f = Scaler{3};
int result = f(2.0, 5);
```

### Execute bound member function
```cpp
struct Obj {
    int mult(double x, int y) {
        return x*y;
    }
};
Obj o;
std::function<int(double, int)> f = 
    std::bind(&Obj::mult, &o, std::placeholders::_1, std::placeholders::_2);
```

How do you execute it?
```cpp
int result = f(3.0, 4);
```
