## 概要

我们肯定听过“python一切皆对象"这句话，python能做到任何内容的替换，比如替换函数、模块替换等

实际上能做到这一切的原因是因为python在C层就是一个个内存地址，替换函数、模块其实就是把指针指向另一个内存地址


## 一、CPython的基类-PyObject

### 1、PyObject结构体
注意python是完全用C实现的，没有任何C++，这意味着CPython没有我们熟知的面向对象

那标题说的“CPython的基类”究竟是什么意思？

CPython虽然没有面向对象，但它利用`结构体`手工实现了面向对象，python脚本的基类是 `object` 就对应 CPython的基类则是 `PyObject` 结构体

直接看代码：

```C
typedef struct _object {
    Py_ssize_t ob_refcnt;
    struct _typeobject *ob_type;
} PyObject;
```

就两个字段

- ob_refcnt 用于记录引用计数（即有多少个地方在引用这个结构体变量，用于GC）
- ob_type 则是指向另一个结构体的指针，它是用来指定一个"对象类型的类型对象"，这是CPython的核心结构体，整个框架都依赖它来运作

### 2、_typeobject 结构体

我们来看看源码里这个结构体长什么样子

```C
typedef struct _typeobject {
    PyObject_VAR_HEAD
    const char *tp_name; /* For printing, in format "<module>.<name>" */
    Py_ssize_t tp_basicsize, tp_itemsize; /* For allocation */

    /* Methods to implement standard operations */

    destructor tp_dealloc;
    printfunc tp_print;
    getattrfunc tp_getattr;
    setattrfunc tp_setattr;
    PyAsyncMethods *tp_as_async; /* formerly known as tp_compare (Python 2)
                                    or tp_reserved (Python 3) */
    reprfunc tp_repr;

    /* Method suites for standard classes */

    PyNumberMethods *tp_as_number;
    PySequenceMethods *tp_as_sequence;
    PyMappingMethods *tp_as_mapping;

    /* More standard operations (here for binary compatibility) */

    hashfunc tp_hash;
    ternaryfunc tp_call;
    reprfunc tp_str;
    getattrofunc tp_getattro;
    setattrofunc tp_setattro;

    /* Functions to access object as input/output buffer */
    PyBufferProcs *tp_as_buffer;

    /* Flags to define presence of optional/expanded features */
    unsigned long tp_flags;

    const char *tp_doc; /* Documentation string */

    /* Assigned meaning in release 2.0 */
    /* call function for all accessible objects */
    traverseproc tp_traverse;

    /* delete references to contained objects */
    inquiry tp_clear;

    /* Assigned meaning in release 2.1 */
    /* rich comparisons */
    richcmpfunc tp_richcompare;

    /* weak reference enabler */
    Py_ssize_t tp_weaklistoffset;

    /* Iterators */
    getiterfunc tp_iter;
    iternextfunc tp_iternext;

    /* Attribute descriptor and subclassing stuff */
    struct PyMethodDef *tp_methods;
    struct PyMemberDef *tp_members;
    struct PyGetSetDef *tp_getset;
    struct _typeobject *tp_base;
    PyObject *tp_dict;
    descrgetfunc tp_descr_get;
    descrsetfunc tp_descr_set;
    Py_ssize_t tp_dictoffset;
    initproc tp_init;
    allocfunc tp_alloc;
    newfunc tp_new;
    freefunc tp_free; /* Low-level free-memory routine */
    inquiry tp_is_gc; /* For PyObject_IS_GC */
    PyObject *tp_bases;
    PyObject *tp_mro; /* method resolution order */
    PyObject *tp_cache;
    PyObject *tp_subclasses;
    PyObject *tp_weaklist;
    destructor tp_del;

    /* Type attribute cache version tag. Added in version 2.6 */
    unsigned int tp_version_tag;

    destructor tp_finalize;
} PyTypeObject;
```

很长~看着很唬人，实际上它就是干一件事：记录一个类型的信息、以及行为

以`list`为例，挑几个的变量来看


#### 2.1、 const char *tp_name

指这个类型的名字，比如 `int、long、list` 等

我们尝试 `list` 的类型为 `list666`

![alt text](image-1.png)


#### 2.2、(reprfunc)list_repr

这个函数名字是不是似曾相识？
我们日常业务为了方便打印信息，通常都会重写 __repr__ 函数，其实就是把自己 `list_repr` 指向自己写的函数
注意这里说的是**指向**，意思是 `list_repr` 的类型是函数指针（具体函数指针请自己了解，不在本文说明范围）

简单修改逻辑验证看看
![alt text](image.png)

#### 2.3、Py_ssize_t tp_basicsize
代表这个`类型对象`的大小
修改前：
![alt text](image-2.png)

修改后：
![alt text](image-3.png)

---

通过以上3个例子得知，所有类型的信息都记录在这个结构体变量里


