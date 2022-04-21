### eslint

* 本项目已经配置适合本项目的 eslint 规则，请勿随意改动 eslint 规则；
* 项目中应该尽量少使用 eslint-disable；
* 尽量不要写 `anyscript`。

### 代码可读性


#### 全局变量
尽量减少全局变量
全局唯一的字符串这类 Key 不能散落在各个文件中，应该统一维护，避免冲突
#### 变量分组
1. 不要使用无意义的分组

```js
// bad 页面表格的变量，按 let 和 const 分组没有意义
let size = 10;
let isLoading = false;
let currentPage = 1;
 
const sizes = [10, 20, 50];
```
2. 某一变量只在一段逻辑中用到，应该就近声明

```js
// bad
let flag = true
...blabla
while(flag) {
  ...blabla
  flag = false;
}
 
// good
...blabla
let flag = true
while(flag) {
  ...blabla
  flag = false;
}
```
3. 类似的声明应该分组放一起

```js
// bad 页面表格的变量
let size = 10;
let isLoading = false;
let currentPage = 1;
 
const sizes = [10, 20, 50];
 
// good 页面表格的变量，按分页和Loading分组
let size = 10;
const sizes = [10, 20, 50];
let currentPage = 1;
 
let isLoading = false;
```
#### 函数

1. 多个函数职责相似，应该考虑抽象
2. 除非必要，不要考虑性能优化

```js
// bad
function getItem(array, start, end, targetId) {
  // 二分查找
}
 
function foo(bar, id) {
  const zoo = getItem(bar, 0, bar.length, id); // 已经 bar 已经按某种规则正序
  ...blabla
}

 
// good
function foo(bar, id) {
  const zoo = bar.find(item => item.id === id); // 已经 bar 已经按某种规则正序
  ...blabla
}
```
3. 减少工具函数实现，如 throttle, debounce
4. 简单的逻辑优先处理

```js
// bad
function foo(bar, zoo) {
  if (bar) {
    ...blabla
  } else {
    return zoo + 1;
  }
}
 
// good
function foo(bar, zoo) {
  if (!bar) {
    return zoo + 1;
  }
   
  ...blabla
}
```

5. 如果局部变量仅被使用一次，且不能起到解释逻辑的作用，应该删除局部变量

```js
// bad
function findNext(array, numStr) {
  const num = Number(numStr);
  const nextNum = num + 1;
  return array.find(item => item.num === nextNum)
}
 
// good
function findNext(array, numStr) {
  const nextNum = Number(numStr) + 1;
  return array.find(item => item.num === nextNum)
}
```

6. 不要迂回返回
```js
// bad
function foo(bar) {
  if (bar > 1) {
    return true;
  }
  return false
}
 
// good
function foo(bar) {
  return bar > 1
}
```
7. 用 map 取代过长的条件表达

```js
// bad
let getBar = foo => {
  switch (foo) {
    case 1:
      return '1'
    case 2:
      return '2'
    ...
  }
}
 
// good
function getBar(foo) {
  return {
    1: '1',
    2: '2',
  }[foo];
}
```

8. 调用函数的函数和被调函数应放在较近的位置，理想情况下，应将调用其他函数的函数写在被调用函数的上方。

```js
// bad
class PerformanceReview {
  constructor(employee) {
    this.employee = employee;
  }
 
  lookupPeers() {
    return db.lookup(this.employee, 'peers');
  }
 
  lookupMananger() {
    return db.lookup(this.employee, 'manager');
  }
 
  getPeerReviews() {
    let peers = this.lookupPeers();
    // ...
  }
 
  perfReview() {
      getPeerReviews();
      getManagerReview();
      getSelfReview();
  }
 
  getManagerReview() {
    let manager = this.lookupManager();
  }
 
  getSelfReview() {
    // ...
  }
}
 
let review = new PerformanceReview(user);
review.perfReview();
 
// good
class PerformanceReview {
  constructor(employee) {
    this.employee = employee;
  }
 
  perfReview() {
      getPeerReviews();
      getManagerReview();
      getSelfReview();
  }
 
  getPeerReviews() {
    let peers = this.lookupPeers();
    // ...
  }
 
  lookupPeers() {
    return db.lookup(this.employee, 'peers');
  }
 
  getManagerReview() {
    let manager = this.lookupManager();
  }
 
  lookupMananger() {
    return db.lookup(this.employee, 'manager');
  }
 
  getSelfReview() {
    // ...
  }
}
 
let review = new PerformanceReview(employee);
review.perfReview();
```

#### If&For
1. 被比较的值在左边
```js
// bad
if (1 < foo && 3 > foo) {}
 
const Bar = 3
if (Bar === foo) {}
 
// good
if (foo > 1 && foo < 3) {}
 
const Bar = 3
if (foo === Bar) {}
```

