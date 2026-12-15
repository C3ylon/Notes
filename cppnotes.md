# CPP_NOTES

输入输出流：`cin`,`cout`,`cerr`,`clog`。

***

cpp标准库头文件通常不带后缀。

***

标准输入与标准输出的文件重定向：在程序中使用cin与cout时，若使用命令行`foo.exe < infile > outfile`可以完成从infile文件读取数据并将数据输出到outfile文件。

***

类型`char`和类型`signed char`并不等同。`char`实际上表现为带符号或不带符号的形式由编译器决定。因此如果需要在算数表达式中使用`char`，则必须要明确指定是`signed char`还是`unsigned char`。

***

有符号类型数据的溢出是**未定义**的。

对于无符号类型变量，如果所赋值超出其表示范围:

+ 值为正数时：变量的值为所赋值对该无符号类型所能表示数值总数(2^N)取模后的余数。
+ 值为负数时：变量的值为所赋值按 Python 的形式对 2^N 取模的结果。

***

整数转换等级 (以下等级逐级递减)：

+ `long long`
+ `long`
+ `int`
+ `short`
+ `signed char`

无符号整数类型的等级等于其对应的有符号整数类型的等级。

`char`的等级等于`signed char`和`unsigned char`的等级。

当值`val`的类型`T`的整数转换等级低于`int`的整数转换等级时，在`val`参与基础计算时：

+ `int`可以表示`T`类型能取到的所有值时，`val`会被整型提升为`int`类型
+ `int`不可以表示`T`类型能取到的所有值时，`val`会被整型提升为`unsigned int`类型

***

无符号整数和有符号整数混合运算时 (逐条判断每条规则)：

+ 当无符号整数转换等级高于或等于有符号整数转换等级时，把有符号整数转换为该无符号整数类型
+ 当有符号整数类型可以表示无符号整数类型能取到的所有值时，把无符号整数转换为该有符号整数类型
+ 将无符号整数和有符号整数都转换为有符号整数类型对应的无符号类型

> 也可以理解为：
>
> + 当有符号类型能完全覆盖无符号类型的取值范围时，把无符号类型转换为该有符号类型计算（注意这种场景下不能发生溢出）
> + 其余情况选择二者之间具有更高整数转换等级的类型的无符号版本作为无符号类型和有符号类型需要转换到的公共类型，转换为公共类型之后再进行计算。

```C++
unsigned int a = 0xffffffff;
int b = 1;
auto c = a + b; // c 类型为 unsigned int，值为 0
long d = 1;
auto e = a + d;
// Linux 下 e 类型为 long(8 bytes)，值为4294967296
// Windows 下 e 类型为 unsigned long(4 bytes)，值为0
unsigned char f = 1;
unsigned char g = 0xff;
auto h = f + g;
// f 和 g 在相加时整型提升为 int 类型
// h 类型为 int，值为 256
enum E1 {
    e1a = 1,
    e1b = 0xffffffff
};
enum E2 {
    e2a = 1,
    e2b = 0x100000000
};
auto i = a + E1::e1a;
auto j = a + E2::e2a;
// i 类型为 unsigned int，值为 0
// Linux 下 j 类型为 long(8 bytes)，值为 4294967296
// Windows 下 j 类型为 long long(8 bytes)，值为 4294967296

```

***

1. 整型字面值：

    + **十进制**字面值对应 `int`, `long`, `long long`中可容纳值的最小宽度类型(不包含无符号版本)。
    + **八进制**和**十六进制**字面值对应`int`, `unsigned int`, `long`, `unsigned long`, `long long`, `unsigned long long`中可容纳值的最小宽度类型。

2. 浮点型字面值默认为`double`。表现为小数或以科学计数法表示的指数(指数部分用E或e分隔)。

   > 指定字面值的类型：
   >
   > + 整型: 加后缀`U`或`u`指定为`unsigned`，加后缀`L`或`l`指定可容纳值的最小宽度类型为`long`，加后缀`LL`或`ll`指定为`long long`。
   > + 浮点型: 加后缀`F`或`f`指定为`float`，加后缀`L`或`l`指定为`long double`。
   > + 字符型和字符串型: 加前缀`L`指定为`wchart_t`，加前缀`u8`指定编码为`utf-8`，类型仍为`char`。
   >
   >   加前缀`u`指定为`char16_t`表示Unicode 16字符，加前缀`U`指定为`char32_t`表示Unicode 32字符。

***

## 关于初始化

初始化不等同于赋值。初始化的含义是创建变量时赋予其一个初始值，而赋值的含义是把对象的当前值擦除，以一个新的值来替代。

> 如果定义静态储存期的变量时没有指定初始值，则变量被**默认初始化**，非静态储存期的内置类型变量和类的内置类型且未提供初始值的成员，以及类内未提供默认初始化方式的类成员，将**不被初始化**。

### 一、

用单个值`val`初始化一个`T`类型变量`var`的四种方式：

1. `T var(val);`
2. `T var = val;`
3. `T var { val };`
4. `T var = { val };`

`T var(val);`是直接初始化。

`T var = val;`是复制初始化。具名变量的复制初始化中的等号 `=` 与赋值运算符无关。重载的赋值运算符对复制初始化没有影响。

`T var { val };`是直接列表初始化(*Direct-list-initialization*)，`T var = { val };`是复制列表初始化(*Copy-list-initialization*)，都是C++11引入的新的初始化形式，当初始值存在丢失信息的风险则编译器会报错。

> 广义上来说"*初始值存在丢失信息的风险*"即是指`val`的类型需要经过算术类型转换后才能精确匹配`T`类型，或者说`T`类型能表示的值的所有范围不能完全覆盖`val`的类型能表示的值的所有范围。比如`int a { 3.14 };` 和`int a = { 3.14 }` 都会报错，而换用前两种则不会。
>
> 几个例外情况：
>
> ```C++
> int a = { (unsigned)1 }; // 正确，1是字面量
> const unsigned b =  1;
> int c = { b };           // 正确，b是常量，且b的值在int类型能表示的值的范围内
> // int d = { 1.1 };      // 错误，1.1虽然是字面量，
>                          // 但是从浮点型到整型之间的所有转换都不允许
> // const double e = 1.1;
> // int f = { e };        // 错误，理由同上
> ```

当`T`是类类型时，`val`的类型与`T`对应的构造函数的参数类型的匹配情况有以下五种：

1. 精确匹配
2. 添加底层`const`后精确匹配
3. 类型提升后精确匹配
4. 算术类型转换后精确匹配
5. 类类型转换后精确匹配

+ `T var(val);`形式的初始化（即直接初始化）：

  满足以上五种任意之一即可。

+ `T var { val };`和`T var = { val };`形式的初始化（即直接列表初始化和复制列表初始化）：

  不允许算术类型转换。

  ```C++
  struct st1 {
      int a;
      st1(int a) : a(a) { }
      operator int() { return a; }
  };

  struct st2 {
      unsigned b;
      st2(unsigned b) : b(b) { }
  };
  // int i = 1;
  // st2 a = { i };
  // 错误，不允许算术类型转换
  // error: non-constant-expression cannot be narrowed
  // from type 'int' to 'unsigned int' in initializer list
  st1 b = { 1 };
  // st2 c = { b };
  // 错误，等效于先经过类类型转换，再经过算术类型转换
  // 报错信息同上
  st2 c = { (unsigned)b };

  struct st3 {
      unsigned c;
      st3(unsigned c) : c(c) { }
      operator unsigned() { return c; }
  };
  st3 d = { 1 };
  // 正确，1是字面量，是前述例外情况之一
  st2 e = { d };
  // 正确，允许类类型转换
  // =====================================================
  struct st1 {
      st1(int) { };
  };

  struct st2 {
      st2(const st1 &) { }
  };

  int main() {
      unsigned int a = 0xffffffff;
      st2 b { a };
      // 相当于 const st1 &_param = a;
      // 列表初始化允许类类型转换

      // st2 c { {a} };
      // 相当于 const st1 &_param = { a };
      // 错误，不允许算术类型转换
      // error: non-constant-expression cannot be narrowed
      // from type 'unsigned int' to 'int' in initializer list
      short d = 2;
      st2 e { {d} };
      // 正确，允许整型提升
      return 0;
  }
  ```

+ `T var = val;`形式的初始化（即复制初始化）：

  不允许类类型转换。

  当`var`和`val`的类型不同时，有一点需要特别注意的地方：

  + 在C++17之前：`val`先隐式转换为`var`的类型，存放在一个临时变量中，然后以该临时变量调用复制构造函数来**直接初始化**`var`（可能由于编译器的优化会省略构造临时变量的过程，直接在`var`的地址上初始化，但是必须要确保有**可访问的复制构造函数**）
  + 从C++17开始：`val`隐式转换为`var`的类型，并直接在`var`的地址上初始化（明确不会用到复制构造函数，即使复制构造函数声明为`delete`也没有影响）

  ```C++
  struct st2;
  struct st1 {
    operator st2();
  };

  struct st2 {
    st2() = default;
    st2(const st1 &) { }
  };

  st1::operator st2() {
    return st2 {};
  }

  struct st3 {
    st3(const st2 &) { }
  };

  st1 a;
  // st3 b = a;             // 错误
  st3 b = { a };            // 正确
  // 注意：
  // st1::operator st2() 的调用优先级比 st2::st2(const st1 &) 的调用优先级更高
  // 如果把上述定义改为：
  // 定义 st1::operator st2()const; 或定义 st2::st2(st1 &);
  // 则会报错 ambiguous

  void fn(st3) { }
  void f() {
    // fn( st1{} );         // 错误，类比于上述 st3 b = a;
    fn( { st1{} } );        // 正确，类比于上述 st3 b = { a };
  }
  // ======================================================================
  struct st {
    explicit st(const st&) { };
    st(int) { };
  };
  st a = 1;
  // 能正常初始化，说明 "1" 隐式转换之后是以直接初始化的形式来初始化 st
  // ======================================================================
  struct st2;
  struct st1 {
    operator st2();
  };
  struct st2 {
    st2() = default;
    st2(st1 &) { }
  };
  st1::operator st2() {
    return st2();
  }
  struct st3 {
    st3(const st2 &) { }
  };

  struct st4 {
    st4(const st3 &) { }
  };

  st1 a;
  // st2 b = a;
  // 即使在C++17及其之上版本也会报错 ambiguous
  // 说明对于复制初始化而言
  // 即使明确省略了调用复制构造函数的过程，也不会省略隐式转换这一步

  st2 c = { a };
  // 不会报错 ambiguous
  // 列表初始化没有隐式转换这一步，相当于"直接"调用构造函数

  st3 d = { st1{} };
  // 正确，调用到 st1::operator st2(); 无 ambiguous
  // st2(st1 &) 无法接收临时变量 st1{}
  // 如果定义 st2(const st1 &); 依然会调用到 st1::operator st2();
  // 虽然 const 引用可以引用到临时变量 st1{}，但是由于多了一个底层 const
  // 因此仍会优先选择 st1::operator st2();
  // 如果使 st1::operator st2(); 变为 const 函数，则都多了一个底层 const
  // 此时编译会报错 ambiguous
  // 如果使 st2(st1 &); 变为 st2(st1 &&); 此时同样编译会报错ambiguous

  // st3 e = { a };
  // error: conversion from 'st1' to 'const st2' is ambiguous

  st3 f = { { a } };
  // 正确，相当于 const st2 &_param = { a };
  // 列表初始化相当于"直接"调用构造函数，不会考虑到 st1::operator st2();

  // st4 g = { { a } };
  // error: conversion from 'st1' to 'const st2' is ambiguous

  st4 h = { { { a } } };
  ```

`T var = val;`与`T var = { val }`（即复制初始化和复制列表初始化）都不会调用`explicit`修饰的构造函数。

```C++
struct st1 { };
struct st2 { st2(const st1 &) { } };

struct st4;
struct st3 { operator st4(); };
struct st4 { };
st3::operator st4() { return st4{}; };

struct st5 {
    explicit st5(const st2 &) { }
    explicit st5(const st4 &) { }
};

// st5 a = { st1{} };      // 错误
st5 a { st1{} };
// st5 b = { st3{} };      // 错误
st5 b { st3{} };
// ========================================================
struct st1 { };
struct st2 { explicit st2(const st1 &) { } };

struct st4;
struct st3 { explicit operator st4(); };
struct st4 { };
st3::operator st4() { return st4{}; };

struct st5 {
    explicit st5(const st2 &) { }
    explicit st5(const st4 &) { }
};

// st5 a { st1{} };        // 错误
st5 a { (st2)st1{} };
// st5 b { st3{} };        // 错误
st5 b { (st4)st3{} };
// ========================================================
struct st2;
struct st1 {
    explicit operator st2();
};
struct st2 {
    st2() { }
    // 设置一个构造函数，避免 st2 是 POD 结构体类型
    // 否则：st2 b4 { a };
            // error: excess elements in struct initializer
};

st1::operator st2() { return st2{}; }

st1 a;
// st2 b1 = a;             // 错误
// st2 b2 = { a };         // 错误
st2 b3(a);
st2 b4 { a };
```

> 在C++17之前，执行 `T var = val;` 形式的复制初始化时，如果`val`的类型不是`T`类型，会先把`val`的类型通过**转换构造函数**(*converting constructor*)隐式转换为`T`类型，然后再将该临时量以**直接初始化**的形式来初始化`var`。
>
> 虽然从编译器未开启 `-fno-elide-constructors` 选项的实现来看，上述情况不会真的生成一个临时量，但那是*优化后*的结果。即从标准的角度来考虑，`T`类必须要有一个能够访问的复制构造函数（尽管不一定需要调用）。
>
> 当`val`的类型不是`T`类型时，执行 `T var(val);` 形式的直接初始化不会有隐式转换的环节。因此这种情况下`T`类即使没有能够访问的复制构造函数也不会出错。
>
> 在C++17之后，`T`类可以没有能够访问的复制构造函数，对 `T var = val;` 形式的复制初始化没有影响（前提是`val`的类型不是`T`类型）。在该标准下即使开启 `-fno-elide-constructors` 选项，编译器也不会再生成将`val`隐式转换为`T`类型后的临时量。这一点上类似于 `T var = { val };` 形式的复制列表初始化。
>
> ```C++
> class cl {
>     int a;
>     cl(const cl&);
> public:
>     cl(int a) : a(a) { }
> };
>
> // cl a = 1;
> // error: 'cl::cl(const cl&)' is private within this context
> // 如果 'cl(const cl&)' 为public，则无需给出该函数的完整定义也正确
> // 但是在开启`-fno-elide-constructors`选项时
> // 不给出复制构造函数的完整定义会出现链接错误
>
> /************************************************************/
>
> class cl {
>     int a;
> public:
>     cl(int a) : a(a) { }
>     cl(cl &a);
> };
>
> // cl a = 1;
> // error: cannot bind non-const lvalue reference of type 'cl&'
> // to an rvalue of type 'cl'
>
> // 定义了 'cl &' 类型的构造函数
> // 因此不会自动生成 'const cl&' 类型的构造函数
> // 如果上述改为 'const cl&' 则正确。或是使用 'cl a = { 1 };' 亦正确。
>
> /************************************************************/
>
> class cl {
>     int a;
> public:
>     cl(int a) : a(a) { }
>     explicit cl(const cl &a) : a(a.a) { }
> };
>
> cl a = 1;
> // 尽管复制构造函数被 'explicit' 修饰，但是在 'a' 初始化时
> // '1' 所隐式转换为 'cl' 类型的临时量是以直接初始化的形式来初始化 'a'
> // 因此复制构造函数的 'explicit' 修饰符
> // 对于参数为非本类类型的复制初始化而言并无影响
> ```

### 二、

用单个或多个值`vals...`初始化一个类型为数组或C风格结构体的变量`var`时：

+ 在C++11之前，未引入initializer list时允许`vals...`其中有值相对于`val`的成员类型发生算术类型转换。
+ 从C++11开始不允许有值发生算术类型转换。

### 三、

用多个值`vals...`初始化一个`T`类型变量`var`的三种方式(`T`是类类型)：

1. `T var(vals...);`
2. `T var = { vals... };`
3. `T var { vals... };`

对于`T var = { vals... };`和`T var { vals... };`这两种初始化形式来说，`vals...`中的所有值相对于`T`类型对应的构造函数的形参类型不允许发生算术类型转换。

```C++
struct st {
    st(int, unsigned){ }
};
int i = 1;
// st a = { i, i };         // 错误，第二个参数发生算术类型转换
// st b { i, i };           // 错误，同上
st c(i, i);                 // 正确
```

在声明类的成员变量并为其指定默认值时不能使用直接初始化（小括号初始化）的方式，可以使用复制初始化、直接列表初始化、复制列表初始化。

> 背景：C++受从C语言继承的语法解析规则的影响，只要一段代码能够被解析为函数声明，那么编译器就必须最优先将其解析为函数声明。

```C++
struct st1 { };
struct st2 {
    st1 foo(st1());
};
// 如果指定默认值时可以使用小括号初始化的方式
// 这里实际上也只是声明了一个参数类型为 st1() 返回值类型为 st1 的函数
// 为避免这种歧义，C++11标准在引入类内初始化的特性时
// 直接不允许使用小括号初始化的方式
// 并引入了列表初始化这种一定不会被解析为函数声明的初始化方式
```

在声明类的成员变量并为其指定默认值时，若在构造函数初始值列表中有该成员变量，则对该成员变量忽略指定的默认值的初始化过程。

```C++
#include <iostream>
using std::cout;
using std::endl;
struct st1 {
    int a;
    st1(int a) : a(a) { cout << "st1 init: " << a << endl; }
};

struct st2 {
    st1 a = st1(0);
    st2() { }
    st2(const st1 &a) : a(a) { }
};

st2 a;
// 输出 "st1 init: 0"
st2 b = st1(1);
// 仅输出 "st1 init: 1"
```

***

复制列表初始化与复制初始化的一些细节区别：

对于复制初始化 `T a = b;` 来说：

+ 当`b`的类型与`a`的类型一致时，会调用到`T`的非`explicit`修饰的复制构造函数

+ 当`b`的类型与`a`的类型不一致时，会从自定义转换规则集合中按照重载决议的规则找出最优的一条转换规则，将`b`的类型**隐式转换**为与`a`一致的类型，然后调用到`T`的复制构造函数进行**直接初始化**（此时该复制构造函数即使被`explicit`修饰也没有影响）

  自定义转换规则集合有两个可能的来源：

  + `T`类型的非`explicit`修饰的可以用单个实参调用的构造函数，且需满足从实参类型（即`b`的类型）到形参类型（即构造函数的形参类型）最多只能经过一次内置类型转换，不能经过自定义类型转换
  + `b`类型的 `operator T()` 类型转换函数

```C++
struct qt;
struct st {
    st() = default;
    st(const qt &) { }
};
struct qt {
    operator st() const { return st{}; }
};

qt a;
st b = a;
// error: conversion from 'qt' to 'st' is ambiguous
// 注：以上报错在clang中能正常触发，在GCC中需要开启 -Wpedantic 选项才会触发
// 但是在GCC中定义 qt::operator st() const & { return st{}; } 时又能正常触发
// 推测是GCC对 st::st(const qt &) 和 qt::operator st() const 这一特定场景采取了规则放宽处理
```

对于复制列表初始化来说，完全省略了隐式转换的环节，可以理解为本质上是按照重载决议的规则从`T`的构造函数列表中选择最优匹配的一个函数然后直接调用（`T`的构造函数列表中如果包括`std::initializer_list`则会最优先尝试匹配该构造函数）。

```C++
struct qt;
struct st {
    st() = default;
    st(const qt &) { }
};
struct qt {
    operator st() const { return st{}; }
};

qt a;
st b = {a};
// 无歧义匹配到 st::st(const qt &)
```

需要注意的是，对于构造函数是否被`explicit`修饰以及实参是否发生窄化的检查在重载决议的步骤之后，即在重载决议阶段复制列表初始化和直接列表初始化表现是完全等价的。当重载决议完成之后，进入真正调用最优匹配函数的阶段，此时如果检查到该函数被`explicit`修饰或从实参到形参会发生窄化则会报错。

```C++
struct st {
    explicit st(int) {}
    st(double) {}
};

st a = {1};
// error: chosen constructor is explicit in copy-initialization
// ============================================================
struct stInt {
    stInt(int i) {}
};

struct st {
    st(unsigned) { }
    st(stInt) {}
};

int i = 1;
st a = {i};
// error: non-constant-expression cannot be narrowed
// from type 'int' to 'unsigned int' in initializer list
// ============================================================
struct st1 {
    explicit st1(int) { }
};

struct st2 {
    st2(int) { }
};

struct st3 {
    void operator()(const st1 &) const { }
    void operator()(const st2 &) const { }
};
int main() {
    st3{}({1});
    return 0;
}
// GCC 中编译报错：
// error: call of '(st3)' is ambiguous
// candidate 1: 'void st3::operator()(const st1&) const'
// candidate 2: 'void st3::operator()(const st2&) const'
// Clang 中编译通过
```

***

(直接或复制)列表初始化与直接初始化的一些细节区别：

对于形如`T a { {args...} };`或形如`T a = { {args...} };`的初始化来说，初始化列表只有一个元素，且这个元素本身也为一个初始化列表，为了避免构造时发生递归调用，`{args...}`不会匹配到第一个参数类型为`T`（及其衍生类型，如增加引用、cv限定符）的构造函数。

```C++
struct st0 {};
struct st1 {
    st1(const st0 &) {}
};
struct st2 {
    st2(const st1 &) {}
};

st2 a{{st0{}}};
st2 b = {{st0{}}};

// st2 c({st0{}});
// error: call to constructor of 'st2' is ambiguous
// there are 3 candidates
// candidate 1: 'st2::st2(const st1&)'
// candidate 2: 'constexpr st2::st2(const st2&)'
// candidate 3: 'constexpr st2::st2(st2&&)'
//
// 当 st2 的构造函数声明为 explicit 时
// GCC 13.2 之前的版本会报错 ambiguous
// GCC 13.2 及之后的版本能正常编译通过，这是针对 CWG 2735 做出的妥协性修改
// 不再严格按照 CWG 1228 的规则进行判定：
// 重载决议阶段当拷贝/移动构造函数需要通过非法调用 explicit 声明的构造函数
// 才能匹配时，降低拷贝/移动构造函数的匹配优先级，而不是直接触发二义性调用

st2 d({{{st0{}}}});
// 正确，会匹配到 st2 的隐式移动构造函数
```

***

C++标准中对一些场景做出限制实际上是为了收束编译期需要执行的底层逻辑。比如以下例子：

+ 即使复制构造函数用`explicit`关键字修饰也不影响`T var = val;` 形式的复制初始化（前提是`val`的类型不是`T`类型）。

  在`val`经过类类型转换得到`T`类型的一个临时变量后，该临时变量会对`val`进行直接初始化而不是复制初始化。这是因为如果此时还要复制初始化的话，编译器又会进入到复制初始化的处理流程，所以标准直接规定用类类型转换后的临时变量来直接初始化目标对象，打破编译器执行流程中的"递归"。

  这么做会产生一个副作用，即

  ```C++
  struct st1 { };
  struct st2 {
      explicit st2(const st2 &) { }
      st2(const st1 &) { }
  };

  void fn(st2) { }

  int main() {
      fn(st1{});
      // fn(st2{});
      // error: no matching constructor for initialization of 'st2'
      return 0;
  }
  ```

  这样看上去好像即使用`explicit`关键字修饰复制构造函数也未能阻止复制初始化。

+ `T var = val;` 形式的复制初始化在遍历`T`构造函数列表时，如果一个构造函数的参数类型需要`val`的类型经过用户定义转换（类类型转换）才能得到，那么不考虑该构造函数。

  标准选择做出这样的限制是为了避免复制初始化时深入递归查找可匹配的参数转换范围。

  ```C++
  struct st1 { };
  struct st2 {
      st2(const st1 &) { }
  };
  struct st3 {
      st3(const st2 &) { }
  };
  struct st4 {
      st4(const st3 &) { }
  };
  ```

  试想一下，当复制初始化允许类类型转换时，写下`st4 a = st1{};`,这样会一直深入递归匹配到 `st2(const st1 &)`构造函数。

  对于直接初始化/直接列表初始化来说，初始化的过程相当于把`T`的整个构造函数列表按重载决议的规则判定调用优先级顺序并调用最佳构造函数，因此传入的实参在初始化其所匹配的构造函数的形参时，一定会"收束"成为复制初始化。

  比如写下`st3 a{ st1{} };`时，在初始化`st3(const st2 &)`构造函数的形参时，等效于`const st2 &_param = st1{}`，这样实际上还是回归到了复制初始化。

  因此为了使初始化时跨越更多的类型转换层级，可以以列表初始化的形式手动多加几层花括号。比如写下`st4 a = { { st1{} } };`时，等效于`const st3 &_param = { st1{} };`，`const st2 &_param = st1{}`。

+ 函数模板只有完全特化，没有偏特化。

  这样设计是因为函数重载已经完全承载了偏特化的功能。如果再引入函数模板偏特化的机制，会对函数重载决议规则产生非常复杂的影响。因此C++标准将函数模板的特化彻底限制在了完全特化。实际上，对于最佳实践来说，函数模板的完全特化也不推荐使用，应当考虑用函数重载来替代特化。

***

全局作用域本身没有名字，当作用域操作符的左侧为空时即为向全局作用域请求获取作用域操作符右侧名字对应的变量。