注意这里说的是`结构体变量`，它是**全局变量**，意思是python虚拟机运行起来后就已经生成好了，所以本文最开始说的"对象类型的类型对象"，是一个实实在在变量

有点拗口，对应到python里即 `list` 自己也是个变量



### 3、ob_refcnt 与引用计数

回到 PyObject 的另一个字段：

```C
Py_ssize_t ob_refcnt;
```

它记录"有多少个指针指向我"。

### 3.1、两个核心宏

```C
#define Py_INCREF(op) (                         \
    _Py_INC_REFTOTAL  _Py_REF_DEBUG_COMMA       \
    ((PyObject *)(op))->ob_refcnt++)

#define Py_DECREF(op)                                   \
    do {                                                \
        PyObject *_py_decref_tmp = (PyObject *)(op);    \
        if (_Py_DEC_REFTOTAL  _Py_REF_DEBUG_COMMA       \
        --(_py_decref_tmp)->ob_refcnt != 0)             \
            _Py_CHECK_REFCNT(_py_decref_tmp)            \
        else                                            \
            _Py_Dealloc(_py_decref_tmp);                \
    } while (0)
```

去掉调试用的部分，逻辑只有两句话：

- `Py_INCREF(op)`：`ob_refcnt++`
- `Py_DECREF(op)`：`ob_refcnt--`，减到 **0** 就调用 `_Py_Dealloc(op)` 销毁对象

### 3.2、什么时候增减

**增加**：

- 赋给变量
- 作为函数参数传递
- 放进容器（列表、字典……）
- 设置成属性

**减少**：

- 变量被重新赋值
- `del`
- 函数返回，局部变量销毁
- 容器销毁

### 3.3、Python 层验证

```python
import sys

x = [1, 2, 3]
print(sys.getrefcount(x))   # 2

y = x
print(sys.getrefcount(x))   # 3

del y
print(sys.getrefcount(x))   # 2
```

`getrefcount` 本身会临时持有一次引用，所以显示值总比真实值大 1。

### 3.4、引用计数解决不了的问题

```python
a = []
b = []
a.append(b)     # a 引用 b
b.append(a)     # b 引用 a

del a, b
```

删除变量后，两个列表互相引用，各自的 `ob_refcnt` 都是 1，永远减不到 0 —— 内存泄漏。

这就是 CPython 还需要**垃圾回收**（GC）的原因：定期扫描并回收循环引用。对应 `Modules/gcmodule.c`。




## 二、定长对象和变长对象

先看变长对象的结构体长什么样子
![alt text](image-5.png)

它其实就是python的基石再额外加个代表数量的变量

“定长/变长”指的是对象本身在堆上分配多大内存，注意这里和内容能不能修改是两码事
比如：
- dict是定长，但可以往里面塞东西
- tuple是变长，但创建后不能往里面塞东西


| Python 类型 | C 结构体 | `tp_itemsize` | 对象本体 | 元素/内容在哪 |
|---|---|---|---|---|
| `float` | `PyFloatObject` | 0 | 固定 24 字节 | 字段 `ob_fval` 内嵌 |
| `dict` | `PyDictObject` | 0 | 固定 48 字节 | 外部哈希表 |
| `list` | `PyListObject` | **0** | 固定 40 字节 | 外部指针数组 |
| `tuple` | `PyTupleObject` | 8 | `24 + 8 × 元素数` | 柔性数组内嵌 |
| `int` | `PyLongObject` | 4 | `24 + 4 × digit 数` | 柔性数组内嵌 |
| `str` | `PyUnicodeObject` | 0（特殊） | 按编码长度单独算 | 紧凑内嵌 |

可以简单理解为每个定长对象创建出来后的内存大小都是相同的，而变长对象不一样

了解这个有什么用？主要有3个方面

### 1、解释你天天见到的 Python 行为
一旦掌握了「对象本体」和「元素存放位置」这两个概念，很多现象就不用死记了：

| 你见过的现象 | 用定长/变长解释 |
|---|---|
| `len(list)` / `len(tuple)` 是 O(1) | 长度直接存在 `ob_size` 里，不用数 |
| `list.append()` 均摊 O(1) | 对象本体不动，只扩容外部指针数组 |
| `tuple` 不能 `append` | 元素内嵌在对象后，分配时大小就固定了 |
| `tuple` 比 `list` 省内存 | tuple 没有 `allocated` 冗余，也没有外部数组头 |
| `a = [0] * 1000000` 很快、内存不大 | 数组里存的是**指针**，100 万个槽复制的是同一个 int 的地址 |
| 大整数比小整数占更多内存 | `int` 的 `ob_size` 随 `digit` 位数增长 |
| `dict` 塞再多键值，对象头大小不变 | 定长头 + 外部哈希表 |
| `d = {}; d[1] = 2` 能修改，但 tuple 不能 | **可变性**与**定长/变长**是两回事 |

