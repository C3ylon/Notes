# Python Scope

## 作用域

### 总览

+ **作用域在编译期静态确定**：编译器扫描整个函数体，只要某个名称在函数体内**任意位置**被绑定，且没有 `global`/`nonlocal` 声明，它在**整个函数内**都是局部变量。
+ 绑定操作包括：赋值、增强赋值（`+=` 等）、`for` 循环目标、`with ... as`、`except ... as`、`import`、`def`、`class`、`:=`、`del`。
+ 只有四种结构会产生新作用域：**模块**、**函数**（含 `lambda`）、**类**、**推导式/生成器表达式**。`if`/`for`/`while`/`with`/`try` **不会**产生新作用域。

  ```python
  for i in range(5):
      pass
  print(i)  # 4，for 没有新作用域
  ```

+ 名称按 **LEGB** 顺序查找，找到即停止：

  | 缩写 | 含义 | 说明 | 加载指令 |
  | --- | --- | --- | --- |
  | L | Local | 当前函数的局部作用域 | `LOAD_FAST` |
  | E | Enclosing | 外层函数作用域（由内向外逐层） | `LOAD_DEREF` |
  | G | Global | 当前模块的全局作用域 | `LOAD_GLOBAL` |
  | B | Built-in | 内置作用域（`builtins` 模块，如 `len`、`print`） | `LOAD_GLOBAL` |

+ L 和 E 在编译期就已确定；G 和 B 共用同一条指令，到运行时才区分。

### 编译期的名称分类与字节码

编译器会把函数内出现的每个名称归入下表中的一类，并生成对应的字节码指令。以下字节码以 Python 3.12 为例，不同版本的指令名和细节略有差异。

+ 查看方式：`dis.dis(f)` 查看字节码；`f.__code__` 上的 `co_varnames`、`co_cellvars`、`co_freevars`、`co_names` 查看各类名称。

+ 分类：

  | 类型 | 判定 | 代码对象属性 | 加载/存储指令 |
  | --- | --- | --- | --- |
  | 局部变量 | 在本函数内绑定，且未被内层函数引用 | `co_varnames` | `LOAD_FAST` / `STORE_FAST` |
  | 单元变量（cell variable） | 在本函数内绑定，且被内层函数引用 | `co_cellvars` | `LOAD_DEREF` / `STORE_DEREF` |
  | 自由变量（free variable） | 在本函数内使用，但绑定在外层函数 | `co_freevars` | `LOAD_DEREF` / `STORE_DEREF` |
  | 全局变量 | 其余名称，或被 `global` 声明（内置名称也属此类） | `co_names` | `LOAD_GLOBAL` / `STORE_GLOBAL` |

  + `co_names` 里还包含属性名、方法名等，不只是全局名称。
  + 函数的参数是特殊的局部变量。如果参数被内层函数引用，它会同时出现在 `co_varnames` 和 `co_cellvars` 里。
  + 模块级和类体内的名称不属于上表，它们存放在命名空间字典中，用 `LOAD_NAME` / `STORE_NAME` 访问。

### L：局部作用域（Local）

+ 定义在函数内的变量名称会出现在 `locals()` 返回的字典里。

  ```python
  def fn():
      a = 1
      print(locals())
  fn()
  # {'a': 1}
  ```

+ 函数内的 `locals()` 返回的是**快照**，修改这个字典不会改变真正的局部变量。（`globals()` 返回的则是模块的真实字典，修改会生效。）

+ 同一个名称只要在函数内被绑定过，就是局部变量，**即使绑定语句在读取之后**：

  ```python
  g = 1
  def fn():
      print(g)  # UnboundLocalError：下面的 g = 2 使 g 成为局部变量
      g = 2
  fn()
  ```

  `+=` 同理：

  ```python
  g = 1
  def fn():
      g += 1  # UnboundLocalError：+= 是绑定操作
  fn()
  ```

+ 这一规则在字节码上的体现：编译器不管 `if` 分支运行时会不会走到，只要函数体内存在绑定，读取就会被编译成局部变量的加载指令。

  ```python
  s = "bingo"
  def fn():
      def inner(cond=False):
          if cond:
              s = "nop"   # 对比：写上 / 不写这一行
          print(s)
      return inner

  fn()()
  ```

  写了 `s = "nop"`（节选）：

  ```asm
  LOAD_FAST        cond
  POP_JUMP_IF_FALSE
  LOAD_CONST       'nop'
  STORE_FAST       s
  LOAD_GLOBAL      print
  LOAD_FAST_CHECK  s        ← 局部变量
  CALL             1
  ```

  没写：

  ```asm
  LOAD_GLOBAL      print
  LOAD_GLOBAL      s        ← 全局变量
  CALL             1
  ```

  | | 写了 `s = "nop"` | 没写 |
  | --- | --- | --- |
  | `co_varnames` | `('cond', 's')` | `('cond',)` |
  | `co_names` | `('print',)` | `('print', 's')` |
  | `fn()()` 的结果 | `UnboundLocalError` | 打印 `bingo` |

  `LOAD_FAST_CHECK` 是 3.12 引入的：编译器无法证明该局部变量一定已赋值时，用它在运行时检查，未赋值就抛 `UnboundLocalError`。