***

链接属性有三种：`external`，`internal`，`none`。

在未显式标注链接属性时，(*非`const`修饰的*或*有`const`修饰的且是类的静态成员对象的*)**全局变量**和(*全局或局部*)**函数声明**的链接属性默认为`external`，(*有`const`修饰的且不是类的静态成员对象的*)**全局变量**的链接属性默认为`internal`，其余皆为`none`。

类的静态成员对象无法更改其默认链接属性：

+ 如果类定义在匿名命名空间中，则其静态成员对象固定具有`internal`链接属性
+ 如果类定义在非匿名命名空间中，则其静态成员对象固定具有`external`链接属性（如果类定义在非匿名命名空间中，则它的静态成员对象不能定义在匿名命名空间中）

对于不是类的静态成员的对象，更改其默认链接属性的方式有两种：

+ `extern`作用于默认链接属性为`none`或`internal`的对象上，可以将链接属性改为`external`
+ `static`作用于默认链接属性为`external`的对象上，可以将链接属性更改为`internal`（若作用于默认链接属性为`none`的对象上则不会更改其链接属性，而是更改其储存的生命周期至静态生命周期）

一个翻译单元中，某个对象的声明/定义首次出现时就已经确定其链接属性。

+ 若对象的链接属性已经确定为`internal`，则再用`extern`声明不会再更改其链接属性。
+ 若对象的链接属性已经确定为`external`，则再用`static`声明会导致编译错误。

> ```C++
> // extern出现在static后，正确
> static int a = 1;
> extern int a;
> /*==================================================*/
> // static出现在extern后，错误
> extern int b;
> // static int b = 1;
> // error: 'b' was declared 'extern' and later 'static'
> /*==================================================*/
> // 先声明static函数，在之后定义函数的时候缺省static，正确
> // 定义函数时默认缺省extern，但是不影响之前声明的static，该函数链接属性仍为internal
> static void func1();
> void func1() { }
> /*==================================================*/
> // 先声明函数，默认缺省extern，在之后定义函数的时候添加static，错误
> void func2();
> // static void func2() { }
> // error: 'void func2()' was declared 'extern' and later 'static'
> ```

对于`const`修饰的全局变量来说：

+ 如果不是类的静态成员对象，则具有内部链接属性
+ 如果是类的静态成员对象，则具有外部链接属性

```C++
// a.cpp
struct st {
    static const int a = 1;
};
const int st::a;

int main() {
    return 0;
}

// b.cpp
struct st {
    static const int a = 1;
};
const int st::a;
// 链接时报错：
// ld: 1 duplicate symbols
```

全局且非类的静态成员对象的`const`变量具有内部链接属性，仅在该文件内有效。如果想在多个文件之间共享`const`变量，需要在变量的定义之前加上`extern`关键字。比如：

```C++
// foo1.h 该处为声明
extern const int a;
// foo1.cpp 该处为定义
const int a = 1;
// foo2.cpp包含foo1.h，foo2可以使用变量名a
// 或者也可直接定义 extern const int a = 1;
// 上行定义在C中会报警告: 'a' initialized and declared 'extern'，但是对于C++来说这么使用没有问题
```

> C和C++的不同：C语言中未显式使用`static`修饰的`const`对象在所有文件内都有效，即默认具有外部链接属性。

***

```C++
double a = 3.14;
const int &b = a;
```

此处的const引用在汇编层面会创建一个临时变量，并将a的值转化为b变量对应的类型之后存放在临时变量的位置。故b若为普通引用则从逻辑上来说要修改的话会修改到临时变量的值，而不会修改到a的值，因此编译器会报错，b必须为const引用。

```C++
const int &a = 3.14;
// 正确。const引用会创建temp副本，可以直接绑定引用。
```

const引用类型的变量如果绑定的对象不是临时创建的副本，则当绑定对象的值改变时该const引用变量的值也会随之改变。(此处const只能保证不能通过该变量名写入，不能保证通过该变量名读取时值不变。类比于`const`修饰的非引用类型的变量，如果没有`volatile`限定符的话，即使在两次读取操作之间可能存在写入操作，经过编译器优化之后两次读取的值通常是不变的)

> 尽管在主流编译器上的实现效果确实如上所述，但是严谨来说应当把 *修改`const`引用指向的底层对象后再试图通过该引用变量名读取* 的行为视作undefined behavior。

```C++
#include <iostream>
using namespace std;
int main() {
    int a = 1;
    const int &ra = a;
    a = 2;
    cout << ra << endl;      // 2

    double b = 1;
    const int &rb = b;
    b = 2;
    cout << rb << endl;      // 1
    return 0;
}
```

***

指针中的顶层const和底层const:

**top-level const**表示指针本身是常量，**low-level const**表示指针所指的对象是常量。

> 常量引用都是底层const。

***

C++11开始加入限定符`constexpr`。该关键字可以作用于变量，也可以作用于函数：

+ 当作用于**变量**时：

  + 隐含`const`语义，即对于非局部变量而言具有内部链接属性
  + 必须赋初始值，且必须是**编译期**能确定的值（相当于执行了一次编译期检查）
  + 声明并定义的变量可以使用在必须使用常量表达式的地方

+ 当作用于**函数**时：

  + 隐含`inline`语义
  + 如果编译期不能确定返回值，可当作普通函数使用
  + 如果编译期能确定返回值，可直接优化为一个常量值

```C++
constexpr int a = 10;
constexpr int b = a + 1;
// 以上变量a, b都是常量表达式
constexpr int c = get_c();
// 仅当函数get_c()是一个constexpr函数且能在编译期计算出返回值时才是一条正确的语句
```

`constexpr`会将所定义的变量置为**顶层const** (引用变量自身无法被置为const，因此`constexpr`不能用于引用变量的声明和定义)。对于指针而言，其所指的对象是否为常量并不由指针本身的限定符`constexpr`所决定。

```C++
constexpr int *p = nullptr;
// p是一个常量指针，指向int
constexpr const int *q = nullptr;
// q是一个常量指针，指向const int
```

对于`constexpr`修饰的函数，在必须用到常量表达式的地方，调用该函数等效于直接使用在编译期求出的调用结果（如果不能在编译期就确定调用结果则会报错）。在不必须用到常量表达式的地方，有可能会像普通函数那样调用，也可能直接使用编译期计算好的结果。

```C++
constexpr int func(int a) {
    return a * 3;
}
// 若传入的实参不为常数，则调用该函数类似普通的函数调用

int main() {
    // 当开启 -O0 优化选项时：
    const int a = func(3);  // clang和gcc都不会发生函数调用，等效于 const int a = 9;
    int b = func(3);        // clang会发生函数调用，gcc不会
    auto c = func(3);       // c的类型为 int，clang会发生函数调用，gcc不会
    return 0;
}
```

> 扩展：
>
> + 当`constexpr`修饰以下对象时也有隐含语义：
>   + 非静态成员函数：隐含`const`语义（仅限于C++11版本）
>   + 静态数据成员：隐含`inline`语义（从C++17开始）
>
> ```C++
> #include <iostream>
> using namespace std;
>
> class cl {
> public:
>     constexpr int fn() { return 1; }
>     // 上行在C++11中隐含const语义
>     // 即 int fn() const;
>     int fn() { return 2; }
> };
>
> int main() {
>     const cl a;
>     cl b;
>     cout << a.fn() << " " << b.fn() << endl;
>     // 1 2
>     return 0;
> }
> ```

+ `constexpr`作用于非类静态成员的变量时不能仅声明，必须要满足**声明且定义**。

  ```C++
  // 1.cpp 中：
  extern const int a = 1;
  extern constexpr int b = 2;

  // 2.cpp 中：
  extern const int a;         // 正确，普通的const变量可以仅声明
  // extern constexpr int b;  // 错误，constexpr变量必须在声明的时候定义
  extern const int b;         // 正确，将 constexpr "退化"为 const 处理

  int c = a;  // 正确，c == 1
  int d = b;  // 正确，d == 2
  ```

+ `constexpr`作用于类的静态成员时不能仅声明，必须要满足**声明且初始化**。

  ```C++
  class cl {
  public:
      static const int a;         // 可以在定义 a 的时候再完成初始化
      static constexpr int b = 1; // 必须要在此处完成 b 的初始化

  };
  const int cl::a = 2;   // 不可省略，即使在上面初始化之后也要再在这里定义a
  constexpr int cl::b;   // 当有此行时，cl::b可以取地址
                         // 没有此行时，cl::b只能取值不能取地址(C++17前)
  ```

***

auto关键字:

+ auto用于声明指针变量时忽略顶层const，保留底层const，`const auto`中的const作用于顶层，即声明的指针本身。
+ auto用于声明引用时保留顶层const，`const auto`中的const用于表示常量引用。
+ 一个auto语句里同时声明多个变量时需要保证这些变量基础类型一致。(比如`auto a = 10, const b = 1;` 就是一种错误的声明方式，因为`int`和`const int`不属于同一种基础类型)

> ```C++
> const int arr[3][4];
> auto a = arr; // a类型为const int (*)[4]
> const auto b = arr; // b类型为const int (* const)[4]
>
> const int i = 1;
> auto &j = i;
> const auto &k = i;
> // 此处j和k的类型都是一样的，都是const int &
>
> const int a = 1;
> auto b = 2, &c = a;
> // 在c处报错 : 'auto' type is "const int" for this entity, but was previously implied to be "int"
> ```

***

与`auto`一样，`decltype`也是C++11新引入的可推导类型的关键字，但是特性略有区别。

1. `decltype`会保留顶层const。

   > ```C++
   > const int *const a = nullptr;
   > auto b = a; // b的类型是 const int*
   > decltype(a) c = nullptr; // c的类型是 const int* const
   > ```

2. 对于引用类型的变量，`decltype`得到的类型为该引用类型。对于引用类型的变量参与运算的表达式，`decltype`得到的类型为表达式结果的类型。

   > ```C++
   > const int i, &r = i;
   > decltype(r) a = i; // a的类型为 const int&
   > decltype(r + 0) b; // b的类型为 int
   > // 注意表达式运算之后失去了const限定符
   > ```

3. 若表达式得到的结果可为左值，则`decltype`得到的类型都为引用。

   + 如果表达式的内容是解引用操作，`decltype`得到的类型为引用类型。

     > ```C++
     > const int i = 0, *p = &i;
     > decltype(*p) a = i; // a的类型为 const int&
     > ```

   + 变量名两边加上括号可以看作一个特殊的表达式，该表达式可以作为左值。

     > ```C++
     > const int i = 0;
     > decltype(i) a = i; // a的类型是 const int
     > decltype((i)) b = i; // b的类型是 const int&
     > // decltype((variable)) 的结果永远是引用。
     > ```

4. `decltype`对数组变量名得到的类型仍为数组，而`auto`对数组变量名得到的类型为指针。(`auto`加上引用的形式可以确保得到的类型仍为数组)

   > ```C++
   > const int a[5] = {};
   > auto b(a); // b的类型为 const int*
   > decltype(a) c = {}; // c的类型为 const int [5]
   > auto &d(a); // d的类型为 const int (&)[5]
   > ```

***

```C++
const int a[3][4];
auto b = a[3];
auto &c = a[3];
// b的类型为 const int*
// c的类型为 const int (&)[4]
```

由上可知，使用范围for语句处理多维数组时，至少要保证除了最内层循环以外的其他所有循环变量部分使用引用类型。如下:

```C++
const int a[3][4] = {};
for(auto &i : a)
    for(auto j : i) {
    }
// 此处如果i不声明为引用的形式则i的类型为 const int*，在下一层循环时遍历i会报错
```

***

```C++
string line;
while(getline(std::cin, line)) {
    std::cout << line << endl;
}
```

每次调用`getline`时从输入流中读取内容直到换行符为止，但是该换行符不会存入到string对象中去。

***

创建自定义类型数组的时候，每个数组成员都会被默认初始化。

***

求值顺序、优先级、结合性是三个不同的概念。

> 三目运算符`? :`结合性是R to L。
>
> ```C++
> constexpr int a = 1 ? 0 : 1 ? 0 : 1; // a的值为0
> constexpr int b = (1 ? 0 : 1) ? 0 : 1; // b的值为1
> ```

形如`f() + g() * h() + j()`的表达式，不能确保四个函数调用的求值顺序(即使乘法优先级比加法更高，也不能确保会先进行g()和h()函数调用)。

明确规定了求值顺序的四种运算符: `&&`，`||`，`? :`，`,`。

***

取模运算: 设m, n都为正数，则`(-m)%n = -(m%n)`, `m%(-n) = m%n`

***

`true`和`false`如果与非布尔类型的值相比较则会被分别转化为1和0来进行比较。比如`2 == true`的结果就是`false`。

***

复合赋值运算符(`+=`等)左侧运算对象只求取一次值，而普通的赋值运算符(`=`)会求取两次值。如下:

```C++
#include <stdio.h>

int i = 1;

int &func() {
    printf("i : %d\n", i);
    return i;
}

int main() {
    func() = func() + 1;
    // 显示两次1
    func() += 1;
    // 显示2
    return 0;
}
```

***

C++和C不同之处:

```C++
// 以下为在C++中的用法，都正确
void func1(int ...) { }
void func2( ... ) { }
```

1. C++在定义函数时可以有匿名形参，而C不能。(unnamed prototyped parameters not allowed when body is present)
2. C++在表示可变参数的`...`前可以没有参数，而C至少要有一个参数。
3. C++在表示可变参数的`...`前可以没有逗号，而C必须要有逗号。

在C中: `struct`和`union`里可以用一个语句同时定义一个类型名(`enum`，`struct`，`union`)并用该类型声明一个变量，定义的变量名只在结构或联合里可见，但定义的类型名可见范围与该结构或联合本身的可见范围相同。而在C++中: 嵌套的类型名仅在该结构或联合内部可见。

> 为了C++与C的兼容性，尽量不要在`struct`或`union`内部定义新的嵌套结构。

C++支持匿名联合，不支持匿名结构。C11及其以后开始支持匿名联合/匿名结构。

```C++
struct /*或union*/ tag_a {
    int a;
    float b;
    struct /*或union*/ /*tag_b*/ {
        short c;
        char d;
    };
};
```

若定义`struct /*或union*/ tag_a a;`:

+ 在C11及其以后的版本中，可以用`a.c`直接访问到内嵌的**匿名结构**或**匿名联合**中的成员。
  > 在C11以前的标准中不支持。(warning: ISO C99 doesn't support unnamed structs/unions)
+ 在C++中，可以用`a.c`直接访问到内嵌的**匿名联合**中的成员。
  > 在C++中不支持**匿名结构**。(warning: anonymous structs are a GNU extension)
  >
  > 如果内嵌的是联合，则未添加tag_b时`sizeof(tag_a) == 12`,添加tag_b时`sizeof(tag_a) == 8`。
+ 注释掉的*tag_b*不能添加，否则访问`a.c`会报错。(error: 'struct tag_a' has no member named 'c')

C++创建`const`结构体时必须要初始化，比如若`struct st`是一个纯C类型的结构体，在C++中`static const struct st zero_st = { };`，在C中只需要`static const struct st zero_st;`。

***

## 关于引用

### 初始化

引用类型的变量定义时必须初始化，此时会获取到所用初始化对象的地址存入引用变量的内存空间。

如果是常左值引用(`const T &var = val;`)或右值引用(`T &&var = val;`)，当无法获取到所用初始化对象的地址时，会"申请"一个临时内存空间，然后以**复制初始化**的形式初始化这片内存空间，再将临时内存空间的地址存入引用变量的内存空间。临时内存空间的生命周期与引用变量的生命周期相同。

```C++
struct st1 { };
struct st2 { st2(st1) { } };
struct st3 { st3(st2) { } };
// const st3 &a = st1{};
// 错误，临时内存空间的初始化方式是复制初始化
// 即相当于st3 tmp = st1{};
// st3类型的变量无法由st1类型的初始化对象经非列表形式的复制初始化得到
const st3 &a = { st1{} };
```

上述"*无法获取到所用初始化对象的地址*"指以下两种情况：

1. 初始化对象是右值且为内置类型。

2. 初始化对象的类型需要经过类型转换才符合引用类型变量所引用的类型。

   > ```C++
   > struct st { st(char){ } };
   >
   > char a;
   > const int &b = a;               // 1. 整型提升
   > const signed char &c = a;       // 2. 算术类型转换
   > const st &d = a;                // 3. 类类型转换
   > ```

不包括以下两种情况：

+ 不包括初始化对象是右值且为自定义类型的情况。

  > 若是自定义类型，在创建初始化对象自身这个临时变量的时候已经划定有指定的内存空间，并在该空间内完成对应的初始化。初始化引用变量时只是将该空间的地址存入引用变量的内存空间。

+ 不包括初始化对象原本就是左值，经过`T&&`形式的类型转换才得到右值的情况。

  > ```C++
  > #include <iostream>
  > using namespace std;
  >
  > struct st {
  >     st() { };
  >     st(const st&) { cout << "copy init" << endl; }
  > };
  >
  > int main() {
  >     int a = 1;
  >     const int &b = (int&&)a;
  >     // 改变a的值时b的值也会改变
  >     st c;
  >     const st &d = (st&&)c;
  >     // 不发生复制初始化，无输出
  >     return 0;
  > }
  > ```

### 延长生命周期

常左值引用(`const T &var = val;`)和右值引用(`T &&var = val;`)有延长临时变量生命周期的效果。会将所引用对象的生命周期延长至该变量生命周期结束时。

延长生命周期的情况会发生在：

+ 以右值对象初始化上述引用类型的变量时
+ 以右值对象传入函数，初始化上述引用类型的形参时

**不会**发生在：

+ 以右值对象初始化函数返回值，且函数返回类型是上述引用类型时

  > 这种情况下函数返回值可以视作一个引用类型变量，其生命周期到callee函数执行完毕时结束，即在执行`ret`指令之前就会完成对函数内创建的临时变量的析构工作。此时函数返回值内空有右值对象的地址指针，在返回到caller函数时该指针已不可解引用。
  >
  > ```C++
  > #include <iostream>
  > using namespace std;
  >
  > struct st {
  >     st(){ cout << "init at: " << this << endl; }
  >     st(const st &a) { cout << "copy init form: " << &a << endl; }
  > };
  > st global;
  >
  > const st &callee(bool condition) {
  >     if(condition == true) {
  >         return global;
  >     } else {
  >         return st();
  >         // warning: returning reference to temporary
  >     }
  > }
  >
  > st caller(bool condition) {
  >     return callee(condition);
  > }
  >
  > int main() {
  >     st a = caller(true);
  >     return 0;
  > }
  > ```
  >
  > 上述callee中存在两种返回情况，一种是返回全局变量的引用，一种是返回局部临时变量的引用，若`const st &`可以延长函数返回值的生命周期，则编译器构建的callee一定会产生额外的资源损耗，因此统一约定为不能延长返回值生命周期。
  >
  > ```C++
  > const string &func() {
  >     return "str";
  > }
  > ```
  >
  > 在这段函数中有string对象创建和销毁的代码，该处返回等效于`const string &tmp = "str"; return tmp;`。因此此处是返回了局部变量的引用，属于未定义行为。

### 引用与类型转换

对于类型转换`(T)val`：

+ 普通情况下，该表达式等效于`T tmp(val)`，其结果临时变量`tmp`是左值还是右值取决于`T`属于`T&`类型还是属于`T&&`类型。

  ```C++
  #include <iostream>

  using namespace std;

  struct st2;
  struct st1 {
      operator st2() const;
  };

  struct st2 {
      st2() = default;
      st2(const st1 &) {
          cout << "copy constructor func" << endl;
      }
  };

  st1::operator st2() const {
      cout << "operator func" << endl;
      return st2 { };
  }

  int main() {
      st1 a;
      (st2)a;
      // 输出：copy constructor func
      // 即使 st1::operator st2() 去掉 const 限定符也是如此
      // 当仅保留 st1::operator st2() const 函数时才会输出：operator func
      return 0;
  }
  ```

+ 无法等效于`T tmp(val)`的三种情况：
  + 类型`T`是`void`
    > 此时`val`的类型可以是任意类型，该类型转换无转换结果。
    >
    > 这种形式的类型转换主要目的是为了消除warning *unused*。
  + 类型`T`比`val`的类型缺少底层cv限定符
  + `T`是右值引用，`val`是左值

```C++
struct st1 { };
struct st2 { st2(st1 = st1()) { } };
struct st3 { st3(st2 = st2()) { } };
struct st4 { st4(st3 = st3()) { } };

int main() {
    (st3)st1();
    // (st4)st1();
    // error: no matching conversion for C-style cast from 'st1' to 'st4'
    return 0;
}
```

> 上述`(st3)st1()`等效于`st3 tmp(st1())`，其中`tmp`类型为右值。由于`tmp`的初始化方式为直接初始化而非复制初始化，因此在`st3`试图调用构造函数时其参数`st1()`类型会隐式转换为`st2`。最终表现的结果就是类型`st3`可由类型`st1`显式转换得到。
>
> `(st4)st1()`报错则是由于`st4`构造函数需要`st3`类型的参数，而`st3`类型无法由`st1`类型隐式转换得到。
>
> 综上，显式转换最多可以跨越两层类型。

左值与右值间的合法转换：

+ 左值到右值的转换：`(T &&)val`

  ```C++
  #include <iostream>
  using namespace std;
  struct st {
      int a;
      st(int a) : a(a) { cout << "init: " << this << "\n"; }
      st(const st &a) : a(a.a) { cout << "copy init: " << this << "\n"; }
      ~st() { cout << "dest: " << this << "\n"; }

  };
  void fn_rvalue(st&&) { }
  int main() {
      st a(1);
      // fn_rvalue(a);        // 错误，fn只接受右值
      fn_rvalue((st)a);       // 类型转换 1
      fn_rvalue((st &&)a);     // 类型转换 2
  }
  ```

  > 上述两种类型转换都可以把左值转换为右值，区别是类型转换1会多一次复制构造及其析构。(即使是在未开启`-fno-elide-constructors`和开启`-O3`的情况下)
  >
  > 因此左值到右值的转换最好用`(T &&)val`的形式。

+ 右值到左值的转换：`(const T &)val`

  ```C++
  struct st {
      int a;
      st(int a = 0) : a(a) { }
      ~st() { }
  };

  void fn(const st *) { }

  int main() {
      fn(&(const st &)(st)1);
      // 这里临时对象的生命周期在 fn() 函数调用完成之后才会结束
      return 0;
  }
  ```

***

重载函数的匹配:

1. 确定候选函数:

   1. 需与调用处的函数同名。
   2. 声明需在调用处可见。(函数声明也可在函数内部，只不过作用域会局限在该函数内部)

2. 确定可行函数:

   1. 形参数量与调用处实参数量匹配。
   2. 每个形参的类型与调用处实参类型相同，或能由实参类型转换得到。

3. 确定最佳匹配。有且只有一个函数满足，否则会报错无匹配函数或二义性调用。

   1. 该函数**每个参数**的匹配都不劣于其他可行函数需要的匹配
   2. **至少有一个参数**的匹配优于其他可行函数需要的匹配

***

从实参到形参的匹配程度由高至低分为以下三个等级:

1. 精确匹配 (**Exact match**)

    在该层级中，对于指针或引用类型的形参来说，如果其底层类型对应的实参没有`const`限定符，则没有底层`const`的形参比有底层`const`的形参匹配优先级更高。

    > + 如果实参类型为`T`，则形参类型`T`和形参类型`const T&`的匹配优先级一样高。因为底层`const`带来的优先级区分仅是针对两个指针或两个引用类型之间而言。（如`T *`和`const T *`，以及`T &`和`const T&`）
    >
    > + 如果实参类型为`T [N]`，则形参类型`T (&)[N]`和形参类型`T *`的匹配优先级一样高。即数组的引用与该数组作为参数传递时退化(*decay*)成的指针都视作精确匹配的同一层级。
    >
    > ```C++
    > #include <iostream>
    > using namespace std;
    >
    > void fn(char *) { cout << "in 1" << endl; }
    > void fn(const char (&)[4]) { cout << "in 2" << endl; }
    >
    > void gn(const char *) { cout << "in 1" << endl; }
    > void gn(const char (&)[4]) { cout << "in 2" << endl; }
    >
    > int main() {
    >     char s[] = "123";
    >     // fn(s);
    >     // error: call of overloaded 'fn(char [4])' is ambiguous
    >     // 实参类型为 char[4]，作为参数传递时会退化为 char *
    >     // 因此 char * 和 char (&)[4] 是同一优先级
    >     // 又因为形参 T 和 const T &是同一优先级
    >     // 因此 char * 和 const char (&)[4] 是同一优先级
    >     gn(s);
    >     // 输出 2
    >     // 因为 const char (&)[4] 的优先级与 char * 的优先级是等同的
    >     // 而 const char * 比 char * 多了底层 const
    >     // 注：const char (&)[4] 的优先级只比 char (&)[4] 的优先级低
    >     return 0;
    > }
    > ```
    >
    > 当实参类型为`T [N]`时，对应形参类型的匹配优先级如下所示：
    >
    > ```sh
    > +-------+-----------+----------------+
    > |       |           |    T (&)[N]    |
    > | exact |    T *    +----------------+
    > | match |           | const T (&)[N] |
    > |       +-----------+----------------+
    > |       | const T * |                |
    > +-------+-----------+----------------+
    > ```

2. 提升 (**Promotion**)

    提升包括整型提升和浮点提升。从广义上来说，**提升**也属于**转换**中的一种场景。

    > 注意从`short`到`int`是提升，但从`int`到`long`是转换。
    >
    > 比如重载函数有两个，形参类型别是`int`和`short`，实参类型是`char`，由于`char`到`int`是提升，而`char`到`short`是转换，因此会匹配形参类型为`int`的函数。此外`bool`整型提升之后也是`int`。

3. 转换 (**Conversion**)

    转换分为**算数类型转换**和**类类型转换**两种。（也即**内置类型转换**和**用户定义转换**）

    其中算数类型转换的优先级比类类型转换的优先级更高。

    所有算术类型转换的级别都一样，比如`int`向`unsigned int`的转换并不比`int`向`double`的转换优先级高。

    由算术类型向类类型、由类类型向算术类型、由类类型向类类型都属于类类型转换。

***

创建类类型转换规则的方式：

+ 由其他类型向本类类型转换：

  在本类内定义一个只用一个参数就能调用的构造函数(可以有多个参数，要为多余的参数添加默认值)，该参数的类型就是可以向本类类型转换的类型。该构造函数没有加`explicit`修饰符时，可以由该参数的类型向本类类型隐式转换，加了`explicit`修饰符时只能显式转换。

+ 由本类类型向其他类型转换：

  在本类内定义一个`operator TYPE();`函数，此函数不说明返回值类型，没有参数列表，且不能用`static`修饰为静态成员函数。

  该函数没有添加`explicit`修饰符时，可以由本类类型向`TYPE`类型隐式转换，如果`TYPE`是内置基础类型，则还可以向其他内置基础类型隐式转换。在C++11开始的标准中可以为该函数添加`explicit`修饰符，加了修饰符时只能显式转换。

  > 添加`explicit`修饰符主要是用于`explicit operator bool();`，这样可以避免在不需要用到布尔值的地方错误地通过隐式类类型转换得到布尔类型，再由布尔类型转换到其他内置基础类型。在需要用到布尔值的地方(比如`if(condition)`等)不用显式地将本类类型转换为布尔类型，可以直接使用。(等效于编译器直接写好`if(bool(condition))`)

一个类内可以创建多条*由其他类型向本类类型转换*和*由本类类型向其他类型转换*的规则，要注意类比于函数重载的匹配优先级区分出转换优先级，如果在需要用到类型转换的地方有多个同优先级转换规则则会报错。(error: conversion from 'type1' to 'type2' is ambiguous)

> 在底层`const`的使用状况一致时，即`T2(T1 &)`与`T1::operator T2()`，或`T2(const T1 &)`与`T1::operator T2() const`在用于处理类类型转换时优先级是一致的。

```C++
struct st1 {
    int a;
    st1(int a) : a(a) { }
    /*explicit*/
    operator unsigned char() { return a; }
};

struct st2 { st2(unsigned char) { } };

struct st3 { st3(char) { } };

void fn(int) { }
void fn(char) { }

int main() {
    st1 a(1);
    int b = a;                      // 视作先类类型转换再整型提升
    char c = a;                     // 视作先类类型转换再算术类型转换
    // st2 d = a;
    // 错误，由st1类型转换向unsigned char类型是类类型转换
    // 非列表形式的复制初始化无法完成类类型转换
    st2 e = { a };
    // st3 f = { a };
    // 错误，不允许算术类型转换
    // error: non-constant-expression cannot be narrowed
    // from type 'unsigned char' to 'char' in initializer list

    // 若添加了explicit修饰符：
    // 以上b, c, e的定义全部报错
    // st2 d = { (unsigned char)a };  正确，此时只能显式转换
    // 且括号内转换的类型只能为unsigned char
    // 若括号内是char：
    // (char)a等效于char tmp(a);  因此错误

    fn(a);
    // 在不加explicit修饰符时，调用第一个fn
    // 因为经过类类型转换后，整型提升的匹配优先级比算术类型转换更高
    // 添加explicit修饰符时，报错error: no matching function for call to 'fn(st1&)
    return 0;
}

/************************************************************/

struct st {
    int a;
    st(int a) : a(a) { }
    operator bool() { return a; }
    operator unsigned() { return a; }
};

st a(0);
int i = a;              // 调用operator bool()，类类型转换后整型提升比算术类型转换优先级更高
// float f = a;         // 错误，都是类类型转换后再算术类型转换，同优先级，函数调用有歧义

void fn(int) { }
void fn(float) { }
fn(a);
// 在msvc中能正常编译，调用operator bool()和fn(int)
// 在gcc和clang中报错error: call to 'fn' is ambiguous
// 若去掉operator unsigned()的定义，或去掉fn(float)的定义
// 则都不会发生调用歧义
// gcc和clang的判断逻辑应该是只能允许多种operator TYPE()定义的类型转换对应一个函数
// 或者是允许一种operator TYPE()定义的类型转换对应多个重载函数
// 如果定义了多种operator TYPE()类型转换而又定义了多个重载函数，则应当显式转换
fn((bool)a);
// 在gcc和clang中都能正常编译，符合预期表现

/************************************************************/

#include <iostream>

using namespace std;

struct st2;
struct st1 {
    operator st2();
};

struct st2 { };

st1::operator st2() { return st2 { }; }

int main() {
    const st1 a;
    // (st2)a;
    // 错误
    // st1::operator st2() 应定义为 const 类型
    // 即：st1::operator st2() const;
    return 0;
}

/************************************************************/

struct st2;
struct st1 {
    operator st2();
};
struct st2 {
    st2() { }
    st2(st1 &) { }
};
st1::operator st2() {
    return st2();
}

int main() {
    st1 a;
    // st2 b = a;
    // error: conversion from 'st1' to 'st2' is ambiguous
    // candidate 1: 'st1::operator st2()'
    // candidate 2: 'st2::st2(st1&)'
    return 0;
}

```

***

用有多个重载函数的函数名称对某指针赋值时会根据指针类型选择对应函数。

```C++
void fn(char) { }
void fn(int) { }

void (*p1)(char) = fn;      // p1的值是第一个函数地址
void (*p2)(int) = fn;       // p2的值是第二个函数地址
```

***

构造函数不能被声明为`const`。当创建一个类的`const`对象时，直到构造函数执行完成，对象才能真正获得`const`属性。

***

编译器默认情况下不确保一定会生成构造函数和析构函数，因此不能把期望必须执行的内容放在构造函数和析构函数里面。要确保生成所有上述函数，需要加上编译选项`-fno-elide-constructors`。

***

没有任何参数的构造函数->**默认构造函数**。

编译器隐式定义的默认构造函数->**合成的默认构造函数**(synthesized default constructor)

> 当某个类显式定义了参数类型为右值引用的复制构造函数时，编译器不会再隐式定义参数类型为左值引用的复制构造函数以及该类型的赋值运算符函数。
>
```C++
class cl {
public:
    cl() = default;
    cl(cl &&) { }
};

int main () {
    cl a;
    // cl b = a;
    // function "cl::cl(const cl &)" (declared implicitly) cannot be referenced -- it is a deleted function
    // b = a;
    // function "cl::operator=(const cl &)" (declared implicitly) cannot be referenced -- it is a deleted function
    return 0;
}
```

***

构造函数初始值列表 (constructor initialize list) : 从构造函数参数右小括号后的冒号起，至代码块左大括号之间的代码。既可以是直接初始化的形式，又可以是直接列表初始化的形式。

此时构造函数的形参变量名可以和类成员变量名相同。因为在赋值的时候，小括号外的变量名一定是类成员名，而小括号内的变量名由于作用域屏蔽的关系会定位到构造函数形参的变量名，因此不存在命名冲突。

```C++
class cl {
    int a;
    cl(int a) : a(a) {}
    // 或 : cl(int a) { this->a = a; }
    // 或 : cl(int a) { cl::a = a; }
}
```

上述代码中，`cl(int a) : a(a) {}`与`cl(int a) { this->a = a; }`两种构造函数不能等同。前者直接初始化成员变量，后者先对成员变量默认初始化再进行赋值。示例如下:

```C++
#include<stdio.h>

class cla {
public:
    int a;
    cla() { printf("in default\n"); }
    cla(int a) : a(a) { }
};

class clb {
public:
    cla a;
    clb(cla a) : a(a) { }
    // clb(cla a) { clb::a = a; }
};

int main () {
    clb a(cla(1));
    // 当使用构造函数初始值列表时，不会打印"in default"
    // 当采用先初始化后赋值的方式时，会打印"in default"
    return 0;
}
```

> 如果某一类的成员中有引用或const或不具备默认构造函数的另一类对象，那么在定义该类的构造函数时就不能用先对成员变量默认初始化再进行赋值的方式。
>
> 对于`constexpr`构造函数，也需要用初始值列表来初始化成员变量。
>
> 因此除了效率问题之外，也有必须在某些类的构造函数中使用初始值列表的情况。应当尽量优先使用构造函数初始值列表。

构造函数初始值列表进行初始化的顺序**并不是**按照逗号从左至右的结合性依次初始化，而是与成员变量在类定义中出现的顺序一致。

```C++
class cl {
    int i;
    int j;
public:
    cl(int val) : j(val), i(j) { }
};
// warning: field 'j' will be initialized after field 'i'
// 最好不要随意更改初始值列表变量顺序。
```

如果把某个构造函数中原本是初始值列表的地方替换为调用另一个构造函数，则该构造函数即为C++11新引入的委托构造函数。

> 当一个构造函数委托给另一个构造函数时，受委托的构造函数的初始值列表和**函数体**会被依次执行。

```C++
#include<stdio.h>

class cl {
    int a;
public:
    cl(int a) : a(a) { printf("in 1  "); }
    cl() : cl(1) { printf("in 2  "); }
    cl(float a) : cl() { printf("in 3 : %f %d", a, cl::a); }
};

int main () {
    cl a(3.14f);
    //printf : in 1  in 2  in 3 : 3.140000 1
    return 0;
}
```

***

友元不是类的成员，也不受其所在区域访问说明符的约束(`public`, `private`等)。友元的声明仅仅指定了访问的权限，因此友元函数的声明非一个通常意义上的函数声明。

可以声明为友元的对象:

1. 普通的非成员函数。
2. 其他类。
3. 其他类的成员函数。(需先声明本类的不完全类型，然后声明其他类的成员函数，然后定义本类的完全类型，再在完全类型中声明友元函数，最后再定义该友元函数)

```C++
#include<stdio.h>

class cla;
class clb {
public:
    void pra(cla &a);
};

class cla {
    friend void clb::pra(cla &a);
    int a = 1;
};

void clb::pra(cla &a) {
    printf("%d\n", a.a);
}

int main () {
    cla a;
    clb b;
    b.pra(a);
    return 0;
}
```

某个友元函数的其他重载函数如果没有单独做友元声明则依然无法访问私有成员。

直接定义在类内的非成员友元函数是隐式`inline`，具有外部链接属性。如果提前将友元函数声明为`static`，则具有内部链接属性。

> ```C++
> class cl {
>     friend void func() { }
> };
> static void func();
> // error: 'void func()' was declared 'extern' and later 'static'
> /**************************************************************/
> static void func();
> class cl {
>     friend void func() { }
> };
> // 此时func的链接属性为internal
> ```

友元声明不具有传递性(友元的友元不是友元)，也不会继承(父类的友元不是友元，友元的父类不是友元)

在类内直接完整定义友元函数时，相当于在该类所在的最内层外围命名空间定义该函数，不过在调用函数前需要提供单独的函数声明才能使函数可见。如果没有单独的函数声明，只能以ADL的形式查找到该函数。

```C++
#include<stdio.h>

class cl {
    friend void func1() { printf("in func1\n"); }
public:
    void func2();
};

void func1(); // 单独声明，使func1可见
void cl::func2() { func1(); }

int main () {
    cl a;
    a.func2();
    return 0;
}

// =========================================================
// ADL查找友元函数的示例:

#include<stdio.h>

class a {
    friend void func1(const a&) { }
public:
    void func2() { func1(a()); }
};

int main () {
    a a;
    a.func2();
    return 0;
}
// 以上可以成功编译
#include<stdio.h>

class a {
    friend void func1() { }
public:
    void func2() { func1(); }
};

int main () {
    a a;
    a.func2();
    return 0;
}
// 以上不能成功编译
// error: use of undeclared identifier 'func1'

// =========================================================
#include<iostream>

using namespace std;

namespace NS {
    class cl;
}

namespace NS2 {
    void fn2(const NS::cl &) { cout << "in fn2" << endl; }
};

namespace NS {
    class cl {
    public:
        friend void fn(const cl &) { cout << "in fn" << endl; }
        friend void NS2::fn2(const cl &);
        friend void fnxx(); // 即使声明了一个完全没有定义的友元函数也不会有编译问题
    };
    // void fn(const cl &) { }
    // cl类内的友元函数fn(const cl &)相当于定义在了这里
    // 因此不能再在这里重复定义fn(const cl &)
    // error: redefinition of 'void NS::fn(const cl&)'

    void fn3(const cl &) { cout << "in fn3" << endl; }
}

void fn3(const NS::cl &) { cout << "in global fn3" << endl; }

namespace NS {
    void fn4(const cl &) { cout << "in NS::fn4" << endl; }
}

namespace NS2 {
    void fn4(const NS::cl &) { cout << "in NS2::fn4" << endl; }
}

int main () {
    NS::cl a;
    fn(a); // in fn
    // fn2(a);
    // ADL无法查找到 NS::cl 类的非最内层外围命名空间定义的函数
    // 即使该函数声明为了友元函数
    // error: 'fn2' was not declared in this scope

    // fn3(a);
    // ::fn3 和 NS::fn3 有同样的查找优先级
    // error: call to 'fn3' is ambiguous

    void fn3(const NS::cl &);
    // 此处的声明使得在此作用域内仅 ::fn3 生效
    fn3(a); // in global fn3

    {
        using NS2::fn4;
        // fn4(a);
        // error: call to 'fn4' is ambiguous
        // 此处 Using-declaration 将 NS2::fn4 名称引入到该作用域中
        // 由于 ADL 的缘故，fn4 名称的查找范围还包括 NS::fn4
        // 因此会出现二义性调用
    }
    {
        using NS::fn4;
        fn4(a); // in NS::fn4
    }
    return 0;
}
```

***

`mutable`修饰的成员变量即使是`const`类对象的成员依然可以修改。

```C++
void SomeClass::Const_mem_func() const {
    ++mutable_var;
}
// 即使是const成员函数也能改变mutable修饰的成员变量
```

`mutable`不能用于修饰引用类型和`const`类型的成员变量。

***

类的成员函数的返回值类型和参数列表的形参类型必须确保在使用前可见，而定义在类内的函数体中用到的类成员变量可以定义在该函数后。

> 需要特别注意的是，如果某个类成员先使用了外层作用域中的某个类型名，则不能再在类中重新定义该类型名。
>
> ```C++
> typedef int a;
>
> class cl {
> public:
>     a b;
>     typedef int a;
> // warning: declaration of 'typedef int cl::a' changes meaning of 'a'
> // 即使重新定义的类型相同也是不合规则的。应当把typedef语句放在类内最前方。
> };
> ```

***

函数参数若为普通引用则需要接收一个lvalue的实参，因此该实参若是临时变量则会报错。若为`const`引用，则可以接收一个非lvalue的实参，此时可以传递临时变量。

***

只需一个实参就可以调用的构造函数定义一条从该参数类型向类类型隐式转换的规则。

类类型的隐式转换只允许一步。

```C++
#include<stdio.h>
#include<string>

using std::string;

class cla {
public:
    string s;
    int a;
    cla(const string &s, int a = 0) : s(s), a(a) { printf("in cla default\n"); }
    // const引用，可以用临时变量赋值
};

class clb {
    cla a;
public:
    clb (const cla &a) : a(a) { printf("%s\n", this->a.s.c_str()); }
    // const引用，可以用临时变量赋值
};

int main () {
    clb(string("abc"));
    // 注意如果是复制初始化 clb tmp = string("abc"); 将报错no viable conversion from 'string' to 'clb'
    clb(cla("def"));
    // clb("ghi"); 错误，类类型隐式转换只允许一步，不能从char *到string再到cla
    clb(static_cast<cla>("jkl"));
    clb((cla)"mn");
    // 以上两种显式转换都转换了两步，从char *到string再到cla
    return 0;
}
```

取消类类型的隐式转换可以将对应构造函数声明为`explicit`，该关键字对可以用单个实参调用的构造函数有效。

只能在类内声明构造函数时使用`explicit`关键字，在类外定义函数时不能重复使用。(类比`inline`, `friend`, `static`)

`explicit`构造函数只能用于直接初始化(*以及直接列表初始化*)，不能用于复制初始化(*以及复制列表初始化*)。(`explicit`复制构造函数不影响其他非`explicit`构造函数在复制初始化时的调用)

> 复制初始化的情况包括:
>
> 1. 使用`=`的初始化
> 2. 非引用类型的函数参数初始化
> 3. 返回值为非引用类型的函数返回时会对临时变量复制初始化
> 4. 按值抛出或捕获异常时

尽管`explicit`构造函数不会被用于隐式的类类型转换，但是仍然可以用`static_cast<>`进行显式转换。

> 简便理解可以将`explicit`作用归纳为两条：
>
> 1. 作用于构造函数时：不允许复制初始化(*以及复制列表初始化*)
> 2. 作用于`operator`自定义类型转换函数时：不允许隐式转换

***

理解直接初始化和复制初始化的一个区别：

比如有A，B，C三种自定义类型，类型B可由类型C隐式转换得到。某类的两个构造函数分别接受A，B两种类型。

在直接初始化时，会依次比较能否按照类型A，B调用构造函数。如果传参是类型C，则由于隐式转换，会调用接受类型B的构造函数。

在复制初始化时，构造函数的类型候选集就限定在A，B两种类型中，如果传参类型不符合A，B两种类型则无法调用构造函数，因此无法通过类型C调用构造函数。

若此时用`explicit`修饰接受类型A的构造函数，则在复制初始化时会将类型A从构造函数的类型候选集中移除，因此无法通过类型A调用构造函数。而在直接初始化时由于仍会依次比较每个构造函数的参数类型，因此不受影响。

***

类的非`const`静态成员变量不能类内初始化。(如下变量a)

类的`const`静态成员变量可以在类内初始化，也可以在类外定义并初始化。(只能选择一个地方赋初始值，如下变量b和c)

`static`只用于静态成员变量在类定义中的声明，而不用于该变量自身的定义，因此需要在类外定义该变量。(类比于`extern`)

> 类中的`static`对于成员变量相当于只声明不定义，而`friend`对于友元函数相当于(即使有定义也)不声明。

```C++
class cl {
public:
    static int a;
    static const int b;
    static const int c = 3;
    static constexpr int d = 4;
    // constexpr修饰的变量必须在声明时赋一个常量值。
    static const int e = 5;
};

int cl::a = 1;
const int cl::b = 2;
const int cl::c;
constexpr int cl::d;

int main () {
    const int &f= cl::a;
    // const int &g= cl::e; error: undefined reference to `cl::e'
    return 0;
}
```

静态成员可用于普通成员不能用的场景:

+ 静态成员变量可以是不完全类型。(比如在类内声明一个该类的静态对象，又如在cl类内声明`static int a[];`，在类外定义`int cl::a[10];`)
+ 静态成员变量可以作为该类成员函数的默认实参。(只要生命周期是全局的静态变量都可以作为函数的默认实参)

***

与类有关的变量名/函数名/类型名的查找优先级关系:

类外定义类的静态成员变量时，变量类型名可以是类的私有类型名。

类外定义类的成员函数时，函数返回值类型、函数参数类型以及函数大括号内的类型名和变量名，都可以是类的私有名称，且都优先从类域内查找，再从类外查找。

```C++
class cl {
    typedef int int_;
    static int_ init_a() { printf("init a\n"); return 1; }
    static int_ a; // 私有的静态成员变量也可以在类外定义。
};

cl::int_ cl::a = init_a();
// 从类名作用域定义的变量名或函数名开始，这条定义语句的剩余部分都在类的作用域之内，因此可以直接调用类的私有成员函数。
// 即使全局作用域内有init_a()同名函数，此处也会调用cl域内的函数，除非显式说明作用域::init_a()
// int a = cl::init_a(); error: 'init_a' is a private member of 'cl'
/******************************************************************/

class cl {
    using int_ = int;
public:
    int_ func(int_ a);
};

auto cl::func(int_ a) -> int_ { return a; }
// 尾置返回类型的声明也在cl的域内，即使int_是私有的类型名也可以使用。
// cl::int_ cl::func(int_ a) { return a; } 也可行，因为是类成员函数的定义，所以可以访问到私有的类型名
// 此时从形参类型名到大括号内出现的非形参变量名都会优先从类的作用域内查找，然后才在全局作用域查找
// 如果直接用cl::int_在类外定义变量则会报错。
/******************************************************************/

#include<stdio.h>

class cl {
    using int_ = int;
    int_ p = 1;
public:
    int_ func(int_ a);
};

int p = 2;
using int_ = float;

cl::int_ cl::func(int_ a) {
    int_ res = 0; res = a + p; return res;
    // int_和p都优先从cl域内查找。
}

int main () {
    cl a;
    printf("%d\n", a.func(10));
    // 打印11。
    return 0;
}
```

***

有默认参数的函数应该在函数声明时带上默认值，而在函数定义时不带默认值。

```C++
#include<stdio.h>

void func(int a = 1);
void func(int a = 1) {
    printf("%d\n", a);
}
// error: default argument given for parameter 1 of 'void func(int)'
// 正确 : void func(int a) {
int main () {
    func();
    return 0;
}
```

***
一个 lambda 函数具有如下形式：`[capture_list](parameter_list) -> return_type { function_body }`。

> + 参数列表和返回类型可以同时省略，但必须永远包含捕获列表和函数体。
> + 参数列表中可以指定默认参数。

注意成员函数中定义的 lambda 函数在**按值捕获**成员变量时仍可能会修改到成员变量实际的值。因为这种情况下实际作为 lambda 函数隐式入参的是`this`指针。

```C++
#include <iostream>

using namespace std;

class cl {
public:
    int a = 1;
    void fn() {
        auto lambda = [=](int i) {
        // 等效于 auto lambda = [&](int i)
        // 等效于 auto lambda = [this](int i)
            a = i;
        };
        lambda(2);
    }
};

int main() {
    cl a;
    a.fn();
    cout << a.a << endl; // 2
    return 0;
}
```

***

lambda 函数默认情况下不能修改到按值捕获的变量的值，因为编译器生成的等效闭包类中定义的 `operator()` 函数是默认带有 `const` 修饰符的。

```C++
void fn() {
    int i = 0;
    auto l = [i] {
        // i = 1;
        // error: cannot assign to a variable
        // captured by copy in a non-mutable lambda
    };
}
// fn() 等效于以下内容：
void fn() {
    int i = 0;

    class __lambda {
    public:
        __lambda(int i) : i{i} { }
        void operator()() const {
            // i = 1;
            // error: cannot assign to non-static data member
            // within const member function 'operator()'
        }
    private:
        int i;
    };

    __lambda l = __lambda{i};
}
```

如果希望能修改，需要在参数列表尾加上 `mutable` 关键字，此时编译器生成的等效闭包类中定义的 `operator()` 函数不会再带有 `const` 修饰符。

```C++
void gn() {
    int i = 0;
    auto l = [i]() mutable {
        i = 1;
    };
}
// gn() 等效于以下内容：
void gn() {
    int i = 0;

    class __lambda {
    public:
        __lambda(int i) : i{i} { }
        void operator()() {
            i = 1;
        }
    private:
        int i;
    };

    __lambda l = __lambda{i};
}
```

`mutable` 关键字的位置在参数列表之后，尾置返回类型的 `->` 符号之前。形如 `[capture_list](parameter_list) mutable -> return_type { function_body }`。这种情况下即使参数列表为空也不能省略参数列表两端的括号。

`mutable` 关键字修饰的 lambda 函数中按值捕获的变量发生的修改也会在两次不同的函数调用间传递下去。

```C++
#include <iostream>
using namespace std;

void fn() {
    int a = 1;
    [a]() {
        // ++a;
        // error: cannot assign to a variable
        // captured by copy in a non-mutable lambda
        cout << a << endl; // 1
    }();
    auto l = [a]() mutable {
        ++a;
        cout << a << endl;
    };
    l(); // 2
    l(); // 3
    cout << a << endl; // 1
}

int main() {
    fn();
    return 0;
}
```

***

lambda 函数捕获列表的形式：

|format|usage|
|:---|:---|
|`[]`|不捕获任何值。|
|`[names]`|*names* 是一个逗号分隔的列表，名字前如果有`&`则是按引用捕获，反之则是按值捕获。按引用捕获和按值捕获可以交替出现。|
|`[&]`|默认全部按引用捕获。|
|`[=]`|默认全部按值捕获。|
|`[&, identifier_list]`|*identifier_list* 是一个逗号分隔的列表，所有名字前**不能**加`&`，这些名字都是按值捕获，其余未列出的名字按引用捕获。|
|`[=, identifier_list]`|*identifier_list* 是一个逗号分隔的列表，所有名字前**必须**加`&`，这些名字都是按引用捕获，其余未列出的名字按值捕获。因为`this`**不能按引用捕获**，因此 *identifier_list* 中的名字不能包含`this`。|

***

+ lambda 函数不能捕获**静态生命周期**的对象。
+ 如果嵌套定义 lambda 函数，则当内层需要用到外层的局部变量时，需要逐层捕获。

```C++
#include <iostream>
using namespace std;