2. 不要使用双重否定
```js
// bad
let isNotdisabled = true
 
if (!isNotdisabled) {
  ...blabla
}
 
// good
let isDisabled = false;
 
if (isDisabled) {
   ...blabla
}
```

3. 不要否定条件
```js
// bad
if (!(foo > 10)) {  
  ...blabla
}
 
// good
if (foo <= 10) {  
  ...blabla
}
```
4. 把简单的逻辑判断放前面，复杂的逻辑判断放后面
5. 判断条件较为复杂时，考虑封装成函数
6. 一次循环应该只做一次事情，不要害怕多次循环

#### 数组操作
1. 调用数组的方法时，操作应当与方法名对应

```js
// bad
let array = [{}, {}]
array = array.map(item => {
  item.a = 1; // 不要在 map 中修改数组
  return item;
});
 
// good
const array = [{}, {}]
const newArray = array.map(item => {
  return {
    ...item,
    a: 1,
  };
});
```

2. 尽量使用具有含义的方法(filter, map)取代无含义表达的方法(forEach, reduce)

```js
// bad
const newArray = array.reduce((prev, current) => {
  if (current.a) {
    prev.push({
      ...current,
      b: 1,
    });
  }
  return prev;
}, []);
 
// good
const newArray = array
  .filter(item => item.a)
  .map(item => ({
    ...item,
    b: 1,
  }));
```

#### 命名
1. 不要用宽泛、无意义的名字，如：data，info
2. 缩略语要么全小写，要么全大写
3. 非缩略语应使用驼峰命名
4. 不要使用2/4来表达英文to/for
5. 不要使用缩写
6. 函数名不需要重复参数内容
7. 函数名应该动宾短语

#### 注释
1. 不要用注释删除代码，如需删除代码，请直接删除
2. 注释应遵循 jsdoc 规范
3. 中英文之间应该有空白
4. 特殊实现需要注释
5. 命名清晰的地方，不要添加无意义的注释

#### ES+
1. 不要 async 和 promise.then 混用

```js
// bad
async function foo() {
  await bar();
  const b = zoo().then((res) => res.data);
  return b + 1;
}
 
// good
async function foo() {
  await bar();
  const { data } = await zoo();
  return data + 1;
}
```

2.使用模版字符串
```js
// bad
const foo = 'zoo' + bar;
 
// good
const foo = `zoo${bar}`;
```

#### 单一职责
1. 文件职责单一，导出的函数/变量的职责必须与文件职责高度一致
2. 一个函数只负责一个职责，同一层级的逻辑细节不要拆分

#### 一致性
1. 不要混用 camel、snake 命名（后端接口字段除外）
2. 命名和代码实现保持一致
3. 注释和实现保持一致
4. 函数参数与传值一致性（这个需要根据函数实现的功能再细看参数是否可以尽量一致，这条规则并不能一刀切）
```js
// bad: item, name, key 都表示同一个变量 
foo.map(item => a(item))
 
function a(name) {
  return b(name)
}
 
function b(key) {
  console.log(key)
}
 
// good
foo.map(a)
 
function a(key) {
  return b(key)
}
 
function b(key) {
  console.log(key)
}
```
#### 其他
1. 不要使用魔法运算符格式化
```js
const foo = '123';
const bar = +foo; // bad
const bar = Number(foo); // good
 
const foo = 122.2
const bar = ~~foo; // bad
const bar = parseInt(foo); // good
 
const foo = 122.2
const bar = '' + foo; // bad
const bar = String(foo); // good
```

2. 不要使用多级三目运算符
```js
// bad
const foo = bar ? 1 : zoo ? 2 : baz ? 3 : 4;
 
// good
const a = baz ? 3 : 4;
const b = zoo ? 2 : a;
const foo = bar ? 1: b;
 
let foo = 4;
if (bar) {
  foo = 1;
} else if (zoo) {
  foo = 2;
} else if (baz) {
  foo = 3;
}
```
3. 不要增加无意义的空行，每一个空行应该有其具体意义
4. 不要使用传递聚合类的 this
```js
// bad
class Foo {
  constructor() {
    this.bar = new Bar();
    this.zoo = new Zoo();
  }
 
  getFoo() {
    return this.bar.getBar(this); // Foo 是聚合类，将 this 传入 Bar，Bar 具有 Foo 的所有能力，这里产生了不可预期的 this
  }
}
 
class Bar {
  getBar(foo) {
    return foo.zoo.getZoo();
  }
}
 
class Zoo {
  getZoo() {}
}
 
// good
class Foo {
  constructor() {
    this.bar = new Bar();
    this.zoo = new Zoo();
  }
 
  getFoo() {
    return this.bar.getBar(this.zoo);
  }
}
 
class Bar {
  getBar(zoo) {
    return zoo.getZoo();
  }
}
 
class Zoo {
  getZoo() {}
}
```