### E：外层函数作用域（Enclosing）

+ 函数内可以嵌套函数定义。内层函数中，如果某名称**只被读取、从未绑定**，它就是**自由变量（闭包变量）**，由内外层函数共同使用。自由变量会出现在内层函数的 `locals()` 和 `__closure__` 中。

  ```python
  def fn():
      i = 1
      def gn():
          print(i)          # 只读，i 是自由变量
          print(locals())   # {'i': 1}
      gn()
      print(gn.__closure__)
      # (<cell at 0x...: int object at 0x...>,)
  fn()
  ```

+ 同一个被捕获的变量，在两侧的叫法不同：
  + 在**定义它的外层函数**看来，它是**单元变量**（`co_cellvars`）：这个局部变量被内层函数引用了，因此存放在一个 cell 对象里，不再是普通局部变量。
  + 在**使用它的内层函数**看来，它是**自由变量**（`co_freevars`）。
  + 两者指向同一个 cell 对象，内层函数的 `__closure__` 就是它所有自由变量对应的 cell 组成的元组。

+ **中间层会"透传"**：最内层函数用了祖父函数的变量时，中间那层即使自己不用，也会把它列为自由变量，否则 cell 传不下去。

  ```python
  def outer():
      a = 1                  # 被内层引用 → 单元变量
      b = 2                  # 普通局部变量
      def mid():
          def inner():
              return a + g   # a 是自由变量，g 是全局变量
          return inner
      return mid

  m = outer()
  i = m()
  print(outer.__code__.co_varnames)      # ('b', 'mid')
  print(outer.__code__.co_cellvars)      # ('a',)
  print(m.__code__.co_freevars)          # ('a',)，mid 透传
  print(i.__code__.co_freevars)          # ('a',)
  print(i.__code__.co_names)             # ('g',)
  print(i.__closure__[0].cell_contents)  # 1
  ```

+ 方法里用到 `super()` 或 `__class__` 时，编译器会隐式添加一个名为 `__class__` 的自由变量。

+ 如果该名称在内层函数体内**任意位置被绑定**，它就是内层函数自己的局部变量，与外层同名变量无关；在绑定之前读取会抛出 `UnboundLocalError`。

  ```python
  def outer():
      x = 1
      def inner():
          print(x)  # UnboundLocalError
          x = 2
      inner()
  outer()
  ```

+ 在内层函数中使用 `nonlocal` 声明名称，可以让内层函数**重新绑定**最近的外层**函数**作用域（不含全局和类作用域）中的同名变量。该变量依然是自由变量，因此仍会出现在 `locals()` 中；即使内层函数只写不读，它也是自由变量，写入时用的是 `STORE_DEREF`。

  ```python
  def fn():
      i = 1
      not_use = 2
      def gn():
          nonlocal i
          print(locals())
      gn()
      # {'i': 1}，not_use 未被引用，不在其中

      j = 1
      def hn():
          j = 2
          def kn():
              nonlocal j  # 绑定到 hn 中的 j，而不是 fn 中的 j
              j = 3
          kn()
          print(j)
      hn()
      # 3
      print(j)
      # 1
  fn()
  ```

+ `nonlocal` 的约束：
  + 声明的名称必须已在外层函数作用域中存在绑定，否则是 `SyntaxError: no binding for nonlocal 'x' found`，它也不能指向全局变量。
  + 在当前函数内且声明语句之前，不能出现对该名称的读写操作。

    ```python
    def fn():
        a = 1
        def gn():
            # 在声明 nonlocal a 前的读操作：
            # print(a)
            # SyntaxError: name 'a' is used prior to nonlocal declaration
            # 在声明 nonlocal a 前的写操作：
            # a = 2
            # SyntaxError: name 'a' is assigned to before nonlocal declaration
            nonlocal a
    fn()
    ```

+ 闭包捕获的是**变量**而不是**值**，所以存在延迟绑定：

  ```python
  fs = [lambda: i for i in range(3)]
  print([f() for f in fs])  # [2, 2, 2]

  fs = [lambda i=i: i for i in range(3)]  # 用默认参数在定义时固定值
  print([f() for f in fs])  # [0, 1, 2]
  ```

+ 术语说明：Python 官方文档（执行模型一章）说"在代码块中使用但未在其中定义的变量是自由变量"，字面上连全局变量也包括在内。而在 CPython 的实现和代码对象的 `co_freevars` 里，"自由变量"专指**外层函数**中的变量，全局变量另算。本笔记采用后一种说法。

### G：全局作用域（Global）

+ 全局严格说是**模块级**作用域，每个模块有自己的全局作用域（非函数内也非类内）。定义在模块级的变量名称会出现在 `globals()` 返回的字典里。模块级代码用 `LOAD_NAME` / `STORE_NAME` 访问名称。

  ```python
  a = 1
  b = {}
  print(globals())
  # {... 'a': 1, 'b': {}}
  ```