void fn() {
    int a = 1;
    auto outter = [a]() {
    // 不能定义为 auto outter = []()
    // 否则会导致内层无法捕获到局部变量 a
        static int b = 2;
        auto inner = [a]() {
        // 不能定义为 auto inner = [a, b]()
        // 因为 lambda 函数不需也不能捕获拥有静态生命周期的对象
            cout << a << " " << b << endl;
        };
    };
    outter();
}
```

***

当 lambda 函数需要自身捕获时（即 lambda 函数内部调用的某个函数其中一个参数是该 lambda 函数自身的引用）：

```C++
#include <iostream>
#include <functional>
using namespace std;

template <typename Func>
void fnImp(int n, Func &&func) {
    func(n);
}

// 1. 手动实现一个类似于 lambda 函数的定义
template <typename Func>
void fn1(int n, Func &&func) {
    class lambda {
        Func &func;
    public:
        lambda(Func &func) : func(func) { }
        void operator()(int n) const {
            if (n <= 0) {
                return;
            }
            func(n);
            fnImp(n - 1, *this);
        }
    };

    lambda _tmpLambda(func);
    fnImp(n, _tmpLambda);
}

// 2. 使用 std::function
template <typename Func>
void fn2(int n, Func &&func) {
    std::function<void(int)> lambda;
    lambda = [&func, &lambda](int n) {
        if (n <= 0) {
            return;
        }
        func(n);
        fnImp(n - 1, lambda);
    };
    fnImp(n, lambda);
}

int main() {
    fn1(5, [](int n) {
        cout << "In fn1 n is : " << n << endl;
    });
    cout << "****************" << endl;
    fn2(5, [](int n) {
        cout << "In fn2 n is : " << n << endl;
    });
    return 0;
}
```

***

当需要用 lambda 函数以 `const &` 类型捕获一个变量时，可以手动模拟一个 lambda 函数。

```C++
#include <iostream>
using namespace std;

class Cl {
public:
    void print(int i) {
        cout << "in non-const, i=" << i << endl;
    }

    void print(int i) const {
        cout << "in const, i=" << i << endl;
    }
};

template <typename Fn>
void print(Fn &&fn, int i) {
    fn(i);
}

int main() {
    Cl a;

    auto lambda = [&](int i) {
        a.print(i);
    };

    struct Functor {
        explicit Functor(const Cl &capCl) : capturedCl(capCl) { };
        void operator()(int i) const {
            capturedCl.print(i);
        }
        const Cl &capturedCl;
    };
    Functor functor(a);

    print(lambda, 1);   // in non-const, i=1
    print(functor, 2);  // in const, i=2
    return 0;
}
```

***

`delete []`作用于某类对象的数组指针时会按从后至前的顺序依次析构，最后再释放内存。

***

+ 在一个构造函数中，成员变量的初始化是在函数体执行之前完成的，且按照其在类中定义的顺序进行初始化。
+ 在一个析构函数中，成员变量的销毁是在函数体执行之后完成的，且按照初始化顺序的逆序进行销毁。

***

```C++
class cl {
    int a;
public:
    cl(int a = 0) : a(a) { }
};

cl a(cl(0));  // 无歧义
cl a(cl());   // 存在歧义，cl()可以是匿名创建的临时cl对象
              // 也可以是函数a声明中cl (*) ()类型的形参
cl a((cl())); // 加上括号可消除歧义，此处(cl())明确指代匿名创建的临时cl对象

```

***

模板中`<>`的`>`导致的大于号或右移操作运算符歧义问题

```C++
#include<stdio.h>

template<int N>
class cl {
    int arr[N];
    public:
    void sz() {
        printf("N : %d\n", N);
    }
};

template<typename T>
void fn(T &a) {
    a.sz();
}

template<int N>
void fn2() {
    printf("in fn2 N : %d\n", N);
}

int main() {
    cl<2>a;
    fn<cl<(4>>1)>>(a);
    // fn<cl<4>>1>>(a); 错误，会解析为(fn<cl<4>>) 1>>(a);
    fn2<2<1>();
    fn2<2>=1>();
    fn2<(2>1)>();
    // fn2<2>1>(); 错误，会解析为(fn2<2>) 1>();
    return 0;
}
```

***

模板参数分为三种类型：

1. **常量**模板参数(**constant** template parameter)
2. **类型**模板参数(**type** template parameter)
3. **模板**模板参数(**template** template parameter)

***

对于常量模板参数，其参数类型限定为以下几种：

1. 整型或枚举类型（包含作用域枚举`enum [struct|class]`）
2. 指针类型
3. 左值引用类型
4. (C++11新加入)`std::nullptr_t`类型

> 注意当常量模板参数的参数类型为指针类型或引用类型时，其取址或引用的模板实参变量必须要具有链接属性，即为全局变量。

不能使用**浮点类型**，**类类型**，**函数类型**，**数组类型**。

```C++
void f1() { }

template <class Fn, Fn f>
void f2() {
    f();
}

void f3() {
    // f2<decltype(f1), f1>();
    // 错误，此时Fn是函数类型
    // error: 'void()' is not a valid type
    // for a template non-type parameter
    f2<decltype((f1)), f1>();
    // 正确，此时Fn是引用类型
    f2<decltype(&f1), f1>();
    // 正确，此时Fn是指针类型
}
/****************************/
int arr[] = { 1, 2, 3 };
template <class Arr, Arr arr>
void f1() { }

void f2() {
    // f1<decltype(arr), arr>();
    // 错误，此时Arr是数组类型
    // error: 'int [3]' is not a valid type
    // for a template non-type parameter
    f1<decltype((arr)), arr>();
    // 正确，此时Arr是引用类型
    f1<decltype(&arr), &arr>();
    // 正确，此时Arr是指针类型

    int local_arr[] = { 1, 2, 3};
    // f1<decltype((local_arr)), local_arr>();
    // f1<decltype(&local_arr), &local_arr>();
    // error: 'local_arr' has no linkage
}
```

***

在实例化函数模板时，不必显式指明全部模板参数，可以只显式指明前一部分，然后利用自动推导得出后一部分的值。

```C++

#include<stdio.h>

template<typename T, T M>
void func(const char(&p)[M]){
    printf("%p\n", static_cast<const void*>(p));
}
int main() {
    func<int>("123");
    // 自动推导出模板参数M的值为4
    return 0;
}
```

***

类模板的成员函数只有在被使用到时才会实例化。这一特性使得即使某一特定类型不能符合该类模板的所有成员函数的操作要求，也可以实例化该类型的类模板，只是不去使用那些不符合操作要求的成员函数即可。

此即 **SFINAE** 原则。（**Substitution Failure Is Not An Error**）

***

函数模板实例的使用优先级与链接顺序有关。

```C++
// 1.cpp
#include<stdio.h>

template<typename T>
void func(T a) {
    printf("1 : %d\n", a);
}

void func();
int main() {
    func(5);
    func();
    return 0;
}
```

```C++
// 2.cpp
#include <stdio.h>

template<typename T>
void func(T a) {
    printf("2 : %d\n", a);
}

void func() {
    func(5);
}
```

如上，使用`g++ .\1.cpp -c`，`g++ .\2.cpp -c`分别得到`1.o`和`2.o`后：

+ 如果使用`g++ .\1.o .\2.o -o .\main.exe`，则程序输出结果为`1 : 5\n1 : 5\n`
+ 如果使用`g++ .\2.o .\1.o -o .\main.exe`，则程序输出结果为`2 : 5\n2 : 5\n`

> C++11中新加入了实例化声明，在C++11之前已经有实例化定义。
>
> 实例化声明形式为`extern template declaration`，实例化定义形式为`template declaration`。
>
> 实例化声明可能有多个，实例化定义有且只有一个。
>
> 如果在1.cpp加入声明`extern template void func(int);`，在2.pp中加入定义`template void func(int);`，则函数模板的实例化采用的是2.cpp中的函数模板。
>
> 执行`g++ .\1.cpp .\2.cpp -o main.exe`，得到的程序输出为`2 : 5\n2 : 5\n`
>
> (或也可声明为`extern template void func<int>(int);`，定义为`template void func<int>(int);`)
>
> 类模板的实例化定义会实例化该类模板的所有成员，因此显式实例化一个类模板时，必须确保类模板的所有成员符合操作要求。

***

在类模板外定义类模板的成员时，需注意从类名作用域定义的变量名或函数名开始才表示剩余部分都在类的作用域之内，此时不用指定模板实参，而在进入类的作用域之前都需要提供模板实参。

```C++
#include<stdio.h>

template<typename T>
class cl {
    public:
    const cl * func() const;
};


// 类外定义类模板成员函数时返回值类型需要提供模板实参
template<typename T>
const cl<T> *cl<T>::func() const {
    return this;
}

int main() {
    cl<int> a;
    printf("%p\n", static_cast<const void*>(a.func()));
    return 0;
}
```

***

C++11开始可以将模板类型参数声明为友元。

```C++
template<typename T>
class cl {
    friend T;
    // friend int;
};
```

> 友元声明的对象通常是函数或类，但是为了能用基础类型实例化上述类，也可以将基础类型作为友元声明的对象。
>
> ```C++
> // non-class friend type 'int' is a C++11 extension
> ```

***

`using`比`typedef`泛用性更广的一点体现在，`using`可以创建类模板的别名，而`typedef`不可以。

```C++
template <typename T, typename U>
class cl {
};

template <typename T>
using clt = cl<T, T>;
clt<int> a;

// template <typename T>
// typedef cl<T, T> U;
// error: a typedef cannot be a template.
```

注意模板声明不能用于局部作用域，因此如上用`using`创建类模板的类型别名时也不可在局部作用域中。

> ```C++
> // template declarations are only permitted at global, namespace, or class scope.
> ```

***

C++11开始可以为函数模板参数提供默认实参，在其之前只能为类模板参数提供默认实参。

> 即使一个类模板的所有模板参数都提供了默认实参，在使用类模板时都必须在类模板后接上一对尖括号。
>
> ```C++
> template <typename T = int, typename U = int>
> class cl {
> };
>
> int main() {
>
>     // cl a;
>     // error: use of class template 'cl' requires template arguments
>     cl<> a;
>     return 0;
> }
> ```

***

形如`T &`形式的函数模板只能接受左值实参，无法自动推导出能够接受右值实参的形式(`const T &`)，除非显式传入模板参数。

对于`T`/`const T`、`const T &`、`T &`、`const T &&`、`T &&`(以及`auto`/`const auto`、`const auto &`、`auto &`、`const auto &&`、`auto &&`)这五种形式：

+ 只有`auto &&`和`T &&`这种形式才能自动推导出带`const`的类型，其他形式自动推导出的类型都不会带`const`。
+ 只有`auto &&`和`T &&`这种形式才能自动推导出带`&`的类型，其他形式自动推导出的类型都不会带`&`。所有形式自动推导出的类型都不会带`&&`。

```C++
template <typename T>
void func(T &) { }
template <typename T>
void func2(const T &) { }

int main() {
    // func(1)
    // 错误，不能隐式推导类型T为const int
    func<const int>(1);
    // 正确，显式提供模板参数
    func2(1);
    // 正确，隐式推导类型T为int
    // ===========================
    const int a = 1;
    func(a);
    // 正确，隐式推导类型T为const int
    return 0;
}
```

***

模板匹配中遇到的问题：

```C++
#include <stdio.h>

template <typename T>
void forward(T &a) {
    printf("in func1\n");
}

template <typename T>
void forward(T &&a) {
    printf("in func2\n");
}

template void forward<int&>(int&);
```

上述代码在进行显式实例化模板的操作时，由于推导出的函数原型出现重复，理应出现报错的情况。在gcc 13.2编译下确实会报错` error: ambiguous template specialization 'forward<int&>' for 'void forward(int&)' `，但是在Clang17.0.1和msvc v19.37编译下都无任何报错提示。

```C++
#include <stdio.h>

template <typename T>
T && forward(T &a) {
    printf("in func1\n");
    return (T &&)a;
}

template <typename T>
T && forward(T &&a) {
    printf("in func2\n");
    return (T &&)a;
}

template int& forward<int&>(int&);
```

上述代码相较于前一段只修改了返回值类型，但是现在用GCC编译器可以成功编译，实例化后的函数会匹配到第二个函数模板。而Clang和msvc编译出的代码会匹配到第一个函数模板。

```C++
int main() {
    int a = 1;
    forward<int&>(a);
    return 0;
}
```

若将上述代码添加于前一段代码之后，则此处函数调用所使用的实例，无论是GCC还是Clang还是msvc编译出的代码都是使用第一个函数模板实例化出的函数。

综上，在代码编写中，应当尽量避免出现函数模板实例化之后的函数原型出现重复的情况，否则函数匹配的情况是未知的，既有可能匹配向重复的原型中任意一个函数实现，也有可能无法匹配到任何函数实现。

***

在考虑模板的场景下重载决议选择最终调用的函数的优先级：

1. 如果候选集中只有一个最佳函数，则选择该函数。
2. 如果候选集中有多个并列的最佳函数，且最佳函数中只有一个非模板函数，则选择该非模板函数。
3. 如果候选集中有多个并列的最佳函数，且所有最佳函数都为模板函数，则选择最为特化的模板函数。
4. 否则出现二义性调用。

```C++
#include <iostream>
using namespace std;

template<typename T>
void fn(const T &){
    cout << "const T &" << endl;
}

template<typename T>
void fn(T &&){
    cout << "T &&" << endl;
}

int main(){
    int a = 1;
    const int b = 2;

    fn(a); // T &&
    // fn(const int &) 和 fn(int &)比较
    // 前者多余底层 const，因此后者更佳
    fn(b); // const T &
    // fn(const int &) 和 fn(const int &)比较
    // const T & 比 T && 更特化，前者更佳
    fn(static_cast<int &&>(a)); // T &&
    // fn(const int &) 和 fn(int &&)比较
    // 前者多余底层 const，因此后者更佳
    fn(static_cast<const int &&>(b)); // T &&
    // fn(const int &) 和 fn(const int &&)比较
    // 传入的实参是右值，因此后者更佳
}
```

***

在判断谁 **更特化(more specialized)** 时，类模板和函数模板的判断策略稍有不同。

+ 类模板在类型推导时不能触发引用折叠，在比较特化程度时不能忽略引用

  ```C++
  #include <iostream>
  using namespace std;

  template <class T>
  struct st {
      static void pr() { cout << "in st1" << endl; }
  };

  template <class T>
  struct st<T *> {
      static void pr() { cout << "in st2" << endl; }
  };

  template <class T>
  struct st<const T &> {
      static void pr() { cout << "in st3" << endl; }
  };

  int main() {
      st<int *>::pr(); // in st2
      return 0;
  }
  ```

  对于以上代码来说，`st1`的类型取自定义的 class 类型`T`时，`st2`的类型不论取什么都无法得到`T`，反之`st2`的类型取`T`时，`st1`的类型取`T *`即可得到`T *`，因此`st2`接受的范围是`st1`接受的范围的子集，因此说`st2`更特化。

  对于`st2`和`st3`来说，`st2`的类型取任意类型`T`时，`st3`的类型不论取什么都无法得到与`T *`一致的类型，反之`st3`的类型取任意类型`T`时，`st2`的类型不论取什么都无法得到与`const T &`一致的类型，因此说`st2`与`st3`的特化程度相同。

  `st<int *>::pr()`无法选取到`st3`，因为对于`const T &`来说无论`T`取什么类型都无法得到与`int *`一致的类型。

+ 函数模板在类型推导时可以触发引用折叠，在比较特化程度时，需要先忽略所有引用（左值引用和右值引用），再忽略底层cv修饰符，然后比较剩下类型的特化程度。如果剩下类型的特化程度相等，则再带上引用和底层cv修饰符来比较，即左值引用比右值引用更特化，底层cv修饰符更多的更特化。

  > + If A was lvalue reference and P was rvalue reference, A is considered to be more specialized than P.
  > + If A was more cv-qualified than P, A is considered to be more specialized than P.

  ```C++
  #include <iostream>
  using namespace std;

  template <class T>
  void fn(T *) {
      cout << "in fn1" << endl;
  }

  template <class T>
  void fn(const T &) {
      cout << "in fn2" << endl;
  }

  int main() {
      int *p = nullptr;
      fn(p); // in fn1
      return 0;
  }
  ```

  对于以上代码来说，`fn1`和`fn2`比较特化程度时，把`fn2`的形参类型忽略引用，再忽略底层cv修饰符，得到`T`类型。`T *`类型比`T`类型更特化，因此`fn1`比`fn2`更特化。

  ```C++
  #include <iostream>
  using namespace std;

  template <typename T>
  void fun(const T &) {
      std::cout << "1" << std::endl;
  }

  template <typename T>
  void fun(T &) {
      std::cout << "2" << std::endl;
  }
  template <typename T>
  void fun(const T &&) {
      std::cout << "3" << std::endl;
  }

  template <typename T>
  void fun(T &&) {
      std::cout << "4" << std::endl;
  }

  int main() {
      fun<const int &>(1);
      return 0;
  }
  ```

  对于以上代码来说，`fun`显式传入`const int &`模板实参后，得到的函数形参类型都为`const int &`，函数原型相同。因此需要判断`const T &`、`T &`、`const T &&`、`T &&`的特化程度。

  由上至下依次注释每个函数模板，在gcc和msvc中依次显式1，2，3，4。在clang21.1.0下，注释掉第一个之后会出现二义性调用报错，因为clang将第二个模板和第三个模板视为同等程度的特化。

  推测造成这种差异现象是因为不同编译器对于"左值引用比右值引用更特化"与"底层cv修饰符更多的更特化"这两条规则间的优先级判定不同：

  + 对于gcc和msvc来说，引用的判断优先级更高，因此`T &`比`const T &&`更特化。
  + 对于clang来说，引用和cv修饰符的判断优先级相等，因此`T &`与`const T &&`是同等程度的特化。

  函数模板在判断特化程度时，不能带入数组可以退化成指针的观点来比较。

  ```C++
  #include <iostream>
  using namespace std;

  template <class T>
  void fn(T *) {
      cout << "in fn1" << endl;
  }

  template <class T, int N>
  void fn(T (&)[N]) {
      cout << "in fn2" << endl;
  }

  int main() {
      int a[4];
      fn(a);
      // error: call to 'fn' is ambiguous
      // fn1 和 fn2 的特化程度相同
      // 不能理解为 T * 可以接受 T[N] 类型的参数，所以 T[N] 就更特化
      // 实际上 T * 和 T[N] 在覆盖的类型范围上互不为子集，因此同等特化
      return 0;
  }
  ```

***

当偏特化的类模板参数列表中有`typename`关键字修饰的模板参数时，在实例化模板选择偏特化对象的时候，该类模板`typename`关键字修饰的模板参数会被替换成实际的类型来参与特化程度的比较。

```C++
#include <iostream>
using namespace std;

template <class T>
struct get_type {
    using type = T;
};

template <class T, class U>
struct st {
    static void print() { cout << "in st1" << endl; }
};

template <class T>
struct st<T, void> {
    static void print() { cout << "in st2" << endl; }
};

template <class T>
struct st<T, typename get_type<T>::type> {
    static void print() { cout << "in st3" << endl; }
};

int main() {
    st<void, void>::print();
    // error: ambiguous partial specializations of 'st<void, void>'
    // st3 的特化程度和 st2 的特化程度相同
    // 因为 st3 的第二个模板参数在实例化的时候直接被等效替换成了 void 类型
    return 0;
}
```

***

函数模板在自动推导模板参数的时候可以运用引用折叠。

```C++
template <typename T>
void fn(T &&) {
};

int main() {
    int a = 0;
    fn(a);
    // void fn<int&>(int&)
}
```

类模板在进行特化模板选择的时候，不会运用引用折叠。

```C++
#include<stdio.h>
template <typename T>
struct rm {
    static void pr(){ printf("1\n"); }
};

template <typename T>
struct rm<T&> {
    static void pr(){ printf("2\n"); }
};

template <typename T>
struct rm<T&&> {
    static void pr(){ printf("3\n"); }
};

int main() {
    using a = int&;
    using b = a&&;
    using c = rm<void>&&;
    rm<b>::pr();
    rm<c>::pr();
    // 打印2 3
    // 若注释掉第二个模板，则打印1 3而不是打印3 3
    return 0;
}
```

***

会触发引用折叠的地方：

+ 用`typedef`或`using`定义的引用类型别名声明引用变量时
+ 函数模板显式传入模板参数时
+ `T &&`函数模板自动推导模板参数类型时
+ `auto &&`自动推导类型时

> 类模板显式传入模板参数时是在匹配最优选择，此时**不会**触发引用折叠(否则不能实现`remove_reference`)
>
> 除了`T &&`形式以外的其他形式(如`T &`、`const T &`、`const T &&`)函数模板自动推导模板参数类型时**都不会**触发引用折叠
>
> 除了`auto &&`形式以外的其他形式(如`auto &`、`const auto &`、`const auto &&`)自动推导类型时**都不会**触发引用折叠

```C++
template<class T>
void fn(const T &&) { }

int main() {
    int a = 1;
    // fn(a);  错误，无法自动推导T类型为int &
    fn<int &>(a);
}
```

***

注意对于模板形参`const T &&`而言，如果实参T的类型是`int &`，则形参类型不是`const int &`，而是`int &`。

> 该模板形参可以写作`T const &&`这种形式，带入实参T的类型之后得到`int & const &&`，由于`&`类型默认顶层`const`，所以前式`const`相当于无效，再加上引用折叠，即得到`int &`。
>
> 在以下两种场景可能会得到带顶层`const`的引用类型：
>
> + 用`typedef`或`using`定义的引用类型别名声明引用变量时
> + 函数模板显式传入模板参数时
>
> 此时前者会给出warning(*'const' qualifier on reference type has no effect*)，后者完全合法。
>
> 不能单独声明有顶层`const`的引用变量，如`int && const a = 1;` (error: 'const' qualifier may not be applied to a reference)。

***

显式实例化函数模板的时候不能出现一样的函数原型，但是在函数模板调用的时候可以有一样的函数原型，此时会选出最特例化的一个模板进行实例化，否则调用有歧义。

已知"更特例化"的情况：

+ `T &`比`T &&`更特例化(因为右值引用模板可以实例化为左值引用或右值引用，相对更泛用)
+ `T *`比`const T&`更特例化
+ 模板参数更少的模板更特例化
+ 非可变参数模板比可变参数模板更特例化

```C++
#include<stdio.h>
template <typename T>
void func(T&) {
    printf("1\n");
}

template <typename T>
void func(T&&) {
    printf("2\n");
}

// template void func<int&>(int&);
// 此处模板实例化会得到一样的函数原型，在gcc中报错，在clang和msvc中选择实例化第一个模板

int main() {
    int a = 1;
    func<int&>(a);
    // 函数调用时，虽然函数原型都相同，但第一个模板更特例化，因此会无歧义实例化第一个模板
    return 0;
}
```

***

C风格类型转换后得到的表达式一般意义上都是右值，`(T &)`形式的类型转换可以得到左值表达式。

允许左值向右值转换，但是不允许右值向非`const`说明的左值转换。

```C++
int a = 1;
int *p = &(int &)a;              // 正确
int *q = &(int &&)a;             // error: cannot take the address of an rvalue of type 'int'.
int b = (const int&)(int&&)a;    // 正确
int c = (int&)(int&&)a;          // error: '&' requires l-value.
const int *d = &(const int &)1;  // warning: temporary whose address is used as value of local variable 'd'
                                 // will be destroyed at the end of the full-expression.
```

***

`std::vector`在realloc扩容的时候，转移旧成员到新地址用的是`std::move_if_noexcept`，即如果成员的移动函数定义为了`noexcept`则调用移动函数，否则调用复制函数。

```C++
#include <stdio.h>
#include <utility>
class cl;
const cl &move_if_noexcept(cl &a) { return (cl&&)a; }

class cl {
    public:
    cl() {
        printf("normal init %p\n", (void*)this);
    }
    cl(const cl &) {
        printf("copy init %p\n", (void*)this);
    }
    // remove noexcept
    cl(cl &&) {
        printf("move init %p\n", (void*)this);
    }
    ~cl() {
        printf("destruct %p\n", (void*)this);
    }

};

int main() {
    cl a;                              // normal init
    cl b = std::move(a);               // move init
    cl c = std::move_if_noexcept(a);   // copy init
    cl d = move_if_noexcept(a);        // copy init
    cl e = (const cl &)(cl &&)a;       // copy init
    return 0;
}
```

***

函数模板可以被另一个同名函数模板或非模板函数重载。在进行匹配时，如果函数调用处与一个非模板函数和若干个函数模板都达到最佳匹配，则选择非模板函数。

> 此处 "都达到最佳匹配" 指的是候选集中任一函数**每个参数**的匹配都不劣于其他函数参数的匹配程度。

```C++
#include <stdio.h>

void fn(char, char) { printf("1\n"); }

template <typename T>
void fn(short, T) { printf("2\n"); }

