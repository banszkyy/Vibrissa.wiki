# Other Features

Some features that are exists in some languages.

## Extension functions

You can define an extension function as follows:

```cs
i32 add(this i32 a, i32 b) {
  return a + b;
}
```

If the first parameter defined with the `this` modifier, the function can be called like this:

```cs
i32 sum = 57.add(2);
```

You can also call an extension function in a normal way:

```cs
i32 sum = add(57, 2);
```

## Constructors

You can define a constructor for a struct like this:

```cs
struct Point
{
  i32 x;
  i32 y;

  Point(i32 x, i32 y)
  {
    this.x = x;
    this.y = y;
  }
}
```

And use it like this:

```cs
Point point = new Point(37, 81);
```

Note that if you don't put the parentheses here,
you just initialize a value without calling a constructor.

You can think of a constructor like this:

```cs
Point point = new Point; // Initializing with zeros
ctor(point, 37, 81); // Calling the corresponding constructor
```

You can also define multiple constructors for different kind of types:

```cs
struct Point
{
  i32 x;
  i32 y;

  Point(i32 x, i32 y)
  {
    this.x = x;
    this.y = y;
  }

  Point*(i32 x, i32 y)
  {
    this.x = x;
    this.y = y;
  }
}
```

And use them like this:

```cs
Point point1 = new Point(37, 81); // This is on the stack
Point* point2 = new Point*(37, 81); // This is on the heap
```

If there is one constructor defined, that will be used whatever type you want to allocate.

```cs
struct Point
{
  i32 x;
  i32 y;

  Point(i32 x, i32 y)
  {
    this.x = x;
    this.y = y;
  }
}

// These two will call the same constructor
Point point1 = new Point(37, 81);
Point* point2 = new Point*(37, 81);
```

## Destructors

You can also define a deconstructor for a struct like this:

```cs
struct List
{
  i32[]* _ptr;

  destructor()
  {
    delete this._ptr;
  }
}
```

The destructor called before deallocating the object.

## Index getters & setters

You can define a custom indexer for a struct like this:

```cs
struct List
{
  i32[]* _ptr;

  i32 indexer_get(i32 index)
  {
    return this._ptr[index];
  }

  void indexer_set(i32 index, i32 value)
  {
    this._ptr[index] = value;
  }
}
```

And use it like this:

```cs
// This is on the stack
List list1 = new List;
list1[4] = 7;
int v = list1[4];

// This is on the heap
List* list2 = new List*;
list2[4] = 7;
int v = list2[4];
```