### 2、它是读源码的通用方法
往后阅读 `list、dict、tuple、int` 源码时，几乎每个文件都要先回答三个问题
- 结构体长什么样？
- ob_size 表示什么？
- tp_itemsize 是多少？

例如 Include/listobject.h 里的长度宏：
![alt text](image-6.png)

Py_SIZE 就是强转成 PyVarObject* 去读 ob_size。tuple 的 PyTuple_GET_SIZE、int 的位数计算、list_resize 里的容量判断，全都依赖这个字段。

以后每学一个新类型，第一件事都是看它的对象头，以及 ob_size 的含义。 这正是“基础”的意义。


### 3、真实写代码时的实际影响
- C 扩展/自定义类型：把 tp_basicsize、tp_itemsize 设错，轻则大小算错，重则越界写坏内存；定长用 PyObject_New，变长用 PyObject_NewVar，选错就是 bug。

- 内存分析：sys.getsizeof(list) 只算对象头和外部数组，不算元素本身；[big_int] * 1000 的 getsizeof 很小，因为 1000 个位置放的是同一个对象的地址。要准确分析内存，就必须知道指针和对象的区别。

- 性能取舍：确定不再变化的数据用 tuple（内嵌、紧凑、可哈希），需要频繁增删的用 list（分离、可扩容）。

- 理解“不可变”的边界：tuple 不可变，但 tuple 里装 list 时，list 的内容仍可改；定长不等于不可变，不可变也不等于内部所有东西都不能动。

本文是第一章，在这里讲这么多概念性的东西其实大家也肯定迷迷糊糊，也不用死记硬背。只是有个先入为主，等后续看其他源码了解后再回过头来自然就理解其中含义了


## 三、python一切皆对象

“python一切皆对象”这句话怎么解释？从源码出发

我们先看PyTypeObject的第一行PyObject_VAR_HEAD，它是个宏，展开来看

```C
#define PyObject_VAR_HEAD      PyVarObject ob_base;
```

`PyVarObject` 又是什么？

```C
typedef struct {
    PyObject ob_base;
    Py_ssize_t ob_size; /* Number of items in variable part */
} PyVarObject;
```

把两层宏都展开，PyTypeObject 真实的开头是这样的：

```C
typedef struct _typeobject {
    struct {
        Py_ssize_t ob_refcnt;
        struct _typeobject *ob_type;
    } ob_base;              // ← 这就是 PyObject
    Py_ssize_t ob_size;     // ← 变长对象的元素个数
    const char *tp_name;
    /* ... 剩下的字段 ... */
} PyTypeObject;
```

**PyTypeObject 的第一个字段，就是一个 PyObject。**

---

再看看其他结构体：

![alt text](image-4.png)

它返回也是PyObject


在 C 里，把父结构体放在子结构体的第一个位置，就实现了继承 —— 因为结构体首地址相同，指针可以安全互转。所以：

> PyTypeObject 继承自 PyObject，也就是说，**类型对象本身也是一个对象**。

这就是"一切皆对象"在源码层面的依据。

---

### 3.1、type 的自举

在 Python 里验证：

```python
>>> type(1)
<class 'int'>
>>> type(list)
<class 'type'>
>>> type(type)
<class 'type'>
```

最后一行值得多看两眼：`type` 的类型是 `type` 自己。

源码里 `PyType_Type` 的初始化（Objects/typeobject.c）：

```C
PyTypeObject PyType_Type = {
    PyVarObject_HEAD_INIT(&PyType_Type, 0)
    "type",                                     /* tp_name */
    sizeof(PyHeapTypeObject),                   /* tp_basicsize */
    ...
};
```

`PyVarObject_HEAD_INIT` 展开后，把自己的地址填进了自己的 `ob_type`。这就是**自举（bootstrap）**：解释器启动时，`type` 指向自己。

### 3.2、类型可以像普通对象一样使用

既然类型也是对象，它就能赋值、传参、放进容器：

```python
>>> classes = [int, list, dict]
>>> for cls in classes:
...     print(cls.__name__, type(cls))
int <class 'type'>
list <class 'type'>
dict <class 'type'>
```

不需要任何特殊语法来操作"类型" —— 它就是一个普通的 PyObject 指针。

### 3.3、变量不是对象

需要澄清一个容易混淆的点：

```python
>>> a = [1, 2, 3]
>>> b = a
>>> a is b
True
```

`b = a` 不是复制列表，而是让 `b` 也指向同一个对象。在 C 层面，这就是一次指针赋值。

Python 里的"变量"在 C 里没有对应的实体，它只是名字到 PyObject 的映射。真正的实体从来只有对象。

这也解释了为什么 Python 的赋值永远是常数时间 —— 它只复制了一个指针。

---