int main(void) {
    fn(char(1), short(1));
    // error: call of overloaded 'fn(char, short int)' is ambiguous.
    return 0;
}
```

***

+ `catch`接受的参数类型要能**精确匹配**到`throw`抛出的类型，否则会按函数调用栈逐级向上检查可以捕获异常的地方，如果异常最终也未被捕获则会触发运行时错误。

  > `throw`抛出的类型若是需要经过提升或转换才能得到`catch`接受的参数类型，则不被允许匹配。

+ 类类型异常对象将在与其对应的`catch`结束处被销毁。(若`catch`结束处没有`throw;`)

  > 理解异常的生命周期可以把`throw` - `catch`理解为函数传参的过程，起始`throw`处即为传递实参，最外层的`catch`执行完时即为函数调用完成时。

```C++
#include <stdio.h>
#include <stdlib.h>
#include <iostream>
#include <string>
int count = 0;
class cl {
    public:
    int a;
    int c;
    cl(int a = 0) : a(a), c(count++) {  }
    cl(const cl& a) : a(a.a), c(count++) { }
    ~cl() { printf("destruct %d\n", c); }
};

void fn3() {
    throw cl(3);
    // throw cl(3).a;
    // 若是 throw cl(3).a; 则此时临时变量cl(3)已经被销毁
}

void fn2() {
    try {
        fn3();
    } catch(const char *a) {
        printf("%s\n", a);
    } catch(const std::string &e) {
        std::cout << e.c_str() << "\n";
    }
}

void fn1() {
    try {
        fn2();
    } catch(int a) {
        printf("%d\n", a);
    } catch(cl a) {
        printf("%d\n", a.a);
        // 先销毁局部变量a，再销毁异常抛出处的cl(3)
        // 类比函数调用完时先销毁局部变量，再销毁函数调用处传入的临时变量实参
    }
}

int main() {
    fn1();
    return 0;
}
```

***

`catch`时捕获的异常参数类型若不为引用，对接受到的异常值做出任何修改之后再`throw`到上层调用处，上层调用处仍为最原始的值，相当于只是修改了临时变量。

```C++
#include <stdio.h>
#include <stdlib.h>
#include <iostream>
#include <string>
int count = 0;
class cl {
    public:
    int a;
    int c;
    cl(int a = 0) : a(a), c(count++) {  }
    cl(const cl& a) : a(a.a), c(count++) { }
    ~cl() { printf("destruct %d\n", c); }
};

void fn3() {
    throw cl(3);
}

void fn2() {
    try {
        fn3();
    } catch(cl a) {
    // 若上行改为cl &a则最终输出2
        a.a = 2;
        throw;
    }
}

void fn1() {
    try {
        fn2();
    } catch(cl a) {
        printf("%d\n", a.a);
    // 输出3
    }
}

int main() {
    fn1();
    // 输出:
    // destruct 1
    // 3
    // destruct 2
    // destruct 0
    //
    // 当不再继续 thorw;
    // 即到达最外层 catch 时，才会析构最初用于构造异常的临时对象
    return 0;
}

/*********************************************************/

#include <iostream>
using namespace std;

int cnt = 0;
class cl {
    int ord;
public:
    cl() { ord = ++cnt; cout << "default init " << ord << endl; }
    cl(const cl &) { ord = ++cnt; cout << "copy init " << ord << endl; }
    cl(cl &&) { ord = ++cnt; cout << "move init " << ord << endl; }
    ~cl() { cout << "destruct " << ord << endl; }
};

void fn() {
    cl a;
    try {
        try {
            cl b;
            throw b;                // 1st
        } catch (cl &e) {
            throw e;                // 2nd
        }
    } catch (cl) {

    }
    try {
        throw a;                    // 3rd
    } catch (cl) {

    }
}

int main() {
    fn();
    return 0;
}

// 输出:
// default init 1       -> 默认构造 a
// default init 2       -> 默认构造 b
// move init 3          -> 移动初始化 1st 异常对象
// destruct 2           -> 析构 b
// copy init 4          -> 复制初始化 2nd 异常对象
// destruct 3           -> 析构 1st 异常对象
// copy init 5          -> 复制初始化 2nd catch 对象
// destruct 5           -> 析构 2nd catch 对象
// destruct 4           -> 析构 2nd 异常对象
// copy init 6          -> 复制初始化 3rd 异常对象
// copy init 7          -> 复制初始化 3rd catch 对象
// destruct 7           -> 析构 3rd catch 对象
// destruct 6           -> 析构 3rd 异常对象
// destruct 1           -> 析构a
```

***

异常参数生命周期：

```C++
#include <stdio.h>
#include <iostream>
#include <string>
int count = 0;
class cl {
    public:
    int a;
    int c;
    cl(int a = 0) : a(a), c(count++) { printf("init %d\n", c); }
    cl(const cl& a) : a(a.a), c(count++) { printf("copy %d\n", c); }
    ~cl() { printf("destruct %d\n", c); }
};

void fn3() {
    cl a(3);
    bool cond;
    std::cin >> cond;
    if(cond) {
        throw a;
    }
    else {
        printf("%d\n", a.a);
    }
}

void fn2() {
    try {
        fn3();
    } catch(cl a) {
        printf("fn2 %d\n", a.a);
        throw;
    }
}

void fn1() {
    try {
        fn2();
    } catch(cl a) {
        printf("fn1 %d\n", a.a);
    }
}

int main() {
    fn1();
    return 0;
}
// 输出结果为:
// init 0
// copy 1---------------将异常参数复制到一个既不在栈也不在堆的空间上
// destruct 0-----------执行到throw处类比于函数执行到return处，在将返回值赋予临时量后会析构该函数内的所有局部变量
// copy 2
// fn2 3
// destruct 2-----------若catch语块末有throw; 则不会析构最开始的异常参数
// copy 3
// fn1 3
// destruct 3
// destruct 1-----------若catch语块末没有throw; 则编译器会在此生成最初传入的异常参数的析构函数
```

***

`cin`，`cout`的效率提升办法:

+ `std::ios_base::sync_with_stdio(false);` 用于解绑`iostream`和`stdio.h`，使用此语句之后不能再混用这两个库中的函数。
+ `std::cin.tie(nullptr);` 用于解除每次`std::cin`前的强制`std::flush`操作，使用此语句之后可能会在执行`cin`时看不到本该`cout`出现的内容。
+ 用`"\n"`替代`std::endl`，注意最后需要手动添加`std::flush`，否则可能会无法显示全部内容。

执行以上操作后`cin`，`cout`与`scanf`，`printf`的效率基本不相上下，甚至更快，因为不用再在运行时解析字符串来确定参数数量和格式。

***

类模板和友元：

+ 一对一友好关系：

  ```C++
  #include <stdio.h>

  template <typename T>
  struct st1;
  template <typename T>
  void fn(const st1<T> &);
  template <typename T>
  struct st2;

  template <typename T>
  struct st1 {
      friend void fn<T>(const st1<T>&);
      friend st2<T>;
      st1(int a) : a(a) { }
      private:
      int a;
  };

  template <typename T>
  struct st2 {
      template <typename U>
      void fn(const st1<T> &);
  };

  template <typename T>
  template <typename U>
  void st2<T>::fn(const st1<T> &a) { printf("%d\n", a.a); }

  template <typename T>
  void fn(const st1<T> &a) {
      printf("%d\n", a.a);
  }

  int main() {
      st1<int> a(3);
      fn(a);
      st2<int> b;
      b.fn<float>(a);
      return 0;
  }
  ```

+ 一对多友好关系：

  ```C++
  #include <stdio.h>

  template <typename T>
  void fn(const T&);
  template <typename T>
  struct st2;

  template <typename T>
  struct st1 {
      template <typename U>
      friend void fn(const U&);
      template <typename U>
      friend struct st2;
      // 注意这里不能声明为 template <typename U> friend st2<U>;
      // error: friend type templates must use an elaborated type.
      st1(int a) : a(a) { }
      private:
      int a;
  };

  template <typename T>
  void fn(const T& a) {
      printf("%d\n", a.a);
  }

  template <typename T>
  struct st2 {
      template <typename U>
      void fn(const st1<U> &);
  };

  template <typename T>
  template <typename U>
  void st2<T>::fn(const st1<U> &a) { printf("%d\n", a.a); }

  int main() {
      st1<int> a(3);
      fn(a);
      st2<float> b;
      b.fn(a);
      return 0;
  }
  ```

***

在被声明为不抛出异常的函数中，`noexcept`等价于`throw()`。

`noexcept`应当出现在函数的**所有**声明语句和定义语句中，否则一次也不应当出现。可以在函数指针的声明中说明`noexcept`。

C++11中析构函数默认带有`noexcept`，即使没有显式标注出来。若实需抛出异常则应当标注`noexcept(false)`。

> 析构函数默认不抛出异常是因为如果同时存在析构和手动`throw`时，会抛出两次异常，导致`catch`处漏接一个异常。
>
> ```C++
> #include <iostream>
> using namespace std;
>
> class cl {
> public:
>     cl() = default;
>     ~cl() noexcept(false) { throw "destruct false"; }
> };
>
> int main()
> {
>     try {
>         cl a;
>         // throw "try false";
>     } catch (const char *e) {
>         cout << "in exception: " << e << endl;
>     }
>     return 0;
> }
> // 当 try 内未手动 throw 时程序可以正常执行
> // 输出 in exception: destruct false
> // 当取消掉上述注释，执行手动 throw 时
> // 报错 terminate called after throwing an instance of 'char const*'
> ```

`noexcept`说明符需要在`const`之后，在类的构造函数的初始值列表、函数尾置返回类型、`overrride`和`final`说明符及虚函数的`=0`之前。

> ```C++
> //==============1==============
> cl(int a) noexcept : a(a) { }
>
> //==============2==============
> struct Base {
>     virtual void vfn() const;
> };
>
> struct A : Base {
>     auto vfn() const noexcept -> void override = 0;
> };
> ```

通常情况下大多数场景都不必特意标注`noexcept`，唯有在创建移动构造函数和移动赋值运算符函数时必须标注`noexcept`，以提高自定义类在STL容器中的性能。

+ 如果一个函数被标注为`noexcept`或编译器可以根据已有信息推断其不会抛出异常，那么当它被调用时，调用方不会再考虑调用这个函数过程中触发异常时需要清理调用方内此前定义的带有非平凡析构函数的局部类对象的场景。
+ 如果一个函数被标注为`noexcept`，那么当它调用其他函数时，会增加对任何场景下的异常都触发`std::terminate`的实现。

从C++17开始，`noexcept`正式成为函数类型(*function type*)的一部分，函数指针的类型检查变得更加严格：

+ 带有`noexcept`的函数指针只能指向`noexcept`标注的函数
+ 不带`noexcept`的函数指针可以指向`noexcept`标注的函数

```C++
struct st {
    void fn1() const noexcept { }
    void fn2() const { }
};

int main() {
    st a;
    auto st::*p1 = &st::fn1;
    // C++11/14: void (st::*p)() const
    // C++17   : void (st::*p)() const noexcept

    void (st::*p2)() const = &st::fn1;

    // void (st::*p3)() const noexcept = &st::fn2;
    // error: different exception specifications
    // a value of type "void (st::*)() const" cannot be used to initialize
    // an entity of type "void (st::*)() const noexcept"
    return 0;
}
```

***

自定义范围表达式的实现要点：必须要有名为`begin`和`end`的成员函数，返回指针。

> 注意`begin`和`end`函数的返回值类型必须相同。(*return types for 'begin' and 'end' functions used in a range-based 'for' statement must be the same*)

```C++
#include <iostream>

class cl2 {
    int a;
    public:
    cl2(int a = 0) : a(a) { }
    friend std::ostream &operator<<(std::ostream &, const cl2&);
};

template <typename T>
class cl {
public:
    T *a;
    int size;
    cl(int n) : size(n) { a = new T[size]; for(int i = 0; i < size; i++) a[i] = T(i); }
    const T *begin() const { return a; }
    const T *end() const { return a + size; }
    cl(const cl&) = delete;
    cl operator=(const cl&) = delete;
    ~cl() { delete[] a; }
};

std::ostream & operator<<(std::ostream &o, const cl2& a) {
    std::cout << a.a;
    return o;
}

int main () {
    cl<cl2> a(4);
    for(const auto &i : a) {
        std::cout << i << "\n";
    }
    std::cout << std::flush;
    return 0;
}
```

***

特化的函数模板只有在源模板被选中的时候才会考虑是否被选择。如下，虽然fn2相对来说是最适配的一个模板，但是由于fn1和fn3之间选择了fn3，因此不会再进一步匹配到fn2。

```C++
#include <iostream>

using std::cout;
using std::endl;

template <typename T>
void fn(T) { cout << "fn1" << endl; }

template <>
void fn(int *) { cout << "fn2" << endl; }

template <typename T>
void fn(T *) { cout << "fn3" << endl; }

// 先定义fn2后定义fn3，因此fn2特化的源模板只能是fn1
// 若交换fn2和fn3的定义顺序，此时fn2特化的源模板是fn3

int main() {
    int *p = nullptr;
    fn(p);
    // fn3
    return 0;
}
```

***

列表初始化器的一种实现方式：

```C++
#include <iostream>

using std::cout;
using std::endl;

template <typename T>
class Initializer {
private:
    T* _List;
    size_t len;

public:
    Initializer()
        : _List(nullptr), len(0) {}

    template <typename... _Rest>
    Initializer(T _first, _Rest... _rest)
        : _List(new T[sizeof...(_rest) + 1]{_first, _rest...}),
          len(sizeof...(_rest) + 1) {}

    Initializer<T>& operator=(Initializer<T> &&) = delete;
    // move operator [Implement your own if you want.]

    Initializer<T>& operator=(const Initializer<T>& ) = delete;
    // copy operator [Implement your own if you want.]

    const T operator[] (size_t index) const noexcept
        { return _List[index]; }
    T& operator[] (size_t index) noexcept
        { return _List[index]; }

    const T* begin() const noexcept
        { return _List; }
    T* begin() noexcept
        { return _List; }

    const T* end() const noexcept
        { return &_List[len]; }
    T* end() noexcept
        { return &_List[len]; }

    size_t length() const noexcept
        { return len; }

    ~Initializer() noexcept
        { _List != nullptr ? delete[] _List : void(0); }
};

void func(Initializer<int> list) {
    for(auto i : list) {
        cout << i <<endl;
    }
}

int main() {
    func({ 1, 2, 3 });
    return 0;
}
```

***

未出现在函数形参声明列表末尾的函数参数包不能自动推导对应的模板参数包类型。

```C++
template<typename T, typename U, typename ...Args>
void fn(T, Args..., U) { }

int main () {
    // fn<int, int>(1, 2, 3);
    // 错误，不能自动推导模板参数包Args的类型
    // note: candidate function [with T = int, U = int, Args = <>] not viable.
    fn<int, int, int>(1, 2, 3); // 正确
    return 0;
}
/****************************************************************************/
template<typename T, typename ...Args, typename U>
void fn(T, Args..., U = 0) { }

int main () {
    // fn<int, int, int>(1, 2, 3);
    // 错误，不能自动推导模板参数U的类型
    // 第一个int是T的类型，第二个和第三个int是模板参数包Args的类型
    // 模板参数包在模板参数列表中间，因此无法显式指定模板参数U的类型
    fn<int, int, int>(1, 2, 3, 4); // 正确，自动推导出U的类型为int
    return 0;
}
/****************************************************************************/
template<typename R1, typename ...A1, typename R2, typename ...A2>
void fn(R1(*)(A1...), R2(*)(A2...)) { }

int main () {
    using T1 = void(*)(int);
    using T2 = double(*)(char *, float);
    T1 p1 = nullptr;
    T2 p2 = nullptr;
    fn(p1, p2);
    // void fn<void, int, double, char *, float>(void (*)(int), double (*)(char *, float))
    // 无法显式指定模板实参，只能在使用模板函数的时候自动推导模板参数类型
    return 0;
}
/****************************************************************************/
template<typename T, typename U>
struct st;

template<typename R1, typename ...A1, typename R2, typename ...A2>
struct st<R1(*)(A1...), R2(*)(A2...)> {

};

using T1 = void(*)(int);
using T2 = double(*)(char *, float);

st<T1, T2> a;
// 类模板偏特化选择。其源模板不需要完整实现，只需要声明即可。
// 普通的类模板不能把模板参数包置于模板形参列表中间位置。
// (普通的类模板)template parameter pack must be the last template parameter.
```

***

C++中的可变参数包：

说明一个形参包有两种形式：

+ 模板形参包：`typename... Args`，其中`Args`可用于包展开
+ 函数形参包：`Args &&...args` | `const Args &...args`，其中`args`可用于包展开

> 注意在说明函数形参包时最好加上形参包的名字。因为`...`会与C风格的可变参数列表产生歧义。
>
> 如下代码，第一个`...`会被直接解析为可变参数列表，第二个`...`在gcc中被解析为包展开，而在clang中直接报错 *error: '...' must be innermost component of anonymous pack declaration.*
>
> 如果本意是让第一个`...`解析为函数形参包，则应显式加上形参包的名字，如`void fn(Ret(*(... f)())...)`，这样第二个`...`就会被解析为可变参数列表。
>
> ```C++
> template <typename... Ret>
> void fn(Ret(*(...))()...) {
> }
> ```

至少包含一个形参包的表达式被称作**模式**(*pattern*)，模式加上`...`即为包展开。模式与普通的语句可被`,`分隔开，但不会被`+`等符号分隔开。

包展开时各个模式实例通常以`,`分隔，在对齐说明符`alignas`中则是以空格分隔。

如果两个形参包在同一模式中出现，那么这两个形参包在包展开时长度必须相同且将同时展开。

```C++
template<typename...>
struct Tuple {};

template<typename T1, typename T2>
struct Pair {};

template<typename... Args1>
struct zip {
    template<typename... Args2>
    struct with {
        using type = Tuple<Pair<Args1, Args2>...>;
    };
};

using pack1 = zip<short, int>::with<unsigned short, unsigned>::type;
// 展开为：
// Tuple<Pair<short, unsigned short>, Pair<int, unsigned int>>

// using pack2 = zip<short>::with<unsigned short, unsigned>::type;
// error: mismatched argument pack lengths while expanding 'Pair<Args1, Args2>'
```

如果一个包展开嵌套在另一个包展开中，那么在处理外层包展开时每次都会进行完整的内层包展开。

```C++
#include <iostream>
#include <string>

template<typename... Args>
std::string h(Args... args) {
    std::string res = "|";
    res += (std::string(args) + ... + "|");
    return res;
}

template<typename... Args>
void g(Args... args) {
    ((std::cout << args << std::endl), ...);
}

template<typename... Args>
void f(Args... args) {
    g(args + h(args...)...);
    // 展开为：
    // g("a" + h("a", "b", "c"), "b" + h("a", "b", "c"), "c" + h("a", "b", "c"));
}

int main() {
    f("a", "b", "c");
    // a|abc|
    // b|abc|
    // c|abc|
    return 0;
}
```

包展开的常见场景：

+ 函数 / 模板的参数列表
+ 直接初始化的 `()` 中 / 列表初始化的 `{}` 中
+ lambda 表达式的捕获列表 `[]` 中
+ `alignas` 对齐说明符中
+ 基类列表和构造函数的初始值列表中

```C++
template<typename... T>
struct Align {
    alignas(T...) unsigned char buffer[128];
};

Align<int, short> a; // 展开后的对齐说明符是 alignas(int) alignas(short)
```

C++17 引入折叠表达式后，包展开也可以发生在折叠表达式中。

+ 一元右折叠：`(Args op ...)` 展开后为 `(Arg_1 op (... op (Arg_N-1 op Arg_N)))`
+ 一元左折叠：`(... op Args)` 展开后为 `(((Arg_1 op Arg_2) op ...) op Arg_N)`
+ 二元右折叠：`(Args op ... op I)` 展开后为 `(Arg_1 op (... op (Arg_N−1 op (Arg_N op I))))`
+ 二元左折叠：`(I op ... op Args)` 展开后为 `((((I op Arg_1) op Arg_2) op ...) op Arg_N)`

折叠表达式的两端需要加上`()`。二元折叠和一元折叠的区别仅在于二元折叠多了一个初始值`I`。

一元折叠用于长度为零的包展开时，只能使用下列运算符：

1. 逻辑与(`&&`)，空包的值是 `true`
2. 逻辑或(`||`)，空包的值是 `false`
3. 逗号运算符(`,`)，空包的值是 `void()`

```C++
template <typename T>
void print(T &&arg) {
    cout << arg << endl;
}

template<typename... T>
void fn(T &&...args) {
    // 引入折叠表达式后的新写法：
    (print(args), ...);
}

template<typename... T>
void gn(T &&...args) {
    // 老式实现：
    int foo[] = { (print(args), 0)... };
    (void)foo;
}
```

***

参数包展开的两种形式：

```C++
#include <iostream>

void f(...) {

}
template <typename T>
int g(T &&a) {
    std::cout << a << " ";
    return 0;
}

template <typename ...Args>
void fn(Args &&...args) {
    f(1 + g(args)...); // 或 f((g(args) + 1)...);
    // 参数包可以在函数实参/模板实参中展开
    // 展开后为 f(1 + g(arg_1), 1 + g(arg_2), ... 1 + g(arg_n));
    // 输出顺序由编译器对函数传参的求值顺序确定
    std::cout << std::endl;
    int a[sizeof...(args)] = { (g(args), 0)... };
    // 参数包可以在括号初始化器内展开
    // 展开后为 int a[] = { (g(arg_1), 0), (g(arg_2), 0), ... (g(arg_n), 0) }
    // 此时输出顺序确定，输出结果为 1 2 3.3 string
    (void)a;
    std::cout << std::endl;
}

int main() {
    fn(1, 2, 3.3, "string");
    return 0;
}

/*********************************************************/
// print在C++中的实现:
template <typename T>
int print_rest(T &&arg) {
    std::cout << " " << arg;
    return 0;
}

template <typename First, typename ...Rest>
void print(First &&first, Rest &&...rest) {
    std::cout << first;
    int unused[] = { 0, print_rest(rest)... };
    // zero size arrays are an extension [-Wzero-length-array]
    (void)unused;
    std::cout << std::endl;
}

void print() {
    std::cout << std::endl;
}
```

***

嵌套模板的用法：

```C++
#include <iostream>
#include <vector>

// 注意声明模板的模板类型形参时，在C++17前只能用class不能用typename
// 因为在C++11引入别名模板(alias template)之前，只有类模板能作为模板的模板类型实参
template <template<typename, typename> class V, typename T, typename A>
void fn(V<T, A> &v) {
    // This can be "typename V<T, A>::value_type",
    // but we are pretending we don't have it
    T temp = v.back();
    v.pop_back();
    std::cout << temp << std::endl;
}

int main() {
    std::vector<int> a = { 1, 2, 3 };
    fn(a);
    return 0;
}
```

实际用到嵌套模板的地方：控制容器输出格式、实现策略模式等。

```C++
#include <iostream>
#include <vector>
#include <deque>
#include <list>

template<typename T, template<class,class...> class C, class... Args>
std::ostream& operator <<(std::ostream& os, const C<T,Args...>& objs)
{
    os << __PRETTY_FUNCTION__ << '\n';
    // gcc/clang extention.
    os << '[';
    if (objs.empty())
        goto end;

    for(auto i = objs.begin(); ; ) {
        os << *i;
        if (++i == objs.end())
            break;
        os << ", ";
    }
end:
    os << ']';
    return os;
}

int main()
{
    std::vector<float> vf { 1.1, 2.2, 3.3, 4.4 };
    std::cout << vf << '\n';
    std::list<char> lc { 'a', 'b', 'c', 'd' };
    std::cout << lc << '\n';
    std::deque<int> di { 1, 2, 3, 4 };
    std::cout << di << '\n';
    return 0;
}
// 输出
// std::ostream& operator<<(std::ostream&, const C<T, Args ...>&) [with T = float; C = std::vector; Args = {std::allocator<float>}; std::ostream = std::basic_ostream<char>]
// [1.1, 2.2, 3.3, 4.4]
// std::ostream& operator<<(std::ostream&, const C<T, Args ...>&) [with T = char; C = std::__cxx11::list; Args = {std::allocator<char>}; std::ostream = std::basic_ostream<char>]
// [a, b, c, d]
// std::ostream& operator<<(std::ostream&, const C<T, Args ...>&) [with T = int; C = std::deque; Args = {std::allocator<int>}; std::ostream = std::basic_ostream<char>]
// [1, 2, 3, 4]
```

***

需要单独标注`template`和`typename`的地方：

+ `T::template fn<>();` 或 `Class<T>::template fn<>();`
+ `typename T::type var;` 或 `typename Class<T>::type var;`

***

模板元做类型推断时可以循环递推。如标准库中的`std::remove_all_extents`，以及如下去除所有层级指针的模板：

```C++
#include <iostream>
#include <typeinfo>

template <class T>
struct rm_const {
    typedef T type;
};

template <class T>
struct rm_const<const T> {
    typedef T type;
};

template <class T>
struct rm_pointer {
    typedef T type;
};

template <class T>
struct rm_pointer<T*> {
    typedef typename rm_pointer<typename rm_const<T>::type >::type type;
};



int main() {
    std::cout << typeid(rm_pointer<int**const**>::type).name();
    // i
    return 0;
}
```

***

关于特化的一些结论：

函数模板不能偏特化，否则由于重载决议等机制会引发复杂的连锁反应。

```C++
template <typename T, int N>
void fn(T, int(&)[N]) { }

template <typename T, int N>
void fn(T *, int(&)[N]) { }

// ===================================
// template <typename T>
// void fn<T *, 3>(T *, int(&)[3]) { }
// 如果能偏特化，则无法确定特化的源模板
// ===================================