+ 函数内**仅读取**全局变量不需要任何声明，读取会被编译成 `LOAD_GLOBAL`。要在函数内**重新绑定**全局变量，需要使用 `global` 声明（对应 `STORE_GLOBAL`）。声明后，赋值作用于全局变量（全局中尚不存在时会创建它），该名称也不会出现在 `locals()` 中。

  ```python
  g = 1
  def fn():
      global g
      g = 2
      print(locals())  # {}
  fn()
  print(g)  # 2
  ```

+ 在当前函数内且 `global` 声明语句之前，不能出现对该名称的读写操作。

  ```python
  g = 1
  def fn():
      # 在声明 global g 前的读操作：
      # print(g)
      # SyntaxError: name 'g' is used prior to global declaration
      # 在声明 global g 前的写操作：
      # g = 2
      # SyntaxError: name 'g' is assigned to before global declaration
      global g
  fn()
  ```

### B：内置作用域（Built-in）

+ 内置名称（`len`、`print`、`list` 等）定义在 `builtins` 模块中，是查找的最后一站。

+ **全局和内置名称都用 `LOAD_GLOBAL`**，编译器无法区分它们。运行时的查找过程是：先查当前函数的全局字典（`f.__globals__`），没找到再查内置字典（`builtins.__dict__`），都没有则抛 `NameError`。

+ 因此全局（或其他命名空间）中的同名变量会**遮蔽**内置名称，但**字节码完全不变**：

  ```python
  def f():
      return len([1, 2])

  print(f())     # 2，从内置找到 len
  len = lambda x: 0
  print(f())     # 0，全局的 len 遮蔽了内置的
  del len
  print(f())     # 2，删掉后又回到内置的
  ```

  三次调用执行的是同一份字节码。查找发生在运行时，所以即使 `len = ...` 写在 `f` 定义之后，甚至通过 `mod.len = ...`、`globals()['len'] = ...` 设置，也会生效。要避免用内置名称做变量名：

  ```python
  list = [1, 2]
  list(range(3))  # TypeError: 'list' object is not callable
  ```

+ 内置名称没有专门的存储指令：赋值总是绑定到某个命名空间，不会写进 `builtins`。

+ 补充：
  + Python 3.11 以后，解释器会在热点代码上把 `LOAD_GLOBAL` 自动特化为 `LOAD_GLOBAL_MODULE`（命中全局）或 `LOAD_GLOBAL_BUILTIN`（命中内置），并用字典版本号校验缓存。这只是优化，语义不变；可用 `dis.dis(f, adaptive=True)` 在多次调用后查看。
  + `dis` 输出里的 `NULL + print`：`LOAD_GLOBAL` 在后面要被调用时会顺带压入一个 `NULL`，这是调用约定的细节，不影响查找逻辑。

### 特殊作用域

#### 类作用域

+ 类体在执行 `class` 语句时执行**一次**。其中定义的是**类属性**，被所有实例共享。类体内用 `LOAD_NAME` / `STORE_NAME` 访问名称。

  ```python
  class Cl:
      l = []
  a = Cl()
  a.l.append('a')
  b = Cl()
  print(b.l)
  # ['a']
  ```

+ `a.l.append(...)` 是修改类属性指向的对象；而 `a.l = []` 会创建同名**实例属性**并遮蔽类属性，不影响其他实例。
+ 在类体内，`locals()` 返回的就是类的命名空间本身。
+ **类作用域对嵌套的函数不可见**：方法内要访问类属性，必须写 `self.x` 或 `Cl.x`。

  ```python
  class C:
      x = 1
      def f(self):
          return x  # NameError
  ```

+ 类体内的推导式同样看不到类变量（最外层的可迭代对象除外，它在类作用域中求值）：

  ```python
  class C:
      n = 2
      xs = [1, 2, 3]
      ys = [x * n for x in xs]  # NameError: n
  ```

#### 推导式作用域

+ 在 Python 3 中，列表/集合/字典推导式和生成器表达式都有自己的作用域，其中的循环变量不会泄漏到外部。（Python 2 的列表推导式会泄漏。）

  ```python
  i = 0
  l = [i for i in range(5)]
  print(i)  # 0
  ```

+ 例外：海象运算符 `:=` 会把变量绑定到推导式所在的外层作用域。

  ```python
  [y := i for i in range(3)]
  print(y)  # 2
  ```

### 附：默认参数的求值时机

这不是作用域本身的问题，但常和作用域一起被问到。

+ 默认值表达式在执行 `def` 语句时**只求值一次**，之后每次调用共用同一个对象。默认值是可变对象时，会在多次调用间共享状态。

  ```python
  def fn(l=[]):
      l.append('a')
      print(l)
  fn()
  # ['a']
  fn()
  # ['a', 'a']
  ```

+ 惯用写法：

  ```python
  def fn(l=None):
      if l is None:
          l = []
      l.append('a')
      return l
  ```