// -----------------------------------
#include <iostream>

template <typename T, int N>
void fn(T, int(&)[N]) { std::cout << "1" << std::endl; }

template <typename T, int N>
void fn(T *, int(&)[N]) { std::cout << "2" << std::endl; }

template <>
void fn<int *, 3>(int *, int(&)[3]) { std::cout << "3" << std::endl; }
// 此时该特化模板的源模板是模板1
// 在调用 fn(a, b); 时由于模板2的特化程度比模板1更高，因此最终会输出2
// 如果此处定义为 template<> void fn(int *, int(&)[3]) { ... }
// 则特化的源模板是模板是模板2，因此最终会输出3

int main() {
    int *a = nullptr;
    int b[3] = { };
    fn(a, b);
    return 0;
}
```

对于类模板的一个成员函数，如果该成员函数是函数模板，则不能在未指定该类模板的模板实参时特化该函数模板。

```C++
#include <iostream>

using std::cout;
using std::endl;

template <typename T>
struct st {
    template <typename U>
    static void fn();
};

template <>
struct st<int> {
    template <typename U>
    static void fn();
};

template <typename T>
template <typename U>
void st<T>::fn() { cout << 1; };

// 注意：此处不能添加 template<>
template <typename U>
void st<int>::fn() { cout << 2; };

// ==================================
// template <typename T>
// template <>
// void st<T>::fn<int> { cout << 3; };
// ==================================

int main() {
    st<int>::fn<int>();
    // 如果第三个函数合法，则此处调用不能确定调用第二个函数还是调用第三个函数
    return 0;
}
```

不能在类内特化一个友元函数，需先声明友元，再在类外定义其特化函数。(cannot declare an explicit specialization in a friend)

```C++

#include <iostream>
#include <typeinfo>

using std::cout;
using std::endl;

template <typename T>
struct st {
    template <typename U>
    struct rm;

    template <typename U>
    void fn();
};

// 定义rm
template <typename T>
template <typename U>
struct st<T>::rm {
    typedef U type;
};

// 偏特化rm
template <typename T>
template <typename U>
struct st<T>::rm<U&> {
    typedef U type;
};

// 定义fn
template <typename T>
template <typename U>
void st<T>::fn() { }

// 完全特化fn
template <>
template <>
void st<int>::fn<int>() { }

/*****************************************/

class cl {
    int a;
    public:
    cl(int a) : a(a) { }
    template<int N>
    // 声明友元函数pr
    friend void pr(cl&);
};

// 定义友元函数
template<int N>
void pr(cl&a) {
    cout << "[" << N << "] " << a.a << endl;
}
// 定义友元函数的特化
template<>
void pr<3>(cl&a) {
    cout << "[special 3] " << a.a << endl;
}

int main() {
    cl a(1);
    pr<1>(a);
    pr<3>(a);
    return 0;
}
```

函数模板的特化相当于特例化一个函数模板。

```C++
template <typename T>
void fn() { }

template <>
void fn<int>() { }
// 其特化模板相当于用 template void fn<int>(); 显式特例化了一个函数模板
// 普通的函数模板在有实际调用的时候才会生成相应代码，而特化模板会在一开始就生成相应代码
// 因此这也可以解释为什么必须要指明所有模板实参之后才能特化类模板的成员函数模板
```

对类模板进行特化时可以选择替换全部成员或只特化部分成员的实现。

```C++
//=====================base=====================
template<class T> struct A {
    struct B { };
    template<class U> struct C { };
    static void fn() { }
};

//===============specialization 1===============
template<> struct A<int> {
    void fs();
};
// 替换源模板的全部成员
// 此时如果调用 A<int>::fn(); 会报错
void A<int>::fs() { }
// 对特化后的A的成员函数fs的定义
// 注意定义前不能添加template<>前缀
// 此处需要把A<int>当作一个完全的实体来处理

//==============specialization 2.1==============
template<> struct A<char>::B {
    template <class T> void fs();
};
// A<char>只特化了源模板的非类模板B
template <class T>
void A<char>::B::fs() { }
// 定义B的内部函数时也不能添加template<>前缀

//==============specialization 2.2==============
template<> template<class U>
struct A<char>::C {
    void fs();
};
// A<char>再特化了源模板的类模板C
template<> template<class U>
void A<char>::C<U>::fs() { }
// 注意定义C的内部函数时必须添加template<>前缀

//==============specialization 2.3==============
// template<> struct A<char> { };
// 由于之前A<char>特化过源模板的部分成员
// 因此在这之后不能再定义A<char>自身

//===============specialization 3===============
template<>
struct A<short> {
    template<class U> struct C { void fs(); };
};
// 重新定义A<short>，替换源模板的全部成员
template<class U>
void A<short>::C<U>::fs() { }
// 此处定义C的内部函数时
// 由于A<short>不是针对源模板的类模板C的部分特化
// 因此需要把A<short>当作一个完全的实体来处理
// 定义C的内部函数前不能添加template<>前缀

//===============specialization 4===============
template<>
template<>
struct A<long>::C<long> {
    template<class T> void fs();
};
// A<long>特化了源模板的类模板C的特化
template<class T>
void A<long>::C<long>::fs() { }
// 定义C的内部函数前不需要加template<> template<>
```

未完全特化的类模板里面可以有偏特化的类模板，不能有完全特化的类模板或函数模板。

```C++
template<class T>
struct st1 {
    // base
    template<class U> struct st2 { };

    // [partial template specialization]
    template<class U> struct st2<U&> { };

    // Wrong:
    // [explicit (full) template specialization]
    // template<> struct st2<int> { };
    // error: explicit specialization in non-namespace scope 'struct st1<T>'

    // base
    template<class U> void fn() { }

    // Wrong:
    // template<> void fn<int>() { }
    // error: explicit specialization in non-namespace scope 'struct st1<T>'
};
```

***

`inline`关键字用法：

`inline`作用于一个函数时，将函数声明为内联函数。

> C++17开始`inline`作用于一个拥有**静态储存期**的变量时，将变量声明为内联变量。

内联函数具有以下两点性质：

+ 允许同一个具有外部链接属性的内联函数在多个翻译单元中重复存在。

  > 在调用到某个内联函数的翻译单元中必须要有该函数的完整定义。

+ 在定义内联函数的翻译单元内如果未发生调用，通常情况下不会生成该函数的二进制代码。

```C++
// sub.cpp
#include <iostream>
inline void fn() {
    std::cout << "in sub" << std::endl;
}
// 由于在该翻译单元内未发生调用，所以此处实际上未生成代码
//==================================================
// main.cpp
#include <iostream>
void fn();
int main() {
    fn();
    return 0;
}
// 链接错误: undefined reference to `fn()'
```

```C++
// sub.cpp
#include <iostream>
void fn() {
    std::cout << "in sub" << std::endl;
}
//======================================
// main.cpp
#include <iostream>
inline void fn() {
    std::cout << "in main" << std::endl;
}
int main() {
    fn();
    return 0;
}
// 链接错误: multiple definition of `fn()'
// 如果不在main内调用fn()
// 或者是在sub.cpp内将fn声明为inline(即使此时main.cpp内的fn为非inline)
// 都不会发生链接错误
```

对于具有外部链接属性的内联函数，如果在不同翻译单元中的定义不同，那么程序**非良构**。

> 通常情况下的表现是使用第一个链接的翻译单元中的代码。

```C++
// sub.cpp
#include <iostream>
using namespace std;
template <class T>
void fnt() {
    cout << "in sub" << endl;
}
inline void fn() { cout << "in sub" << endl; }
void invoke() { fnt<int>(); fn(); }
//==============================================
// main.cpp
#include <iostream>
using namespace std;
template <class T>
void fnt() {
    cout << "in main" << endl;
}
inline void fn() {  cout << "in main" << endl; }
void invoke();
int main() {
    fnt<int>(); fn();
    invoke();
    return 0;
}
// 如果使用g++ .\main.cpp .\sub.cpp -o main的编译选项:
// 输出都为in main
// 如果使用g++ .\sub.cpp .\main.cpp -o main的编译选项:
// 输出都为in sub
```

对于具有外部链接属性的内联函数，如果使用了本翻译单元内定义的具有内部链接属性的静态变量，那么程序**非良构**。

> 对于C++而言，无链接属性的静态变量 (即局部静态变量) 定义在具有外部链接属性的内联函数中时，所有翻译单元之间共享某一个翻译单元之中定义的该静态变量。
>
> 对于C而言，具有外部链接属性的内联函数不能定义非常量局部静态变量。

```C++
// ******A.cpp******
#include <iostream>
using namespace std;

namespace {
    int i;
};

inline void fn() {
    i = 1;
}

void printValInB();

int main() {
    fn();
    cout << "A: " << i << endl;
    printValInB();
    return 0;
}

//******B.cpp******
#include <iostream>
using namespace std;

namespace {
    int i;
};

inline void fn() {
    i = 1;
}

// 该函数的作用是让 B.cpp 也会"处理" inline void fn();
void callBFn() {
    fn();
}

void printValInB() {
    cout << "B: " << i << endl;
}

// 使用 g++ A.cpp B.cpp -o test 输出的结果是：
// A: 1 B: 0
// 使用 g++ B.cpp A.cpp -o test 输出的结果是：
// A: 0 B: 1
```

无需在声明和定义的地方同时使用`inline`。对于已经实现定义的非`inline`函数不能通过后续声明为`inline`使其成为`inline`函数。

+ 类内定义的函数 -> 隐式`inline`
+ 类内声明`inline`函数 -> 显式`inline`(无需再在类外定义函数的地方添加`inline`)
+ 类内声明且不带`inline`的函数 -> 能在类外定义为`inline`函数

> 类内声明友元函数时可以使用`inline`，但不能使用`extern`和`static`这两个链接属性修饰符。
>
> ```C++
> void fn();
> struct st {
>     friend inline void fn();
> };
> void fn() { }
> ```
>
> 上述代码在gcc中`fn`被当作`inline`处理，在clang中**不被**当作`inline`处理。(去掉首行的`void fn();`声明后，在clang中也会被当作`inline`处理)
>
> ```C++
> void fn();
> inline void fn();
> void fn() { }
> ```
>
> 上述代码在gcc和clang中都被当作`inline`处理。
>
> ```C++
> void fn() { }
> struct st {
>     friend inline void fn();
> };
> /**************************/
> void fn() { }
> inline void fn();
> ```
>
> 上述两个代码段在gcc中可以正常编译，且`fn`**不被**当作`inline`处理，在clang中**会报错**(error: inline declaration of 'fn' follows non-inline definition)。
>
> 综上，类内声明友元函数使用`inline`时前面不能有该函数的非`inline`声明，如果在前面已经有该函数的`inline`声明，那么类内声明友元函数时也不用再加上`inline`。

默认使用`inline`的情况：

+ 定义在类内部的函数(包括友元函数)
+ `constexpr`函数(C++11开始)
+ 模板函数(严格意义上来说只是默认类比于`inline`，在标准库函数`std::bind`中单独标注了`inline`)

模板函数也可以使用`static`关键字或匿名命名空间使其具有内部链接属性，这样即使在不同翻译单元中模板函数的定义内容不同也不会产生非良构。(在部分早期编译器中使用`static`关键字可能仍会出现类似非良构的表现，用匿名命名空间则不会出现这个问题)

> 由于C++标准规定编译器可以选择忽视内联优化的建议，因此对于`inline`关键字来说，"*将函数内联到调用者代码中*"这个功能是非必需的可选项，但是作为支持内联优化特性的副作用，"*允许同一个函数在多个翻译单元中重复存在*"这个特性一直存在，即使是对于早期版本的C++编译器也是如此。

***

命名空间只能被定义在全局范围内或另一个命名空间内。

定义匿名命名空间时相当于在其当前作用域中另外再隐式添加一条`using`指令(`using namespace UNNAMED_NAMESPACE;`)。

匿名命名空间的成员具有**内部链接**属性。因此使用全局作用域内的匿名命名空间可以等效代替以`static`关键字修改外部链接属性为内部链接属性的方法。

相同作用域中的多个匿名命名空间定义表示同一个匿名命名空间。

***

与命名空间有关的 **Using-declaration** 和 **Using-directive**:

+ **Using-declaration** 的形式是 `using NAMESPACE::var`。其特点是将指定名称 `var` 引入到此 `using` 声明出现的区域中。

  > ```C++
  > namespace NS1{ int a = 1; }
  >
  > namespace NS2 {
  >     using NS1::a;
  >
  >     // int a = 2;
  >     // error: declaration conflicts with
  >     // target of using declaration already in scope
  > }
  >
  > namespace NS3 {
  >     int a = NS2::a; // 等效于 NS1::a，都是同一个实体对象
  > }
  > ```

+ **Using-directive**的形式是`using namespace NAMESPACE`。其特点是将 `NAMESPACE` 中的名称引入到此 `using` 指令和 `NAMESPACE` **共同所处的最内层外围命名空间**层级下的名称查找范围中。

  > ```C++
  > namespace NS1 {
  >     namespace NS2 {
  >         int a = 1;
  >     }
  >     using namespace NS2;
  >
  >     int a = 2;
  >     // 正确，此处定义的是 NS1::a，与 NS2::a 互不影响
  >     // int b = a;
  >     // error: reference to 'a' is ambiguous
  >     // using 指令引入的名称 NS2::a 加入到 NS1 命名空间层级下的名称查找范围中
  >     // NS1::a 作为 NS1 命名空间中定义的变量自然也在该层级下的名称查找范围中
  >     // 同一个层级下的名称查找范围中出现了两个相同的名称
  > }
  >
  > namespace NS3 {
  >     using namespace NS1;
  >     int a = 3;
  >     int b = a;
  >     // 正确，此处 using 指令将 NS1::a 名称和 NS2::a 名称
  >     // 引入到全局命名空间层级下的名称查找范围中
  >     // NS3::a 作为内层作用域中的名称
  >     // 屏蔽了在全局命名空间层级下的名称查找范围中才能找到的 NS1::a 和 NS2::a
  > }
  >
  > namespace NS4 {
  >     namespace NS5 {
  >         using namespace NS1;
  >     }
  >     using namespace NS5;
  >     int a = 4;
  >     int b = a;
  >     // 正确，直接查找到 NS4::a，屏蔽了 NS1::a 和 NS2::a
  >     // 如果没有 int a = 4; 则会报错 reference to 'a' is ambiguous
  >     // 同时匹配到 NS1::a 和 NS1::NS2::a
  > }

***

`using`和`using namespace`：

+ 在使用`using`关键字从某个命名空间引入函数名后，如果后续扩充该命名空间并引入同名函数的重载声明，那么这些重载的函数声明不会通过该`using`关键字可见。

  ```C++
  namespace A {
      void f(int) { }
  }
  using A::f;                 // 此处开始::f等效于A::f(int)
  namespace A {               // 命名空间扩展
      void f(char) { }        // 不改变::f的含义
  }

  void fn1() {
      f('a');                 // 调用A::f(int)，即使A::f(char)存在
  }

  void fn2() {
      using A::f;             // f等效于A::f(int)和A::f(char)
      f('a');                 // 调用A::f(char)
      ::f('a');               // 调用A::f(int)
  }
  ```

+ 在使用`using`关键字从某个命名空间引入函数模板或类模板后，如果后续扩充该命名空间并引入对应的特化/偏特化，那么这些特化/偏特化是可见的，因为可以先查找到源模板。

  ```C++
  #include <iostream>
  namespace A {
      template <class T> void f() { }
      template <class T> struct st;
  }
  using A::f;
  using A::st;
  namespace A {
      template <> void f<int>() { }
      template <class T>
      struct st<T *> {
          st() { std::cout << "in specialization" << std::endl; }
      };
  }

  void fn() {
      st<int*> a; // 输出in specialization
      f<int>();   // 调用的是特化后的f
  }
  ```

+ 在使用`using namespace`指令引入某个某命名空间后，如果后续扩充该命名空间并引入其他成员，及通过另外的`using namespace`指令引入其他命名空间，那么这些成员和命名空间将通过该`using namespace`指令可见。

  ```C++
  namespace A {
      int a;
      void f(char) { }
  }
  using namespace A;        // 引入A::a，A::f(char)，A::a2，A::f(int)，
                            // B::b，B::f(int)到全局命名空间
  int a;                    // 正确，此处定义与A::a不冲突
                            // 如果上一行是using A::a; 则此处不能定义int a;
  namespace B {
      int b;
      void f(int) { }
  }

  namespace A {             // 命名空间扩展
      int a2;
      using namespace B;
      void f(int) { }
  }

  void f() {
      // a++;               // 错误，不确定是::a 还是A::a
      ::a++;                // 正确
      A::a++;               // 正确
      a2++;                 // 正确，A::a2
      b++;                  // 正确，B::b
      // f(1);              // 错误，不确定是A::f(int)还是B::f(int)
      f('a');               // 正确，A::f(char)
  }
  ```

***

类类型转换后还可以隐式发生内置类型的类型提升或算术类型转换。

```C++
struct st {
    operator short() { return 1; }
    operator unsigned int() { return 2; }
};

st a;
int b = a;          // b == 1    类类型转换后整型提升（比算术类型转换优先级更高）
unsigned c = a;     // c == 2    类类型转换后直接匹配
```

***

注意指针类型可以隐式转换为`bool`类型，因此使用`std::cout`输出函数指针时需要强制转换为`void *`，否则会匹配到`bool`类型的输出函数。

```C++
void fn(const void *) { }
void fn(bool) { }

void f() { }
void g() { fn(f); }
// 由于函数指针无法直接赋值给const void *类型的参数
// 因此g()调用的fn是void fn(bool)
// warning: address of function 'f' will always evaluate to 'true'
```

> + 指针类型隐式转换为`bool`类型后不可以再进一步转换为其他内置基础类型
>
>   ```C++
>   int *p = nullptr;
>   bool b = p;         // 正确，指针类型隐式转换为bool类型
>   // int i = p;       // 错误，转换后无法整型提升
>   ```
>
> + 类类型隐式转换为`bool`类型后可以再进一步转换为其他内置基础类型
>
>   ```C++
>   struct st {
>       int a;
>       st(int a) : a(a) { }
>       operator bool() { return a; }
>   };
>
>   st a(0);
>   bool b = a;             // 正确，类类型隐式转换为bool类型
>   int i = a;              // 正确，转换后再整型提升
>   unsigned u = a;         // 正确，转换后再算术类型转换
>
>   void fn(int) { }
>   void fn(unsigned) { }
>   fn(a);
>   // 调用fn(int)，类类型转换后整型提升的匹配优先级比算术类型转换高
>   ```

***

有必要加`const`的地方：

+ 定义在文件起始处的全局常量
+ 函数形参**底层**`const`

> 函数内部定义的不会被修改到的变量**不必要**添加`const`关键字，只需要确保函数形参对于**底层**`const`应添尽添即可。这是由于函数重载的机制，函数形参是否有底层`const`对于有无底层`const`的实参有不同的匹配优先级，必须确保入参能够正确地以高优先级匹配到`const`形参，因此需要尽量添加形参的底层`const`。

***

不同右值的匹配优先级：

+ 右值优先匹配`T &&`或`const T &&`而不是`const T &`。
+ 普通的右值（不管是用于初始化的临时量还是函数返回值临时量）优先匹配`T &&`而不是`const T &&`。
+ `const`左值经过`std::move`得到的是`const T &&`类型，该类型**不能**被`T &&`类型匹配到，因此会优先匹配`const T &`（在没有定义`const T &&`的情况下）。

```C++
#include <iostream>
using namespace std;

void fn(const int &) { cout << "const int &" << endl; }
void fn(int &&) { cout << "int &&" << endl; }
void fn(const int &&) { cout << "const int &&" << endl; }
int get_int() { return 1; }

int main() {
int &&
    fn(1);                                // int &&
    fn(get_int());                        // int &&
    fn((const int &&)1);                  // const int &&
                                          // 若注释掉 void fn(int &&); 则输出 const int &
    const int a = 1;
    fn(a);                                // const int &
    fn(std::move(a));                     // const int &&
                                          // 若注释掉 void fn(int &&); 则输出 const int &
    fn(const_cast<int&&>(std::move(a)));  // int &&
    return 0;
}
```

***

`std::initializer_list`是一个**只读**的轻量数组视图，本身并不是一个真正的容器，不储存元素，只是指向一个由编译器自动构造的 `const T[N]` 数组。

`std::initializer_list`的数据成员仅有两个，一个是指向底层数组的指针，一个是底层数组的长度。因此在按值传递给函数时开销非常小，通常直接按值传参即可。

`std::initializer_list`的函数成员仅有三个，`size()`，`begin()`，`end()`。构造函数是私有的，编译器对其有内建支持，可以调用到私有的构造函数。

```C++
std::initializer_list<int> il = {1, 2, 3};
// 大致等价于：
// const int _M_array[3] = {1, 2, 3};
// std::initializer_list<int> il(_M_array, 3);
```

`std::initializer_list`绑定的底层数组的生命周期与`initializer_list`对象本身相同，可以类比于把`const T &`绑定到临时对象上的生命周期延长规则。

```C++
struct st0 {
    st0(int) { }
};

void ok() {
    std::initializer_list<st0> il = {1, 2, 3};
    use(il);                      // OK，il 生命周期内底层数组有效
}

std::initializer_list<st0> bad() {
    return {1, 2, 3};             // 悬空，函数返回后底层数组已销毁
}

struct st1 {
    std::initializer_list<st0> il;
    st1() : il{1, 2, 3} {}        // 悬空，构造函数结束时底层数组已销毁
```

***

`std::initializer_list`在类构造函数中时，列表初始化该类的匹配优先级：

+ 当**列表不为空**时，只要是能够匹配到`std::initializer_list`的情况下最优先匹配该构造函数，而不会考虑匹配其他的构造函数。

+ 当列表为空时，只有在无法匹配到其他构造函数的情况下才会考虑匹配该构造函数。

```C++
#include <iostream>
using namespace std;

class cl {
public:
    cl() { cout << "default init" << endl; }
    cl(int) { cout << "int init" << endl; }
    template <typename T>
    cl(const std::initializer_list<T> &) {
        cout << "initializer_list init" << endl;
    }
};

cl a {};    // default init
cl b { 1 }; // initializer_list init
// 当列表不为空时，仍优先匹配到参数类型为 std::initializer_list<T> 的模板函数
// 而不会匹配到参数类型为 int 的非模板函数

int main() {
    return 0;
}

// ==================================================================

#include <iostream>
#include <initializer_list>

using namespace std;

class myshort {
public:
    short a;
    myshort(short a) : a(a) { }
    operator short() const { return a; }
};

class cl {
public:
    cl(short a, short b) { cout << "normal init [short]: " << a << " " << b << endl; }
    cl(int a, int b) { cout << "normal init [int]: " << a << " " << b << endl; }
    cl(std::initializer_list<int> l) { cout << " initializer list init [int]: " << l.begin()[0] << " " << l.begin()[1] << endl; }
};

int main() {
    short s1 = 1;
    short s2 = 2;
    cl a { s1, s2 };
    // 都是整型提升
    // initializer list init [int]: 1 2
    myshort ms1 { 3 };
    myshort ms2 { 4 };
    cl b { ms1, ms2 };
    // 都是类类型转换后再整型提升
    // initializer list init [int]: 3 4
    cl c { s2, ms2 };
    // 整型提升 + 类类型转换后再整型提升
    // initializer list init [int]: 2 4

    // 以上三种情况都优先匹配了以 std::initializer_list 为参数的构造函数
    return 0;
}

// ==================================================================

#include <iostream>
#include <initializer_list>

using namespace std;

class cl {
public:
    cl() { cout << "default init" << endl; }
    cl(const initializer_list<int> &) {
        cout << "initializer_list init" << endl;
    }
};

cl a = {};
// default init
cl b = { {} };
// initializer_list init
// 当注释掉默认构造函数 cl() 后，两者都会输出 initializer_list init
```

clang和gcc对于列表初始化两种不同的解析方式：

```C++
#include <initializer_list>

struct st1 {
    explicit st1() { };
};
struct st2 {
    st2(std::initializer_list<st1>) { };
};

st2 a{ {} };
// clang中编译正确
// gcc中编译错误，error: converting to 'st1' from initializer list
// would use explicit constructor 'st1::st1()'
// 对于gcc来说，用于初始化 st2 的列表不为空
// 内层的 {} 相当于默认构造一个 st1 对象
// 虽然在构造 st1 对象时会非法调用到 explicit 构造函数
// 但是重载决议阶段不会触发错误
// 只有重载决议完成之后，进入真正调用最优匹配函数的阶段才会报错
// 改为 st2 a{ std::initializer_list<st1>{} }; 即可正常编译
// 对于clang来说，在发现构造 st1 对象时会非法调用 explicit 构造函数
// 在重载决议阶段clang就舍弃了这条调用路径
// 随后把外层的 {} 当作列表初始化的 {}，
// 内层的 {} 当作 std::initializer_list<st1>{}
// 即一个空的 std::initializer_list<st1>，不会触发 st1 的任何构造
// 因此clang能正常编译通过
// 这个场景下gcc的实现更符合标准规范
```

对于POD结构体而言，列表初始化最优先考虑POD式的初始化，而不会考虑类类型转换后再调用复制构造函数。

```C++
struct st1 { };
struct st2 {
    st1 a;
    explicit operator st1() { return a; }
};


st1 a (st2{});         // 正确
// st1 b { st2{} };
// 错误，st1是POD类型，不会考虑到类类型转换后再调用复制构造函数
// error: excess elements in struct initializer

struct st3 { st3() {} };
struct st4 {
    st3 a;
    explicit operator st3() { return a; }
};

st3 c (st4{});         // 正确
st3 d { st4{} };
// 正确，st3不是POD类型，会考虑到类类型转换后再调用复制构造函数
```

***

使用列表初始化(`T var { val... }`或`T var = { val... }`)时需要注意性能损失产生的情况。

`std::initializer_list<T>`是只读视图，其内部实现等效于以下结构：

```C++
template<class T>
class initializer_list {
    const T *array;
    size_t len;
};
```

因此使用 `T var { val... }` 或 `T var = { val... }` 初始化 `var` 时通常需要经过两波复制初始化。第一波复制初始化是通过 `val...` 的值构造出一个 `std::initializer_list<T>` 临时量，第二波复制初始化是通过构造出的临时量的各个成员来构造 `var` 的成员。

通常情况下能通过 `T var { std::move(val)... }` 优化的是第一波复制初始化，而不能优化第二波复制初始化，在这里容易出现性能损失。

```C++
#include <iostream>
#include <initializer_list>
#include <vector>

using namespace std;

class cl {
public:
    cl() { cout << "normal init: " << this << endl; }
    cl(const cl &) { cout << "copy init: " << this << endl; }
    cl(cl &&) noexcept { cout << "move init: " << this << endl; }
};

class cl2 {
    cl c1, c2, c3;
public:
    cl2(std::initializer_list<cl> &&list) : c1 { list.begin()[0] },
                                            c2 { std::move(list.begin()[1]) },
                                            c3 { const_cast<cl &&>(std::move(list.begin()[2])) } { }
};

int main() {
    cl c1, c2, c3;
    cl2 tmp { c1, std::move(c2), std::move(c3) };
    // normal init: 0x61fd1f
    // normal init: 0x61fd1e
    // normal init: 0x61fd1d  // 以上三行为定义 cl c1, c2, c3; 时输出
    // copy init: 0x61fd39
    // move init: 0x61fd3a
    // move init: 0x61fd3b    // 以上三行为生成 std::initializer_list 临时量时输出
    // copy init: 0x61fd1a    // 初始值列表初始化 c1
    // copy init: 0x61fd1b    // 初始值列表初始化 c2
                              // 由于 std::initializer_list<T>::begin() 和 end() 都是返回const T*
                              // 因此 std::move(list.begin()[1]) 得到的类型是 const cl &&
                              // 最终匹配到的构造函数参数类型是 const cl &
    // move init: 0x61fd1c    // 初始值列表初始化 c3
                              // const_cast 后得到的类型是 cl &&
                              // 最终匹配到的构造函数参数类型是 cl &&
    cout << "=======================================" << endl;
    vector<cl> a { c1, std::move(c2), std::move(c3) };
    // copy init: 0x61fd3c
    // move init: 0x61fd3d
    // move init: 0x61fd3e
    // copy init: 0x1011640
    // copy init: 0x1011641   // 由于没有类似上面的 const_cast 的特殊处理
    // copy init: 0x1011642   // 导致这两条初始化匹配到的构造函数参数类型是 const cl &
                              // 在这里产生了性能损失
    return 0;
}
```

***

ADL(Argument-dependent lookup 实参依赖查找)：

调用函数时，若函数名前面没有命名空间的限定，那么查找该函数的范围会扩大，该函数所有的类类型实参所属类型所在的最内层外围命名空间里定义的同名函数都会包含进查找范围内。

```C++
#include <iostream>
using namespace std;

namespace NS1 {
    struct st1 { };
    template <class T, class U>
    void fn(T &&, U &&) { cout << "in NS1" << endl; }
}

namespace NS2 {
    struct st2 { };
    template <class T, class U>
    void fn(T &&, U &&) { cout << "in NS2" << endl; }
}

template <class T, class U>
void fn(T &&, U &&) { cout << "in global" << endl; }

int main() {
    NS1::st1 a;
    NS2::st2 b;

    // fn(a, b);
    // error: call of overloaded 'fn(NS1::st1&, NS2::st2&)' is ambiguous
    // candidate: 'void fn(T&&, U&&) [with T = NS1::st1&; U = NS2::st2&]'
    // candidate: 'void NS2::fn(T&&, U&&) [with T = NS1::st1&; U = NS2::st2&]'
    // candidate: 'void NS1::fn(T&&, U&&) [with T = NS1::st1&; U = NS2::st2&]'
    // 注：::fn和NS1::fn以及::fn和NS2::fn有同样的查找优先级，即由于ADL的缘故查找范围视作在同一层级
    NS1::fn(a, b);
    NS2::fn(a, b);
    ::fn(a, b);
    return 0;
}

/*===========================================================================*/

#include <iostream>
using namespace std;

namespace NS {
    struct st {
        operator int() { return 1; }
    };
    void fn(const st &) { cout << "in NS" << endl; }
}

void fn(int) { cout << "in global" << endl; }

namespace NS2 {
    void fn(const NS::st &) { cout << "in NS2" << endl; }
    void invoke2() {
        NS::st a;
        // fn(a);
        // error: call to 'fn' is ambiguous
        void fn(const NS::st &);
        fn(a); // in NS2
    }
}

void invoke() {
    NS::st a;
    void fn(int);
    fn(a); // in global
    // 在此代码块作用域内未声明 void fn(int) 时
    // 此处调用的是 void fn(const st &)
    // 声名 void fn(int) 后，调用的是 void fn(int)
}

int main() {
    invoke();
    NS2::invoke2();
    return 0;
}
```

由ADL的特性，引出了一种称为**hidden friend**的技巧。

*hidden friend* 是一种友元函数，它在类内完整定义，但没有在类外声明。这种函数只能通过实参依赖查找被找到，因此被称为*隐藏的*。

```C++
#include <iostream>

class cl {
private:
    int val;

public:
    cl(int val) : val(val) {}

    // hidden friend 函数：只有通过ADL才能找到
    friend std::ostream& operator<<(std::ostream& os, const cl& obj) {
        return os << "cl(" << obj.val << ")";
    }
};

int main() {
    cl obj(42);
    std::cout << obj << std::endl;

    // 或:
    // operator<<(std::cout, obj);
}
```

***

C++取类的某个重载过的成员函数指针的方法：

```C++
class cl {
public:
    void pr(short) { }
    void pr(int) { }
    void pr(int) const { }
private:
    void pr(double) { }
};

int main() {
    // 使用 static_cast 而不是 reinterpret_cast
    auto fn = static_cast<void(cl::*)(int)>(&cl::pr);
    // 显式指明指针符号 "*" 时必须使用 cl::*
    auto cl::*fn2 = static_cast<void(cl::*)(int)>(&cl::pr);
    // 对于 const 成员函数，指针类型中 const 的位置依然在参数列表后
    auto fn3 = static_cast<void(cl::*)(int) const>(&cl::pr);

    // private 属性的成员函数无法在类外部获取指针
    // error: 'pr' is a private member of 'cl
    // auto fn4 = static_cast<void(cl::*)(double)>(&cl::pr);

    // 使用取到的指针时要按照如下格式
    cl a;
    (a.*fn)(1);
    return 0;
}
```

***

类初始值列表初始化时需要显式初始化无默认构造函数的类成员。

```C++
#include <iostream>

using namespace std;

class clbase {
public:
    clbase(int i, int j) : m_i(i), m_j(j) {
        cout << "clbase init: " << i << " " << j << endl;
    }
private:
    int m_i;
    int m_j;
};

class clpro {
public:
    // clpro(int i, int j) { };
    // error: no default constructor exists for class "clbase"
    clpro(int i, int j) : m_base(i, j) { cout << "clpro init" << endl; }
private:
    clbase m_base;
};

int main() {
    clpro(1, 2);
    // 输出：
    // clbase init: 1 2
    // clpro init
    return 0;
}
```

***

调用函数`f(g(expr1), h(expr2));`时，能确定的只有：

+ `expr1`的计算必须在调用`g()`之前。
+ `expr2`的计算必须在调用`h()`之前。
+ `g()`和`h()`的完整执行必须在调用`f()`之前。

除此之外其他执行顺序一概不保障（如此设计是为了给更激进的优化保留可能性）。比如可能`expr1`和`expr2`交错计算，计算完成后完整执行`h()`，再完整执行`g()`。

`new`表达式相当于执行两步函数调用，首先分配内存，然后在分配的内存中调用构造函数生成新对象。如果构造函数因异常而失败，则会释放第一步中分配的内存。

调用函数`f(new T1, new T2);`，可能存在以下执行顺序：

1. allocate memory for the `T1`
2. construct the `T1`
3. allocate memory for the `T2`
4. construct the `T2`
5. call `f()`

> 当第三步失败时，`T1`不会被析构，且已分配内存不会被释放

或：

1. allocate memory for the `T1`
2. allocate memory for the `T2`
3. construct the `T1`
4. construct the `T2`
5. call `f()`

> + 当第三步失败时，`T2`已分配内存不会被释放
> + 当第四步失败时，`T1`不会被析构，且已分配内存不会被释放

因此，在传参中直接使用`new`是非常危险的行为，很容易破坏异常安全，应当避免如`f(std::unique_ptr<T1>{ new T1 }, std::unique_ptr<T2>{ new T2 });`形式的调用。

良好实践是使用类似`make_unique<T>()`之类的函数封装一层，返回临时对象，这样不论执行顺序如何都能确保异常安全。

```C++
// make_unique<T>()标准实现:
template<typename T, typename ...Args>
std::unique_ptr<T> make_unique(Args&& ...args)
{
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}
```

***

RVO(*Return Value Optimization*)主要体现在函数返回值类型是**非引用的自定义类型**时，优化 "初始化`var0` -> 用`var0`复制得到`var1` -> 析构`var0`" 这个过程，简略为 "在`var1`的地址上初始化`var0`"，省去了一次复制和一次析构的过程。涉及到以下两个场景：

+ 以函数内定义的局部变量来初始化函数返回的临时量时，直接在返回的临时量的地址上初始化该局部变量
+ 以函数返回的临时量来初始化其他变量或临时量时，直接在其他变量或临时量的地址上初始化返回的临时量

```C++
#include <iostream>

using namespace std;

class cl {
public:
    cl() { cout << "default init" << endl; }
    cl(const cl &) { cout << "copy init" << endl; }
    cl(cl &&) { cout << "move init" << endl; }
};

cl GetCl1() {
    cl res;
    return res;
    // 同时满足上述两种场景
    // 合并之后的最终优化结果为直接在 obj1 的地址上初始化 res
}

cl GetCl2() {
    cl res;
    return std::move(res);
    // warning: moving a local object in a return statement prevents copy elision
    // 上述第一种场景被破坏
    // 表现为会创建 res 局部变量，然后再调用 cl 的移动构造函数初始化返回的临时量
    // 第二种优化场景仍然适用
    // 表现为直接在 obj2 的地址上初始化返回的临时量
}

int main() {
    cl obj1 = GetCl1(); (void)obj1;
    cout << "================" << endl;
    cl obj2 = GetCl2(); (void)obj2;

    // 开启 -O3 的输出：
    // default init
    // ================
    // default init
    // move init
    return 0;
}
```

***

C++中的隐式移动(Implicit Move)：在引入移动语义后，对于函数返回的临时量的初始化，会**优先采用移动构造函数**，在移动构造函数不可访问时才会选择复制构造函数。不要显式使用`return std::move(expr);`，这样反而会阻碍编译器的RVO优化。（主要影响第一个场景）

> 前提是 `return expr;` 中的 `expr` 是*可移动的*，比如：
>
> + 临时结果
> + 定义在函数中的局部变量
> + 右值引用的函数参数（注：在新版本gcc和clang中才会以移动构造函数初始化返回的临时量）
>
> 不包括：
>
> + 静态变量（不论局部或全局）
> + 左值引用的函数参数（注：在老版本gcc和clang中只要是引用都会以复制构造函数初始化返回的临时量）

```C++
#include <iostream>

using namespace std;

class cl {
public:
    cl() { cout << "default init" << endl; }
    cl(const cl &) { cout << "copy init" << endl; }
    cl(cl &&) { cout << "move init" << endl; }
};

cl GetCl() {
    cl res;
    return res;         // 默认移动
}

cl GetClConst() {
    const cl res;
    return res;         // cl(cl&&) 无法访问
}

cl GetClStatic() {
    static cl res;
    return res;         // res 是静态变量，不可移动
}

int main() {
    cout << "========== a ==========" << endl;
    cl a = GetCl(); (void)a;
    cout << "========== b ==========" << endl;
    cl b = GetClConst(); (void)b;
    cout << "========== c ==========" << endl;
    cl c = GetClStatic(); (void)c;
    // 在开启 -fno-elide-constructors 时输出:
    // ========== a ==========
    // default init
    // move init              ---- RVO第一种场景 优化时可省略
    // move init              ---- RVO第二种场景 优化时可省略
    // ========== b ==========
    // default init
    // copy init
    // move init
    // ========== c ==========
    // default init
    // copy init
    // move init
    return 0;
}
```

***

对一个类模板进行显式特化(*explicit specialization*)有两种形式（也即完全特化一个类模板）：

+ 仅对通用基础模板内的指定函数或类进行重定义。当对函数进行重定义时，需要使同名函数的返回值类型、形参数量及类型等效一致。当对类进行重定义时，需要使同名类的模板参数等效一致。所有未显式重定义的函数和类默认沿用通用基础模板的函数和类。此时需注意在最外层加上`template <>`。

  ```C++
  template <typename T>
  struct st {
      void fn(T);

      template <typename U>
      void gn(T, U);

      template <typename U>
      struct inner { };

      void hn() { }
  };

  template <>
  void st<int>::fn(int) { }

  template <>
  template <typename T>
  void st<int>::gn(int, T) { }

  template <>
  template <typename T>
  struct st<int>::inner { };

  // 未显式重定义 hn，默认沿用通用基础模板中的 hn
  void (st<int>::*p)() = &st<int>::hn;
  ```

  对指定静态成员函数的重定义将默认沿用其静态属性（即默认`static`），但是`inline`、`constexpr`等属性是通用基础模板的成员函数和显式特化模板的成员函数所各自独有的，不会默认沿用。

  > `static`之所以会默认沿用，更准确地说其实不是显式特化继承了`static`，而是其成员身份(*static member* / *non-static member*)已经由通用基础模板内的声明所确定。而`inline`、`constexpr`、`consteval`等属性则被视为由显式特化自身的声明决定。

  ```C++
  template <typename T>
  struct st {
      static inline void fn();
  };

  template <>
  inline void st<int>::fn() { }
  // st<int>::fn 如果定义在头文件中且被多个翻译单元引用
  // 则这里必须显式加上 inline 关键字
  // 否则由于显式特化时会直接生成一份 fn 的实现而导致多重定义报错

  void (*p)() = &st<int>::fn;
  // void (st<int>::*p)() = &st<int>::fn;
  // error: cannot initialize a variable of type 'void (st<int>::*)()'
  // with an rvalue of type 'void (*)()'
  // st<int>::fn 自带静态属性
  ```

+ 对整个通用基础模板进行重定义。这种情况下可以免除指定重定义中需要名称和类型一致的限制，且也不会再默认沿用通用基础模板中未显式重定义的成员。此时需注意在最外层省略`template <>`。

```C++
#include <iostream>
using namespace std;

template <typename T>
struct st {
    static void fn() {
        cout << "in general fn" << endl;
    }
    static void gn() {
        cout << "in general gn" << endl;
    }
    template <typename U>
    struct inner {
        static void hn() {
            cout << "in general hn" << endl;
        }
    };
};

template <>
void st<int>::gn() {
    cout << "in specialized gn" << endl;
}

// template <>
// template <typename T>
// void st<int>::inner<T>::hn() {
//     cout << "in specialized hn" << endl;
// }
// error: invalid use of incomplete type 'struct st<int>::inner<U>'

template <>
template <typename T>
struct st<int>::inner {
    static void hn();
};

template <>
template <typename T>
void st<int>::inner<T>::hn() {
    cout << "in specialized hn" << endl;
}

template <>
struct st<double> {
    static void gn(int);
    template <typename T, typename U>
    struct inner {
        static void hn();
    };
};

void st<double>::gn(int) {
    cout << "in specialized gn 2" << endl;
}

template <typename T, typename U>
void st<double>::inner<T, U>::hn() {
    cout << "in specialized hn 2" << endl;
}

int main() {
    st<int>::fn();                          // in general fn
    st<int>::gn();                          // in specialized gn
    st<int>::inner<int>::hn();              // in specialized hn

    // st<double>::fn();
    // fn 的定义已在 st<double> 的完整定义中被覆盖
    st<double>::gn(1);                      // in specialized gn 2
    st<double>::inner<int, double>::hn();   // in specialized hn 2
    return 0;
}
```

***

对于定义模板成员时是否需要加 `template <>` 的探讨：

```C++
//=================Condition A1=================

template <class T>
class cl {
    template <class U>
    void fn();
};

template <>
class cl<int> {
    template <class T>
    void fn();
};

// 此处定义 fn 时，由于 cl<int> 已有特化定义
// 因此可以直接使用 cl<int> 而无需添加 template<>
template <class T>
void cl<int>::fn() { }

//=================Condition A2=================

template <class T>
class cl {
    template <class U>
    void fn();
};

// 此处定义 fn 时，由于 cl<int> 还未有特化定义
// 因此此处需额外添加 template<>
template <>
template <class T>
void cl<int>::fn() { }

//=================Condition B1=================

template <class T>
class cl1 {
    template <class U>
    class cl2;
};

template <>
class cl1<int> {
    template <class T>
    class cl2 {
        template <class U>
        void fn();
    };
};

// 此处定义 fn 时，cl<int> 已有特化定义
// 因此无需添加 template<>
template <class T>
template <class U>
void cl1<int>::cl2<T>::fn() { }

//=================Condition B2=================

template <class T>
class cl1 {
    template <class U>
    class cl2;
};

template <>
template <class T>
class cl1<int>::cl2 {
    template <class U>
    void fn();
};

// 此处定义 fn 时，cl1<int> 未有特化定义
// 因此需要添加 template<>
template <>
template <class T>
template <class U>
void cl1<int>::cl2<T>::fn() { }

//=================Condition C1=================

template <class T>
class cl {
public:
    static int a;
};

template <class T>
int cl<T>::a;

// 此处"定义" cl<int>::a 时，cl<int> 未有特化定义
// 因此实际上 cl<int>::a 并没有定义，只能算作一种声明
// 后续对 cl<int>::a 操作时会链接不到具体的实体变量
template<>
int cl<int>::a;

int main() {
    // cl<int>::a = 1;
    // undefined reference to `cl<int>::a'
    return 0;
}

//=================Condition C2=================

template <class T>
class cl {
public:
    static int a;
};

template <class T>
int cl<T>::a;

// 此处算真正的定义，因为同时做了初始化操作
// 在编译该翻译单元时，已为 cl<int>::a 划分全局变量地址
template<>
int cl<int>::a = 0;

int main() {
    cl<int>::a = 1;
    return 0;
}

//=================Condition C3=================

template <class T>
class cl {
public:
    static int a;
};

template <class T>
int cl<T>::a;

template <>
class cl<int> {
public:
    static int a;
};

// 此处定义 a 时，cl<int> 已有特化定义
// 因此即使没有初始化操作，依然算真正的定义
int cl<int>::a;

int main() {
    cl<int>::a = 1;
    return 0;
}
```

***

在定义类模板的静态成员变量时：

```C++
// =========== header.h ===========
template <class T>
class cl {
public:
    static int a;
};

// 静态成员变量带模板，可以定义在头文件中
template <class T>
int cl<T>::a;

// template <>
// int cl<int>::a;

// =========== src1.cpp ===========
#include "header.h"

void fn1() {
    cl<int>::a = 1;
}
// =========== src2.cpp ===========
#include "header.h"

void fn2() {
    cl<int>::a = 2;
}
// 以上 src1.cpp 和 src2.cpp 中使用的
// cl<int>::a 是位于同一个内存地址的变量
```

***

## C++中的严格别名(*strict aliasing*)

1. 在使用指针对某个地址进行读写操作时，如果指针所指对象的类型和该地址原始类型**不相似**，则违背严格别名规则，在未开启`-fno-strict-aliasing`编译选项时行为未定义。

2. 指针所指对象始终不违背严格别名规则的三个例外类型：

   + `char`
   + `unsigned char`
   + `std::byte` (C++17引入)

   > 1. 仅在最终以上述类型进行读写时有效，若仅将上述类型作为中转类型则无效。
   >
   >    ```C++
   >    float a = 1;
   >    int b = *(int*)(char*)&a;      // 违背严格别名，char 作为中转类型时无效
   >    int c = 0;
   >    char *d = (char*)&c;
   >    for (int i = 0; i < 4; ++i) {
   >        d[i] = ((char*)&a)[i];     // 符合规范，最终以 char 类型来读写
   >    }
   >    float e = *(float*)d;          // 违背严格别名，例外类型不能反向兼容
   >    ```
   >
   > 2. 在C中的三个例外类型为：
   >
   >    1. `char`
   >    2. `unsigned char`
   >    3. `signed char`
   >
   >    注意在C++中`signed char`**不满足**例外情况，这是与C的一个显著区别。

3. 在类型双关时不违背严格别名规则的方法是：

    1. 使用上述三种例外类型对象的指针进行读写
    2. 使用`std::memcpy`
       > 注意在这种场景下即使开启`-O0`编译选项也不会真正显式调用`memcpy()`函数，编译器会优化掉函数调用的开销，就像违背严格别名规则显式类型强制转换时预期的效果那样，除非开启`-fno-builtin-memcpy`编译选项。

    > 在C99中可以通过`union`进行 type punning，但是在C++中是**未定义行为**。C++中的`union`在某一时刻只能有一个被激活的字段处于其生命周期中，不能访问其余"未激活"的字段，这也是C++与C在严格别名规则上的另一个显著区别。

```C++
#include <iostream>

using namespace std;

void num_copy(void *dst, const void *src) {
    const char *s = (const char*)src;
    char *d = (char*)dst;
    for (int i = 0; i < 16; i += 4) {
        // *(int*)(d + i) = *(const int*)(s + i);
        // UB! 使用GCC开启O2优化的情况下，A/B类型非 int，不会调用该函数
        *(float*)(d + i) = *(const float*)(s + i);
        // 符合规范。A/B类型为 float，能够转换成 char* 后再转换成 float* 读取
    }
}

int main(void)
{
    float A[4] = { 1, 2, 3, 4 };
    float B[4] = { 5, 6, 7, 8 };

    num_copy(B, A);

    for (int i = 0; i < 4; i++) {
        cout << B[i] << " ";
    }
    return 0;
}
```

***

一个**完整表达式**(*full-expression*)创建的所有临时对象会在该完整表达式执行完毕时被销毁，且销毁顺序为创建顺序的逆序，即遵循FILO原则。

```C++
#include <iostream>
using namespace std;
struct A {
    int value;
    A(int x) : value(x) { cout << "init " << value << endl; }
    ~A() { cout << "dest " << value << endl; }
    A operator+(const A &r) { return value + r.value; }
};

int main() {
    A a = A{1} + A{2} + A{4};
    // 在 clang 下的输出：
    // init 1
    // init 2
    // init 3
    // init 4
    // init 7
    // dest 4
    // dest 3
    // dest 2
    // dest 1
    // dest 7
    // 在 gcc/msvc 下的输出：
    // init 4
    // init 2
    // init 1
    // init 3
    // init 7
    // dest 3
    // dest 1
    // dest 2
    // dest 4
    // dest 7
    // 虽然不同编译器对临时对象的创建顺序不一致
    // 但是可以确保的是所有临时变量在该语句完整执行完毕后才会被销毁
// ===========================================================
    void fn(A &arg);
    fn(const_cast<A &>(static_cast<const A&>(A())));
    // 该函数调用形式不是UB，因为临时对象 A() 在该语句完整执行完毕
    // (即函数调用完毕之后)才会被销毁
    return 0;
}
```

利用这个性质可以写出一个 `std::move` 函数的反函数，即把右值变成左值。

```C++
template<class T>
T &unmove(T &&t) {
    return static_cast<T&>(t);
    // 注意这里最好加上 static_cast<T&>()
    // 以规避 C++20 引入的隐式移动 implicit move (?)
}

// example:
class cl { };
void fn(cl &) { }
void foo() { fn(unmove(cl())); }
```

***

C++11引入了作用域枚举。至此枚举类型分为**无作用域枚举**(*Unscoped enumerations*)和**作用域枚举**(*Scoped enumerations*)。

当未显式指定基础类型时：

+ 无作用域枚举的基础类型不固定，其基础类型是可以表示所有枚举项的值的整数类型。

  > 无作用域枚举类型可转换到以下列表中**首个**可以表示所有枚举项的值的类型：
  >
  > + `int`
  > + `unsigned int`
  > + `long`
  > + `unsigned long`
  > + `long long`
  > + `unsigned long long`

+ 作用域枚举的基础类型为`int`。当`int`无法表示所有枚举项的值时会报错(*enumeration value is outside the range of its underlying type ("int")*)。
  > 此时需要显式以 `enum class|struct NAME : TYPE` 的形式指定能容纳所有枚举项的值的基础类型。

作用域枚举的枚举项的值无法隐式转换为整型，需要使用`static_cast`显式转换。且枚举项的名称不会被自动引入到最内层外围命名空间中，需要使用作用域解析运算符`::`进行访问。

在声明作用域枚举时，关键字`class`和`struct`**完全等效**。

无作用域枚举不能前向声明，作用域枚举前向声明时必须带上`class|struct`关键字（基础类型非默认的`int`时还需要带上基础类型）。作用域枚举在定义变量时不能带上`class|struct`关键字。

```C++
// enum color;
// error: ISO C++ forbids forward references to 'enum' types
enum class color : char; // 基础类型不为 int，必须注明基础类型
enum class color : char { red, green, blue };
// enum class color a;
// error: reference to enumeration must use 'enum' not 'enum class'
enum color a;
```

***

function-try-block(函数try语句块)可以扩展`try`的范围，捕获到初始值列表中抛出的异常（这也是唯一能捕获到初始值列表中抛出异常的途径）。此时`try`关键字的位置在构造函数参数列表后且在初始值列表的`:`前。

function-try-block中的`catch`块内如果没有显式的`throw`语句也会**隐式**地把捕获到的异常原封不动地抛出。即这种情况下的`catch`块无论如何也会再向上层抛出异常。

```C++
#include<iostream>
using namespace std;

class base {
public:
    base(bool condition) {
        if (condition == false) {
            throw "error";
        }
    }
};

class derived : base {
public:
    derived(bool condition) try : base(condition) {
        cout << "construct succeeded" << endl;
    } catch (const char *) {
        cout << "construct failed" << endl;
        // 注意这里有隐式的 throw "error";
    }
};

int main() {
    try {
        derived a(false);
    } catch (const char *e) {
        cout << e <<endl;
    }
    // construct failed
    // error
    return 0;
}
```

> 注：function-try-bock还可以用于捕获子类析构时发生的异常。因为一般不会在析构中抛出异常，所以这只作为了解即可，不能实际应用。
>
> ```C++
> #include <iostream>
> using namespace std;
>
> class base {
> public:
>     ~base() noexcept(false) { throw "error"; }
> };
>
> class derived : base {
> public:
>     ~derived() try {
>         cout << "destructing..." << endl;
>         // 基类在此处开始析构并抛出异常
>     } catch (const char * e) {
>         cout << e << 1 << endl;
>         // 注意这里有隐式的 throw "error";
>     }
> };
>
> int main() {
>     try {
>         derived a;
>     } catch (const char * e) {
>         cout << e << 2 << endl;
>     }
>     return 0;
>     // destructing...
>     // error1
>     // error2
> }
> ```
>
> 注2：function-try-bock 在用于构造函数时可以省略`:`和初始值列表。如果在`try`块花括号内抛出异常且在`catch`块内没有显式的`throw`，也会隐式地把捕获到的异常原封不动地抛出。
>
> ```C++
> #include <iostream>
> using namespace std;
>
> class base {
> public:
>     base() try {
>         cout << "constructing..." << endl;
>         throw "error";
>     } catch (const char * e) {
>         cout << e << 1 << endl;
>     }
> };
>
> int main() {
>     try {
>         base a;
>     } catch (const char * e) {
>         cout << e << 2 << endl;
>     }
>     return 0;
>     // constructing...
>     // error1
>     // error2
> }
> ```

***

定义类模板时如果有默认模板参数，则其偏特化/特化类模板在缺省模板参数时会自动填充默认的模板参数。

```C++
template <class T, class U = int>
class cl {
    int a = 1;
};

template <class T>
class cl <T> { // 等效于 template <class T> class cl <T, int>
    int a = 2;
};

template <>
class cl <int> { // 等效于 template <> class cl <int, int>
    int a = 3;
};

cl<int, int> a; // a.a == 3
```

***

`struct | class`定义的结构名和类名可以被同作用域内的其他名称覆盖，若需要再使用到结构名或类名时需要显式加上 `struct | class`关键字。

```C++
struct _stat64 { };
void _stat64() { } // 函数名称不与结构体名称冲突

// 调用函数而非创建一个 struct _stat64 类型的临时变量
void foo() { _stat64(); }

// 定义变量时必须显式加上 struct 关键字
struct _stat64 var;
```

***

`new`与`delete`详解

+ `new`表达式：

  + `new T` / `new T(...)` / `new T{...}`
  + `new(...) T` / `new(...) T(...)` / `new(...) T{...}`

  > 对于`new T`和`new(...) T`来说，如果`T`的类型是基础类型或POD类型，则不被初始化，反之则会调用默认构造函数。（类比于定义对应的非静态变量）

+ `operator new`函数：

  + `void *operator new(std::size_t)`
  + `void *operator new(std::size_t, ...)`

  > `operator new`函数返回值必须是`void *`类型，至少有一个参数，且第一个参数必须是`std::size_t`类型。

+ `delete`表达式：

  + `delete p`

  > `delete`表达式没有`delete(...) p`的形式。

+ `operator delete`函数：

  + `void operator delete(void *p)`
  + `void operator delete(void *p, ...)`

  > `operator delete`函数返回值必须是`void`类型，至少有一个参数，且第一个参数必须是`void *`类型。
  >
  > 当`operator delete`函数有一个以上参数的时候，不能通过`delete`表达式显式执行（即不能写成`delete(...) p`）。这种形式的函数仅会在 `new(...) T` / `new(...) T(...)` / `new(...) T{...}` 成功执行完`operator new(std::size_t, ...)`函数之后且初始化`T`类型的对象过程中发生异常时隐式执行，用作释放已经被分配的内存，避免内存泄露。（此时隐式执行的`operator delete(void *p, ...)`函数的自定义参数列表需要与被回滚对象`operator new(std::size_t, ...)`的自定义参数列表完全一致，否则无法匹配上，导致初始化对象失败时不会执行对`operator new`函数的回滚操作）

`new`表达式会依次执行以下两个动作：

1. 执行对应的`operator new`函数，得到一个`void *`类型的指针。（即申请地址空间）
2. 以第一步得到的`void *`指针所指向的地址为起始地址初始化`T`类型的对象。

`delete`表达式会依次执行以下两个动作：

1. 析构指针`p`所指向的对象。
2. 执行对应的`operator delete`函数。（即释放地址空间）

对于类的`operator new`函数和`operator delete`函数，即使不显式声明为`static`，也会隐式作为**静态成员函数**（即无法访问非静态类成员变量）。

```C++
#include <new>
#include <iostream>
#include <exception>

using std::cout;
using std::endl;

class cl {
public:
    explicit cl(bool err) {
        if (!err) {
            cout << "construct normally" << endl;
        }
        if (err) {
            cout << "construct with exception" << endl;
            throw std::exception(std::runtime_error("simulate constructor error"));
        }
    }

    void *operator new(size_t, int) {
        cout << "in overload new" << endl;
        return ::operator new(sizeof(cl));
    }

    void operator delete(void *p) {
        cout << "in delete" << endl;
        ::operator delete(p);
    }

    void operator delete(void *p, int param) {
        cout << "in overload delete, param is: " << param << endl;
        ::operator delete(p);
    }
};

int main() {
    try {
        auto p = new(11) cl(false);
        delete p;
        cout << "==================" << endl;
        p = new(22) cl(true);
    } catch(...) {
        cout << "oops, in catch block" << endl;
    }
    return 0;
}

// 输出：
// in overload new
// construct normally
// in delete
// ==================
// in overload new
// construct with exception
// in overload delete, param is: 22
// oops, in catch block
```

如果仅需要分配空间而不希望执行初始化的动作，可以直接调用`::operator new()`函数，不过需要注意的是如果调用的是`void *::operator new(std::size_t)`函数，则分配空间的默认对齐大小由宏`__STDCPP_DEFAULT_NEW_ALIGNMENT__`决定。如果需要更大的内存对齐，则需要调用`void *::operator new(std::size_t, std::align_val_t)`函数。

如果直接使用`new`表达式，则一定能保证对应的内存对齐大小。

```C++
#include <iostream>

struct alignas(64) OverAligned {
    int data;
};

int main() {
    std::cout << "__STDCPP_DEFAULT_NEW_ALIGNMENT__ = "
        << __STDCPP_DEFAULT_NEW_ALIGNMENT__ << std::endl; // 16

    new long double;
    // mov     edi, 16
    // call    "operator new(unsigned long)"

    new OverAligned;
    // mov     esi, 64
    // mov     edi, 64
    // call    "operator new(unsigned long, std::align_val_t)"

    (void)::operator new(64, static_cast<std::align_val_t>(64));
    // mov     esi, 64
    // mov     edi, 64
    // call    "operator new(unsigned long, std::align_val_t)"

    new(static_cast<std::align_val_t>(64)) unsigned char;
    // mov     esi, 64
    // mov     edi, 1
    // call    "operator new(unsigned long, std::align_val_t)"

    return 0;
}
```

`new(...) T` / `new(...) T(...)` / `new(...) T{...}` 用法扩展：

+ Non-allocating placement allocation functions：

  用于在已分配的内存上构造对象。其实现类似于：

  ```C++
  void* operator new(std::size_t, void* __p) noexcept {
      return __p;
  }
  ```

+ 无异常的`new`：

  使用的`new`表达式形式是`new(std::nothrow) T`，其实现类似于：

  ```C++
  void *operator new(std::size_t size, const std::nothrow_t&) noexcept {
      void *p = nullptr;
      try {
          p = ::operator new(size);
      } catch (...) {
          return nullptr;
      }
      return p;
  }
  ```

  > 为了避免异常的开销，在工业级标准库中通常会反过来实现，即以不抛异常的函数为基础：
  >
  > 首先实现一个底层核心函数（Core Internal Function）：这是一个不抛异常、只返回`nullptr`的内部函数（类似增强版`malloc`）。
  >
  > + `operator new`（抛异常版）：调用底层核心函数，检查如果不是`nullptr`则返回结果，否则抛出  `std::bad_alloc`。
  > + `operator new`（nothrow版）： 调用底层核心函数，直接返回结果。

***

虚函数详解

类的静态成员函数不能定义为虚函数。因为即使是`p->static_func(...)`的调用形式，实际上在调用时也等同于`T::static_func(...)`，即直接调用的在编译期就确定的函数地址，而不会经过一次查找虚表的操作。

+ 基类中定义某个非析构函数为虚函数后，子类中同名且**参数类型相同**的函数即使不显式标注`virtual`也会自动成为虚函数。
+ 基类中定义析构函数为虚函数后，子类的析构函数都为虚函数。

在定义虚函数时用`override`关键字标注，会强制检查该函数是否正确覆盖基类的虚函数。如果基类没有同名的虚函数或是函数参数类型与基类的虚函数参数类型不一致，则会在编译时报错。

在使用基类指针调用某个虚函数时，尽量不要依赖默认参数，而是显式地把参数写全。因为如果缺省参数的话，虽然需要调用的函数能够通过虚表准确查找到，但是补全的默认参数会始终以基类中定义的虚函数的默认参数值为准。

```C++
#include <iostream>
using namespace std;

struct base {
    virtual void print(int x = 1) {
        cout << "in base: " << x << endl;
    }
};

struct derived : base {
    void print(int x = 2) override {
        cout << "in derived: " << x << endl;
    }
};

int main () {
    base b;
    derived d;
    b.print();      // in base: 1
    d.print();      // in derived: 2
    base *p = &d;
    p->print();     // in derived: 1
    return 0;
}
```

纯虚函数声明方式是在虚函数声明的末尾加上`= 0`。

当一个类包含至少一个纯虚函数时，这个类就是抽象类(**abstract class**)。抽象类不可实例化，且如果继承了抽象类的子类没有完成所有纯虚函数的实现时，该子类也为抽象类，不可实例化。

纯虚函数可以有具体的实现。对应的用途是在抽象基类的纯虚函数中提供一个默认的基类行为，供其子类在重写对应方法时手动调用。

> 纯虚函数具体的实现必须写在类外。

```C++
#include <iostream>
using namespace std;

struct Base {
    virtual ~Base() = default;
    virtual void print() = 0;
};

// 对抽象基类 Base 中的纯虚函数 print() 的具体实现
void Base::print() {
    cout << "in print function" << endl;
}

struct Derived : Base {
    virtual ~Derived() override = default;
    virtual void print() override {
        Base::print();
        cout << "in derived print" << endl;
    }
};

int main() {
    Derived b;
    b.print();
    return 0;
}
```

抽象类中的纯虚函数地址在虚表中通常被设置为0，或者指向一个特殊的错误处理函数（如`__purecall`）。在其子类的虚表中才会用真正实现的函数地址来替代无效的纯虚函数地址。

因此如果一个抽象类的构造函数或析构函数中对纯虚函数进行了**虚调用**(**virtual call**)，则是未定义行为。

```C++
#include <iostream>
using namespace std;

struct base {
    virtual void npvf() {
        cout << "in non pure virtual function" << endl;
    }
    virtual void pvf() = 0;
    base() {
        // 可以对非纯虚函数直接调用
        npvf();
        // 可以对纯虚函数以非虚调用的形式进行调用
        // 这样避免查找虚表找到一个无效的调用地址
        base::pvf();
        // 对纯虚函数直接调用是未定义行为
        // pvf();
        // warning: call to pure virtual member function 'pvf' has undefined behavior
        // overrides of 'pvf' in subclasses are not available in the constructor of 'base'
        // 运行期报错：
        // libc++abi: Pure virtual function called!
    }
};

void base::pvf() {
    cout << "in pure virtual functon" << endl;
}

struct derived : base {
    void pvf() override { }
};

int main() {
    derived a;
    return 0;
}
```

当需要用到抽象类且又不需要声明其他纯虚函数时，就需要声明一个纯虚析构函数。但是必须要在类外再定义一下该析构函数，否则编译器在生成子类析构函数代码时无法链接到基类的析构函数。

```C++
struct Base {
    virtual ~Base() = 0;    // 纯虚析构函数
};
Base::~Base() { }           // 必须单独定义一下，否则编译时会报链接错误
```

***

`,`运算符是所有运算符中优先级最低的一个。

在逗号表达式`E1, E2`中，会先对表达式`E1`求值，然后结果被丢弃（结果如果是类类型，则在完整的表达式结束之后才会析构）。接着对表达式`E2`求值，结果作为整个逗号表达式`E1, E2`的值。

> + 表达式`E1`和表达式`E2`值的类型可以不一致。
> + 如果是重载过的逗号运算符( `operator,()` )，则不能保证`E1`表达式的副作用在`E2`表达式求值开始前完成。因此非常不推荐重载逗号运算符。

```C++
#include <iostream>
#include <string>

using namespace std;

struct st {
    st() { cout << "init: " << this << endl; }
    ~st() { cout << "destruct: " << this << endl; }
};

void fn(const std::string &) {
    cout << "exp is a string" << endl;
}

int main() {
    st a;
    std::string b = "";
    fn((a = st(), b));
    // init: 0x16b5aedfb
    // init: 0x16b5aedd3
    // exp is a string
    // destruct: 0x16b5aedd3
    // destruct: 0x16b5aedfb
    return 0;
}
```

***

定义类模板中的静态成员变量时，如果该变量所在的类未被完全特化(*full template specialization*)，则即使该变量出现在多个翻译单元中也不会违背ODR(*One Definition Rule*)。

```C++
// a.cpp
template <class T, class U>
struct st {
    static int a;
};

template <class T, class U>
int st<T, U>::a = 1;

template <class T>
struct st<T, int> {
    static int a;
};

template <class T>
int st<T, int>::a = 2;

// template <>
// int st<int, int>::a = 3;

int main() {
    return 0;
}

// b.cpp
template <class T, class U>
struct st {
    static int a;
};

template <class T, class U>
int st<T, U>::a = 1;

template <class T>
struct st<T, int> {
    static int a;
};

template <class T>
int st<T, int>::a = 2;

// template <>
// int st<int, int>::a = 3;
// 此时变量 a 所在的类 st<int, int> 已被完全特化
// 链接时报错：
// ld: 1 duplicate symbols
// duplicate symbol 'st<int, int>::a'
```

***

SFINAE 规则实际使用场景的一个例子：

```C++
#include <iostream>

using std::cout;
using std::endl;

template <class T>
struct is_p {
    const static bool value;
    static void pr() { cout << "in is_p 1" << endl;}
};

template <class T>
struct is_p<T *> {
    const static bool value;
    static void pr() { cout << "in rm_p 2" << endl;}
};

template <class T>
const bool is_p<T>::value = false;

template <class T>
const bool is_p<T *>::value = true;

template <class T>
struct rm_c {
    using type = T;
    static void pr() { cout << "in rm_c 1" << endl;}
};

template <class T>
struct rm_c<const T> {
    using type = T;
    static void pr() { cout << "in rm_c 2" << endl;}
};

template <bool, class T = void>
struct enable_if {
    // using type = T;
    static void pr() { cout << "in enable_if 1" << endl;}
};

// 偏特化时不能指定默认模板参数
template <class T>
struct enable_if<true, T> {
    using type = T;
    static void pr() { cout << "in enable_if 2" << endl;}
};

template <class T, class En = void>
struct st {
    static void pr() { cout << "in st 1" << endl;}
};

struct ss {
    using type = void;
};

// template <class T>
// struct st<T, typename enable_if<true>::type> {
//     static void pr() { cout << "in st 2.1" << endl;}
// };
// 当两个 enable_if 同时生效时，实例化时会触发二义性报错
// error: ambiguous template instantiation for 'struct st<int* const>'

// template <class T>
// struct st<T, void> {
//     static void pr() { cout << "in st 2.2" << endl;}
// };
// 即使显式写出 void 类型，实例化时仍会触发二义性报错
// 因为对于 st3 来说最终确认谁更特化的时候第二个模板参数用的就是 void 类型
// error: ambiguous template instantiation for 'struct st<int* const>'

template <class T>
struct st<T, typename enable_if<is_p<typename rm_c<T>::type>::value>::type> {
    static void pr() { cout << "in st 3" << endl;}
};

int main() {
    st<int *const>::pr();
    return 0;
}
```

***

从C++11起，局部静态变量的初始化是线程安全的。

```C++
void fn() {
    static int i = init();
}
```

对于上述代码来说，当有多个线程同时调用 `fn()` 时，语言标准保证 `init()` 只会被执行一次，不会发生数据竞争。

> If control enters the declaration concurrently while the variable is being initialized, the concurrent execution shall wait for completion of the initialization.
>
> 即：如果某个线程中的局部静态变量正在初始化，同时还有其他线程也正在进入该局部静态变量的声明，那么其他线程必须等待该线程中的变量初始化完成。

具体实现等价于：

```C++
if (!initialized) {
    lock();
    if (!initialized) {
        init();
        initialized = true;
    }
    unlock();
}
```

对于以上实现来说，如果两个线程同时进入外层判断，那么必定有一个线程在另一个线程完全初始化之后才能获取锁，且由于内层判断的存在也不会多次执行初始化。当某个线程完成初始化之后，其余的线程再在外层判断中读取 `initialized` 布尔量时就不需要再获取锁了，这样实现能把使用锁的场景最小化。

***

在定义具有**静态生命周期**且具有**非平凡析构函数**(*non-trivial destructor*)的对象时，在执行到构造函数结束时，会将该对象的析构函数压入一个全局的栈里。当整个程序执行结束时，会按FILO的原则依次弹出这个栈中的析构函数并执行。

如果某个静态变量`A`的析构函数中触发了另一个静态变量`B`的构造，那么此时记录析构函数的栈已经将正在执行的析构函数`~A()`弹出（即先出栈后执行），在`B`构造结束时新压入待执行的析构函数`~B()`。对栈中析构函数的处理进行到下一个循环时，会执行析构函数`~B()`。从宏观上来看执行流程就是 `A`构造完成 -> `A`开始析构 -> `B`构造完成 -> `A`析构完成 -> `B`开始析构 -> `B`析构完成，并不是严格意义上的先构造完成的一定会后析构完成。

> + 不论是全局的还是局部的静态变量都会如此处理
>
> + GCC的实现通常是`__cxa_atexit()`函数
>
>   ```C++
>   int __cxa_atexit(
>       void (*destructor)(void*),  // 析构函数地址
>       void* obj,                  // 析构对象地址
>       void* dso_handle            // 所属的动态库
>   );
>   ```

通过以上机制，确保了所有(单个翻译单元内的)静态变量按构造的逆序进行析构。

***

关于静态变量析构的触发顺序可能会产生的坑点：

```C++
#include <iostream>
using namespace std;

struct log {
    log() { cout << "log init" << endl; }
    ~log() { cout << "log dest" << endl; }
    static log &instance() {
        static log l;
        return l;
    }
    void work(const char *s) { cout << "log: " << s << endl; }
};

struct st {
    st() {
        // log::instance().work("st init");
        cout << "st init" << endl;
    }
    ~st() { log::instance().work("st dest"); }
};

st s;

int main() {
    log::instance().work("...");
    // 当 st 的构造函数中未触发 log 的构造时：
    // st init
    // log init
    // log: ...
    // log dest
    // log: st dest
    // 错误，s 执行析构函数时使用了已经析构的 log 静态对象

    // 当 st 的构造函数中触发了 log 的构造时：
    // log init
    // log: st init
    // log: ...
    // log: st dest
    // log dest
    // 正确，log 静态对象最先构造，最后析构
    return 0;
}
```

***

使用局部静态变量时可能存在性能损耗的地方：如果变量的初始值不是编译期常量，那么以后每次调用到该函数时都会触发一次判断，判断该局部静态变量有没有被初始化过。当变量的初始值是编译期常量时，会优化为编译时直接在对应的地址填入初始值，每次调用到该函数时不进行初始化检查。

> 对于C而言：如果局部静态变量的初始值不是编译期常量，则编译时会报错(*error: initializer element is not constant*)。

***

C++中的六种内存序：

| 内存序 | 指令重排 | 同步性 |
| :--- | :--- | :--- |
| `memory_order_relaxed` | 不禁止指令重排 | 不具备同步性 |
| `memory_order_consume` | *deprecated in C++26* | *deprecated in C++26* |
| `memory_order_acquire` | 前面的读/写指令**可以**被推后，后面的读/写指令**不能**被提前 | 当`acquire`观测到另一个线程通过`release`及以上等级内存序写入的值时，必定能观测到那个线程对应的原子写入操作之前的所有写入操作写入的值 |
| `memory_order_release` | 前面的读/写指令**不能**被推后，后面的读/写指令**可以**被提前 | 当一个线程通过`release`写入值后，如果被其他线程通过`acquire`观测到写入的值，那么必定能被观测到这个原子写入操作之前的所有写入操作写入的值 |
| `memory_order_acq_rel` | 前面的读/写指令**不能**被推后，后面的读/写指令**不能**被提前，仅用于读改写(RMW)操作 | `acquire`和`release`的结合 |
| `memory_order_seq_cst` | 在**写**操作中前面的读/写指令不能被推后，在**读**操作中后面的读/写指令不能被提前，在**读改写**(**RMW**)操作中同时满足双向屏障 | 所有`seq_cst`操作满足单一全序(*single total order*)，即所有线程观测到的结果相同，且各个线程中的 sequenced-before 都可以在全序中找到子序列 |

***

类的非静态成员函数除了可以使用cv限定符 (*cv-qualifier*) 之外还可以使用引用限定符 (*Ref-qualifier*)：

+ 如果某个成员函数使用了引用限定符，那么该函数的所有重载版本必须全部使用引用限定符，不能再定义无引用限定符修饰的版本
+ 引用限定符可以和cv限定符叠加使用
+ cv限定符修饰的函数体内`*this`也会带上同样的cv特性，而引用限定符修饰的函数体内`*this`不会带上对应的左右值属性，`*this`始终是一个左值表达式

```C++
#include <iostream>
using namespace std;

class cl {
public:
    void fn() & { cout << "1" << endl; }           // --- a
    void fn() const & { cout << "2" << endl; }     // --- b
    void fn() && { cout << "3" << endl; }          // --- c
    void fn() const && { cout << "4" << endl; }    // --- d
    // void fn() { }
    // error: cannot overload a member function without a ref-qualifier
    // with a member function with ref-qualifier.

};

int main() {
    cl a;
    a.fn();
    static_cast<const cl&>(a).fn();
    static_cast<cl&&>(a).fn();
    static_cast<const cl&&>(a).fn();
    return 0;
}
// 输出: 1 2 3 4
// 当注释 a 时，输出: 2 2 3 4
// 当注释 c 时，输出: 1 2 4 4
// 当注释 c d 时，输出: 1 2 2 2

// ========================================================

#include <iostream>
using namespace std;

class cl {
    void gn() { cout << "in non-const" << endl; }
    void gn() const { cout << "in const" << endl; }
public:
    void fn() { gn(); }
    void fn() const { gn(); }
};

int main() {
    cl a;
    a.fn();                                // in non-const
    static_cast<const cl &>(a).fn();       // in const
    return 0;
}
```

***

函数模板中避免模板参数隐式推导的一种技巧：

```C++
template <typename T>
struct identity {
    typedef T type;
};

template <typename T>
using identity_t = typename identity<T>::type;

template <typename T>
T add_bad(T a, T b) {
    return a + b;
}

template <typename T>
T add_good(T a, identity_t<T> b) {
    return a + b;
}

int main() {
    // add_bad(1.0, 2);
    // error: template argument deduction/substitution failed:
    //        deduced conflicting types for parameter 'T' ('double' and 'int')
    add_good(1.0, 2); // double add_good<double>(double a, double b)
    return 0;
}
```

***
