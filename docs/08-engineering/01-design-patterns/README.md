# 8.1 设计模式
> 作者：青松与桑叶
> 本系列教程定位：保姆级、通俗易懂、每一步都可运行、中文原创

## 目录
- [1. 全景：四个考点与一条主线](#1-全景四个考点与一条主线)
- [2. 设计模式全景：GoF 分类与 SOLID](#2-设计模式全景gof-分类与-solid)
- [3. RAII：把资源生命周期绑在对象上](#3-raii把资源生命周期绑在对象上)
- [4. 手写 RAII 包装器：FileHandle 与文件智能指针](#4-手写-raii-包装器filehandle-与文件智能指针)
- [5. RAII 全家桶、边界与反模式](#5-raii-全家桶边界与反模式)
- [6. 单例：管什么、为什么挨骂](#6-单例管什么为什么挨骂)
- [7. 四种单例写法的演进](#7-四种单例写法的演进)
- [8. DCL 为什么翻车：重排与 magic static 底层](#8-dcl-为什么翻车重排与-magic-static-底层)
- [9. 实验一：500 个线程抢单例](#9-实验一500-个线程抢单例)
- [10. Meyers 单例工程细节与 call_once](#10-meyers-单例工程细节与-call_once)
- [11. 链接层陷阱：SIOF 与动态库里的两个单例](#11-链接层陷阱siof-与动态库里的两个单例)
- [12. 单例的替代者：monostate 与依赖注入](#12-单例的替代者monostate-与依赖注入)
- [13. 工厂家族总览：三级演进](#13-工厂家族总览三级演进)
- [14. 简单工厂实战：从 switch 到注册表](#14-简单工厂实战从-switch-到注册表)
- [15. 工厂方法实战：框架的扩展点](#15-工厂方法实战框架的扩展点)
- [16. 抽象工厂实战与三兄弟选型](#16-抽象工厂实战与三兄弟选型)
- [17. 实验二：插件注册表工厂](#17-实验二插件注册表工厂)
- [18. 观察者：从轮询到订阅](#18-观察者从轮询到订阅)
- [19. 经典观察者实现](#19-经典观察者实现)
- [20. 观察者的生死线：悬空与重入](#20-观察者的生死线悬空与重入)
- [21. 现代观察者：回调与 RAII 订阅凭据](#21-现代观察者回调与-raii-订阅凭据)
- [22. 实验三：自动退订的事件总线](#22-实验三自动退订的事件总线)
- [23. 组合实战：四个模式在项目里怎么配合](#23-组合实战四个模式在项目里怎么配合)
- [24. 踩坑清单](#24-踩坑清单)
- [25. 面试真题](#25-面试真题)
- [26. 参考资料](#26-参考资料)
- [27. 上一节 | 下一节](#27-上一节--下一节)

---

## 1. 全景：四个考点与一条主线

前面七个部分把语言、系统、网络、数据库的原理都讲完了。从这一章开始进入工程层：原理你会了，代码怎么组织才能让面试官眼前一亮？答案就是设计模式。但 C++ 面试考设计模式和 Java 面试不一样——**面试官不爱听你背 23 种模式的名字，他爱看你手写单例、追问线程安全、逼你解释 RAII 为什么异常安全**。

本章按路线图只讲四个最高频的考点，它们正好构成三条线：

- **创建型线**：单例（怎么保证全进程只有一个实例？多线程抢着初始化怎么办？）和工厂（怎么把"造对象"和"用对象"解耦？）。这条线考的是你对对象生命周期和耦合的理解。
- **行为型线**：观察者（一个对象变了，怎么通知一群依赖它的对象？观察者先死了怎么办？）。这条线考的是事件驱动设计和生命周期管理，网络库、GUI、嵌入式传感器上报全是它。
- **C++ 惯用法线**：RAII（资源获取即初始化）。严格说它不是 GoF 模式，而是 C++ 独有的语言级惯用法，但它是上面所有模式的底座——工厂返回 `unique_ptr`、单例自动析构、订阅凭据自动退订，全靠它。

一条主线贯穿全章：**C++ 的设计模式 = 面向对象的多态 + RAII 的生命周期管理**。别的语言讲模式要配一堆手动清理代码，C++ 用析构函数把清理自动化了，这是你答题时最能体现"C++ 味"的地方。

本章环境约定：

1. 所有代码用 **C++17** 编译：`g++ -std=c++17 -Wall -Wextra demo.cpp -o demo && ./demo`；带多线程的实验额外加 `-pthread`。
2. 每个实验都是**单文件、零第三方依赖**，复制保存即可编译运行；文件操作实验只在当前目录生成一个 `raii_demo.txt`，做完可删。
3. 下文 cpp 块是完整可编译代码或可直接嵌入的片段，注释全中文；text 块是示意图或预期输出。
4. 标注**「反例，不要运行」**的代码是故意写错的演示（数据竞争属于未定义行为），只用来讲原理，别真跑。
5. 单例、工厂、观察者的完整可运行版本分别在实验一、二、三，前面小节的片段侧重讲结构。

## 2. 设计模式全景：GoF 分类与 SOLID

先给一张地图，面试被问"你知道哪些设计模式"时按类别说，比乱报菜名专业得多。GoF（《设计模式》四位作者）总结了 23 种，分三大类：

| 类别 | 解决什么 | 模式清单 | C++ 面试热度 |
|------|----------|----------|--------------|
| 创建型（5 种） | 对象怎么造出来 | 单例、工厂方法、抽象工厂、建造者、原型 | 单例★★★★★、工厂★★★★ |
| 结构型（7 种） | 对象怎么组合 | 适配器、装饰器、代理、外观、桥接、组合、享元 | 代理★★★、适配器★★★ |
| 行为型（11 种） | 对象怎么协作 | 观察者、策略、模板方法、命令、迭代器、状态、责任链、访问者、中介者、备忘录、解释器 | 观察者★★★★、策略★★★ |

两个容易被追问的细节：**简单工厂不在 GoF 23 种之列**，它只是一个编程习惯，但面试常拿它当工厂方法的垫脚石；**RAII 也不在 23 种之列**，它是 C++ 惯用法（idiom），答题时主动区分"模式"和"惯用法"会加分。

模式不是目的，原则才是。SOLID 五原则是模式背后的"为什么"：

| 原则 | 一句话 | 本章对应 |
|------|--------|----------|
| S 单一职责 | 一个类只有一个变化的理由 | 工厂把"造对象"从业务类里拆出去 |
| O 开闭原则 | 对扩展开放，对修改关闭 | 注册表工厂加新产品不改老代码 |
| L 里氏替换 | 子类能无缝替换父类 | 工厂返回的产品都实现同一接口 |
| I 接口隔离 | 不强迫依赖用不到的接口 | 观察者接口只有一个 update |
| D 依赖倒置 | 依赖抽象，不依赖具体 | 客户端只认识 Codec 接口，不认识 JsonCodec |

面试官问"设计模式有什么用"，标准答法不是"复用代码"，而是：**把变化隔离在抽象后面，让新增功能不改已有代码（开闭），让模块之间只通过接口说话（倒置）**。下面逐个拆。

## 3. RAII：把资源生命周期绑在对象上

先讲底座。RAII 全称 Resource Acquisition Is Initialization（资源获取即初始化），更贴切的别名是 SBRM（Scope-Bound Resource Management，作用域绑定资源管理）。定义一句话：**构造函数里获取资源，析构函数里释放资源，资源的生命周期就等于对象的生命周期**。

注意"资源"远不止内存：文件句柄、socket、互斥锁、线程、数据库连接、显存……任何"用完必须还"的东西都是资源。看一个最能说明问题的对比（锁也是资源）：

```cpp
#include <mutex>
std::mutex m;
void work();          // 假设这个函数可能抛异常
bool ready();         // 假设这是某个业务检查

void bad() {          // 手动加解锁：三条退出路径，两条会漏
    m.lock();
    work();           // 路径一：work 抛异常 → 直接跳走，锁永远不释放
    if (!ready())     // 路径二：提前 return → 同样忘了 unlock
        return;
    m.unlock();       // 路径三：正常走完 → 只有这条路是对的
}

void good() {         // RAII：构造即加锁，析构即解锁
    std::lock_guard<std::mutex> lk(m);
    work();           // 抛异常？栈展开会析构 lk，锁照样释放
    if (!ready())
        return;       // 提前返回？lk 析构，锁照样释放
}                     // 正常结束？lk 析构，锁照样释放
```

为什么敢保证"抛异常也会析构"？这靠的是 C++ 核心语言机制**栈展开（stack unwinding）**：异常向上传播时，途经的每个作用域里已构造完成的局部对象都会被逆序析构。这是语言标准保证的，不是库的魔法。所以 RAII 的异常安全不是"尽量不漏"，而是"语法层面不可能漏"。

底层还有三条配套规则，面试深挖时用得上：

1. **逆序释放**：同一作用域内，后构造的先析构，天然满足"先拿的后还"（先开数据库再开事务，析构时先关事务再关数据库）。
2. **构造函数抛异常时的兜底**：对象自身没构造完，它自己的析构函数**不会**执行；但已经构造完成的成员和基类子对象会按初始化逆序析构。所以每个成员各自用 RAII 管好自己，半成品对象也不会漏资源。
3. **析构函数不许抛异常**：C++11 起析构函数默认 `noexcept`；若栈展开途中析构又抛异常，直接 `std::terminate` 整个进程。析构里可能失败的操作（如 `close` 返回错误）只能记日志，不能抛。

C 读者对照一下：Linux 内核里 `goto err_free_xxx` 的错误处理链，就是手工版的 RAII——每条退出路径都要人肉记得释放前面拿到的资源，漏一个就是泄漏。C++ 把这件事交给了编译器和析构函数。GCC 还有个 `__attribute__((cleanup))` 扩展能在 C 里模拟自动清理，嵌入式代码里偶尔能见到。

## 4. 手写 RAII 包装器：FileHandle 与文件智能指针

光用标准库不够，面试常让你"手写一个管理文件句柄的 RAII 类"。完整可运行版本：

```cpp
// file_handle.cpp —— g++ -std=c++17 -Wall -Wextra file_handle.cpp -o fh && ./fh
#include <cstdio>
#include <stdexcept>
#include <string>
#include <utility>      // std::exchange

class FileHandle {
public:
    // 构造即获取：打开失败直接抛异常，绝不让"空壳对象"流出去
    FileHandle(const char* path, const char* mode)
        : fp_(std::fopen(path, mode)) {
        if (!fp_)
            throw std::runtime_error(std::string("打开失败: ") + path);
    }
    // 析构即释放：fclose 不会抛异常，符合析构规范
    ~FileHandle() { if (fp_) std::fclose(fp_); }

    // 资源独占：禁止拷贝，否则两个对象析构时 fclose 同一个 FILE* 两次
    FileHandle(const FileHandle&) = delete;
    FileHandle& operator=(const FileHandle&) = delete;

    // 允许移动：所有权转移，源对象置空，保证任何时刻只有一个主人
    FileHandle(FileHandle&& other) noexcept
        : fp_(std::exchange(other.fp_, nullptr)) {}
    FileHandle& operator=(FileHandle&& other) noexcept {
        if (this != &other) {
            if (fp_) std::fclose(fp_);              // 先释放自己旧的资源
            fp_ = std::exchange(other.fp_, nullptr); // 再接管对方的
        }
        return *this;
    }

    std::FILE* get() const { return fp_; }          // 借用，不转移所有权
private:
    std::FILE* fp_ = nullptr;
};

int main() {
    try {
        FileHandle f("raii_demo.txt", "w");
        std::fputs("第一行：正常写入\n", f.get());
        throw std::runtime_error("模拟中途出错");    // f 还没出作用域就抛异常
    } catch (const std::exception& e) {
        std::printf("捕获异常: %s\n", e.what());     // 但 f 已析构，文件已关闭
    }
    // 验证：能再次打开追加，说明上一次句柄确实被正确关闭了
    FileHandle g("raii_demo.txt", "a");
    std::fputs("第二行：异常之后文件依然完好\n", g.get());
    std::puts("两次句柄都由 RAII 自动关闭");
}
```

预期输出：

```text
捕获异常: 模拟中途出错
两次句柄都由 RAII 自动关闭
```

手写 RAII 类的四件套口诀：**构造获取（失败就抛）、析构释放（绝不抛）、禁拷贝、可移动（源置空）**。`unique_ptr`、`lock_guard` 全是这个套路。

如果资源句柄恰好是指针，可以偷懒用 `unique_ptr` 加自定义删除器，连类都不用写：

```cpp
#include <cstdio>
#include <memory>

int main() {
    // 第二个模板参数是删除器类型：这里用函数指针 int(*)(FILE*)
    std::unique_ptr<std::FILE, int(*)(std::FILE*)>
        fp(std::fopen("raii_demo.txt", "a"), &std::fclose);
    if (fp)
        std::fputs("第三行：unique_ptr 版 RAII\n", fp.get());
}   // fp 析构时调用 fclose，而不是 delete
```

一个嵌入式/系统岗爱追问的坑：**文件描述符 fd 是 int，不是指针，而且 0 是合法 fd（标准输入）**。所以不能照搬"空指针表示无资源"的套路，空状态必须用 -1 表示；`unique_ptr<int>` 那类指针技巧也别用，老老实实写一个 `UniqueFd` 类（把上面 FileHandle 的 `FILE*` 换成 `int`、空值换成 -1、`fclose` 换成 `close` 即可）。

## 5. RAII 全家桶、边界与反模式

标准库里现成的 RAII 类，按资源类型记一张表：

| 资源 | RAII 类 | 获取时机 | 释放动作 |
|------|---------|----------|----------|
| 堆内存（独占） | `std::unique_ptr` | make_unique | delete |
| 堆内存（共享） | `std::shared_ptr` | make_shared | 计数归零时 delete |
| 互斥锁 | `std::lock_guard` / `std::unique_lock` | 构造加锁 | 析构解锁 |
| 读写锁读端 | `std::shared_lock`（C++14） | 构造加读锁 | 析构解读锁 |
| 线程 | `std::jthread`（C++20） | 构造启动 | 析构请求停止并 join |
| 文件流 | `std::ifstream` / `ofstream` | 构造打开 | 析构关闭 |
| 动态数组/字符串 | `vector` / `string` | 构造分配 | 析构释放 |

两个容易忽略的点：`std::thread` **不是**完整 RAII——析构时若还 joinable 会直接 `terminate`，逼你显式 join/detach；C++20 的 `jthread` 才补上了自动 join。`lock_guard` 与 `unique_lock` 的区别：后者支持延迟加锁、中途 unlock、配合条件变量，代价是多一个状态标志，能用前者就用前者。

再补一个万能补丁 **ScopeGuard**：任何"退出时要做的事"都能包成 RAII，适合接管 C 库资源或临时状态：

```cpp
#include <utility>

template <typename F>
class ScopeGuard {
public:
    explicit ScopeGuard(F f) : f_(std::move(f)), active_(true) {}
    ~ScopeGuard() { if (active_) f_(); }   // 退出作用域就执行清理
    void dismiss() { active_ = false; }    // 业务成功，取消清理（如提交事务）
    ScopeGuard(const ScopeGuard&) = delete;
    ScopeGuard& operator=(const ScopeGuard&) = delete;
private:
    F f_;
    bool active_;
};
// C++17 类模板实参推导：ScopeGuard g([&]{ ... }); 不用写模板参数
```

RAII 的边界也要心里有数：**它只能管理"使用前必须获取、用完必须归还"的资源**。CPU 时间、网络带宽、缓存容量、栈内存这类东西构造函数没法"获取"，RAII 管不了，得靠调度、限流等其他手段。面试被问"RAII 是万能的吗"，答出这个边界比吹它万能更加分。

最后是反模式：**两阶段初始化**（构造空对象 + `open()`/`init()` 成员函数 + `close()`）。这种类把"对象存在"和"资源可用"拆成两个状态，使用者必须记得检查是否初始化、记得手动 close，等于把 RAII 的保证全扔了。构造失败就抛异常，让"活着的对象一定可用"成为类不变量，这才是 C++ 的正确姿势。

## 6. 单例：管什么、为什么挨骂

单例的意图两句话：**保证一个类全进程只有一个实例，并提供一个全局访问点**。典型正当用户：硬件设备句柄（一块串口只有一个）、加载一次的全局配置、进程级日志器、指标上报器。

但它也是被骂得最凶的模式，骂点要能主动说出来：

- **隐藏依赖**：函数内部偷偷调 `Config::instance()`，看函数签名根本不知道它依赖配置，单元测试没法隔离。
- **全局可变状态**：谁都能改，出了 bug 不知道谁改的；多线程下还得额外加锁。
- **生命周期失控**：静态对象的构造/析构顺序跨文件不可控（第 11 节展开）。

所以现代 C++ 的共识是：**能不用就不用，要用就用对写法，用的时候把依赖显式传进去**（第 12 节的依赖注入）。面试官问"单例有什么问题"，你先答这三条再给写法，层次立刻不一样。

还有一个高频误区先打预防针：**单例的"线程安全"只指初始化那一次**。多个线程同时调用实例的成员函数，该加锁还得加锁，单例本身不帮你。

## 7. 四种单例写法的演进

面试手写单例，按这四代演进讲，每一代解决上一代的什么问题：

**第一代：懒汉式裸指针（反例，不要运行）**

```cpp
class Config {
public:
    static Config* instance() {
        if (inst_ == nullptr)        // ① 检查
            inst_ = new Config;      // ② 构造 ③ 赋值——三步都不是原子的
        return inst_;
    }
private:
    inline static Config* inst_ = nullptr;
};
```

两个线程同时走到①，都看到空指针，各 new 一个——构造两次，泄漏一个，"单例"名存实亡。

**第二代：饿汉式静态成员**

```cpp
class Config {
public:
    static Config& instance() { return inst_; }
private:
    Config() = default;
    static Config inst_;      // main 之前就构造好了
};
Config Config::inst_;         // 类外定义
```

线程创建之前对象已存在，天然没有初始化竞争。代价：不管用不用都构造（浪费）、无法传参延迟初始化、跨编译单元的全局构造顺序不可控（SIOF，见第 11 节）。

**第三代：双重检查锁 DCL（历史方案，今天不必写）**

```cpp
#include <atomic>
#include <mutex>

class Config {
public:
    static Config* instance() {
        // 第一次检查：acquire 保证看到非空指针时，对象一定构造完了
        Config* p = inst_.load(std::memory_order_acquire);
        if (!p) {
            std::lock_guard<std::mutex> lk(mtx_);
            // 第二次检查：锁内再查一次，防止排队期间别人已构造
            p = inst_.load(std::memory_order_relaxed);
            if (!p) {
                p = new Config;
                inst_.store(p, std::memory_order_release); // release 发布构造结果
            }
        }
        return p;
    }
private:
    inline static std::atomic<Config*> inst_{nullptr};
    inline static std::mutex mtx_;
};
```

这是 C++11 内存模型下**正确**的 DCL，但它的存在感只剩面试——因为第四代一行顶它十行。

**第四代：Meyers 单例（C++11 起的标准答案）**

```cpp
class Config {
public:
    static Config& instance() {
        static Config inst;   // 首次调用时构造；并发首次调用，只有一个线程构造，其余等待
        return inst;
    }
    Config(const Config&) = delete;
    Config& operator=(const Config&) = delete;
    Config(Config&&) = delete;
    Config& operator=(Config&&) = delete;
private:
    Config() = default;
    ~Config() = default;
};
```

标准原文（[stmt.dcl]）：**若多个线程同时首次进入该声明，只有一个执行初始化，其余阻塞等待完成**。这就是"magic static"。懒加载、线程安全、自动析构、零手写锁，四个愿望一次满足。

| 写法 | 懒加载 | 线程安全 | 自动析构 | 主要问题 |
|------|--------|----------|----------|----------|
| 懒汉裸指针 | 是 | 否 | 否 | 数据竞争、泄漏 |
| 饿汉静态成员 | 否 | 是（main 前） | 是 | SIOF、无法延迟 |
| DCL + atomic | 是 | 是 | 否（裸 new） | 复杂、易写错内存序 |
| Meyers | 是 | 是（标准保证） | 是 | 析构顺序、动态库场景有坑 |

## 8. DCL 为什么翻车：重排与 magic static 底层

面试官最爱追问："C++11 之前 DCL 为什么是错的？"关键在 `inst_ = new Config` **不是原子操作**，它编译后大致是三步，而②③可能被编译器或 CPU 重排：

```text
线程 A 执行 inst_ = new Config：
  ① 分配原始内存
  ② 在这块内存上构造对象
  ③ 把地址写进 inst_
  正常顺序 ①→②→③；重排后可能 ①→③→②

线程 B 同时执行第一次检查：
  if (inst_ != nullptr)      // ③已执行、②还没执行 → 判断成立！
      inst_->load();         // 拿到的是"未构造完成"的对象 → 未定义行为
```

C++03 没有内存模型，你没有任何手段禁止这个重排（volatile 也不行，它不管原子性和顺序）。C++11 给了 `atomic` 的 acquire/release 语义才把 DCL 救活：release 之前的写（构造）不会被重排到 store 之后，acquire 读到非空就一定能看到构造结果。

那 magic static 底层又是怎么实现的？以 Linux 上 GCC/Clang 的 Itanium ABI 为例，编译器给每个函数局部 static 配一个**守卫变量（guard variable）**：

```text
Config::instance() 被调用：
  快路径：原子读守卫字节 → 已初始化？直接返回对象地址（一次 load，几乎零开销）
  慢路径：__cxa_guard_acquire  → 抢"初始化权"，抢不到就等
          执行 Config 构造函数
          __cxa_guard_release  → 置"已完成"标志，唤醒等待者
  若构造中递归回到同一初始化 → ABI 检测到后直接 abort（防死锁）
```

三个推论：初始化完成后每次调用只多一次原子读，性能与手写 DCL 相当甚至更好；构造函数抛异常时守卫会复位，下次调用重新尝试初始化；单线程嵌入式项目可用 `-fno-threadsafe-statics` 关掉守卫省体积——前提是你真能保证单线程。MSVC 从 VS2015 起同样支持 magic static。

## 9. 实验一：500 个线程抢单例

空口无凭，写个程序验证"500 个线程同时首次调用，构造函数只执行一次"：

```cpp
// race.cpp —— g++ -std=c++17 -Wall -Wextra -pthread race.cpp -o race && ./race
#include <atomic>
#include <cstdio>
#include <mutex>
#include <set>
#include <thread>
#include <vector>

class Config {
public:
    static Config& instance() {
        static Config inst;              // magic static：并发首次调用只构造一次
        return inst;
    }
    inline static std::atomic<int> ctor_count{0};  // 统计构造次数
    Config(const Config&) = delete;
    Config& operator=(const Config&) = delete;
private:
    Config() { ctor_count.fetch_add(1); }          // 每构造一次计数加一
};

int main() {
    constexpr int N = 500;
    std::vector<std::thread> threads;
    std::mutex m;
    std::set<Config*> addrs;             // 收集每个线程拿到的地址

    for (int i = 0; i < N; ++i) {
        threads.emplace_back([&] {
            Config* p = &Config::instance();       // 500 个线程同时抢首次初始化
            std::lock_guard<std::mutex> lk(m);     // set 不是线程安全的，要加锁
            addrs.insert(p);
        });
    }
    for (auto& t : threads) t.join();

    std::printf("构造次数   = %d（应为 1）\n", Config::ctor_count.load());
    std::printf("不同地址数 = %zu（应为 1）\n", addrs.size());
}
```

预期输出：

```text
构造次数   = 1（应为 1）
不同地址数 = 1（应为 1）
```

两个观察点：构造次数恒为 1，说明标准保证兑现；500 个地址全相同，说明大家拿到的是同一个对象。把 `static Config inst` 换成第一代裸指针写法再跑，构造次数就可能大于 1——但那是数据竞争（UB），结果不可复现，所以正文只让你跑正确版本。想加难度，可以把线程数提到 5000，或在构造函数里 `sleep` 一百毫秒放大竞争窗口，结论不变。

## 10. Meyers 单例工程细节与 call_once

Meyers 单例看着只有三行，工程细节全是面试追问点。

**细节一：四个特殊成员都要 delete**。只删拷贝不删移动，`Config c = std::move(Config::instance());` 就能把单例的内脏搬走，造出第二个逻辑实例。拷贝构造、拷贝赋值、移动构造、移动赋值，一个都不能少。另外 `instance()` 必须返回**引用**——返回值为值的话每次调用都拷贝一份，单例直接失效（编译器还会因为你删了拷贝而报错，算是双保险）。

**细节二：构造函数里禁止递归调 instance()**。构造还没完成又进入同一个 static 的初始化，属于未定义行为，典型表现是死锁或 abort（第 8 节的守卫检测）。构造函数保持简单，别在里面绕一圈又来找自己。

**细节三：析构顺序与"死引用"**。静态对象按构造的**逆序**析构。若 Logger 先构造、Config 后构造，退出时 Config 先死、Logger 后死；此时 Logger 的析构函数里再写日志没问题，但反过来 Config 析构里调 Logger 就可能踩到已析构对象：

```text
构造顺序：Logger → Config        （谁先被首次调用谁先构造）
析构顺序：Config → Logger        （逆序）
Config 析构里调 Logger  ✓ 安全（Logger 还活着）
Logger 析构里调 Config  ✗ 死引用（Config 已析构，UB）
```

对策按优先级：让单例之间析构期互不引用；在 main 开头按依赖顺序主动调一遍 instance()，把构造顺序钉死（被依赖者先构造、后析构）；极端场景用"凤凰单例"（析构后用 placement new 原地复活，但两个凤凰互相复活会死循环，慎用）；或者干脆故意泄漏——进程退出时不析构，让操作系统回收，日志器常这么干。

**细节四：call_once 是兄弟不是替代**。`std::call_once` + `std::once_flag` 提供同样的"恰好一次"保证，适合初始化动作不是构造函数、或需要传参的场景：

```cpp
#include <memory>
#include <mutex>

class Device {
public:
    static Device& instance() {
        // lambda 里可以带任意初始化逻辑、任意参数
        std::call_once(flag_, [] { inst_.reset(new Device); });
        return *inst_;
    }
private:
    Device() = default;
    inline static std::once_flag flag_;
    inline static std::unique_ptr<Device> inst_;
};
```

两条规则记牢：callable 抛异常时标志**不置位**，异常向外传播，下一个调用者会重试；对同一个 flag 递归 call_once 是未定义行为，典型表现是死锁。默认选 Meyers，需要显式控制初始化时机/参数才用 call_once。

## 11. 链接层陷阱：SIOF 与动态库里的两个单例

这两个坑不写代码碰不到，但大厂面试和真实事故里出镜率极高。

**SIOF（Static Initialization Order Fiasco，静态初始化顺序灾难）**：不同编译单元里的全局对象，动态初始化顺序标准**不作保证**（实际受链接顺序影响，不可依赖）。一个全局对象的构造函数用了另一个全局对象，就可能用到"还没构造"的它：

```cpp
// database.cpp
Database g_db;                  // 某个时刻构造，顺序不受你控制

// cache.cpp
extern Database g_db;
struct Cache {
    Cache() { g_db.connect(); } // 若 g_db 还没构造 → UB，且没有任何报错
} g_cache;
```

解法就是 Meyers 单例的思想——**construct on first use**：把全局对象包进函数，用函数局部 static 延迟到首次调用才构造。调用顺序就是构造顺序，确定性回来了。这也是"饿汉式不如 Meyers"的深层原因。

**动态库复制坑**：单例写在静态库 `libfoo.a` 里，而 `libA.so` 和 `libB.so` 都链接了它——两个动态库各自得到一份目标文件副本，各有一个函数局部 static：

```text
libfoo.a ──┬──> libA.so（内含 singleton.o，static 实例 A）
           └──> libB.so（内含 singleton.o，static 实例 B）
可执行文件同时加载 A、B → 进程里出现"两个单例"，各自状态独立
```

修法：把单例放进**唯一的动态库** `libfoo.so`，A、B 都动态链接它；符号用默认可见性导出（若编译开了 `-fvisibility=hidden`，给单例类加 `__attribute__((visibility("default")))`），让动态链接器全进程去重。Windows 对应 `dllexport/dllimport`。

**静态库死-strip 坑**（注册表模式配套）：自注册插件所在的编译单元若没有任何符号被外部引用，链接器可能整个丢弃它，注册代码根本没机会执行。GNU ld 用 `--whole-archive`、macOS 用 `-force_load`、MSVC 用 `/WHOLEARCHIVE` 强制保留。第 17 节的注册表工厂在静态库场景就要防这一手。

## 12. 单例的替代者：monostate 与依赖注入

**monostate（单态）**：不限制实例个数，但所有实例共享同一份 static 数据——"看起来随便 new，其实状态只有一份"：

```cpp
class AppLog {
public:
    void set_level(int lv) { level_ = lv; }   // 任何实例改的都是同一份
    int level() const { return level_; }
private:
    inline static int level_ = 0;             // 全体实例共享
};
// AppLog a, b;  a.set_level(2);  b.level() == 2
```

| 维度 | 单例 | monostate |
|------|------|-----------|
| 实例个数 | 强制一个（私有构造） | 随便构造 |
| 共享方式 | 唯一对象 | 全 static 成员 |
| 继承 | 困难（构造私有） | 正常继承 |
| 意图表达 | 类型层面写明"只有一个" | 隐式共享，读代码易困惑 |
| 测试替换 | 需要 reset 或注入 | 直接换 static 状态 |

**依赖注入（DI）**：治"隐藏依赖"的正药。函数不再内部偷调 instance()，而是把依赖做成参数，单例只当默认值：

```cpp
// Order/Config/Logger 为示意类型，重点看依赖的传递方式
// 生产代码：默认参数取真实单例，调用方无感
void process(const Order& o,
             Config& cfg = Config::instance(),
             Logger& log = Logger::instance()) {
    log.write(cfg.get("prefix") + o.id);
}
// 测试代码：传 mock，不碰任何单例
// process(order, mock_cfg, mock_log);
```

一句话总结面试答法：**单例是"默认实例的提供者"，不该是"获取实例的唯一通道"**。需要几个实例未来可能变的（连接池、缓存），从第一天就注入，别写死单例。

## 13. 工厂家族总览：三级演进

工厂解决的问题一句话：**`new ConcreteClass()` 把调用方和具体类焊死了，每加一种产品就要改一遍所有创建点**。把创建逻辑收进一个"工厂"，调用方只认识抽象接口，耦合就解开了。三级演进：

| 级别 | 机制 | 扩展方式 | 痛点 |
|------|------|----------|------|
| 简单工厂 | 一个静态函数 + switch 选类型 | 加产品要改 switch | 违反开闭原则 |
| 工厂方法 | 基类声明虚的创建函数，子类重写 | 加产品 = 加一个子类 | 子类数量膨胀 |
| 抽象工厂 | 一个接口声明一族创建函数 | 加"产品族" = 加一个工厂实现 | 加"产品种类"要改所有工厂 |

注意两个认知纠偏：简单工厂不是 GoF 模式但面试必考；**工厂方法不一定每次 new 新对象**——返回缓存、对象池里的现成对象完全可以，构造函数做不到这一点（它只能造新的），这正是"用普通方法而非构造函数创建对象"的价值。

## 14. 简单工厂实战：从 switch 到注册表

先看最朴素的版本。产品接口 + 两个实现 + 一个 switch 工厂：

```cpp
#include <memory>
#include <string>

class Codec {                              // 抽象产品：只约定能力
public:
    virtual ~Codec() = default;            // 多态基类必须虚析构（见踩坑）
    virtual std::string encode(const std::string& kv) const = 0;
};
class JsonCodec : public Codec {
public:
    std::string encode(const std::string& kv) const override {
        return "{\"" + kv + "\"}";
    }
};
class XmlCodec : public Codec {
public:
    std::string encode(const std::string& kv) const override {
        return "<" + kv + "/>";
    }
};

std::unique_ptr<Codec> make_codec(const std::string& type) {
    if (type == "json") return std::make_unique<JsonCodec>();
    if (type == "xml")  return std::make_unique<XmlCodec>();
    return nullptr;                        // 未知类型：返回空，调用方必须检查
}
// 客户端：auto c = make_codec("json");  c->encode("k=v");
```

返回 `unique_ptr<Codec>` 而不是裸指针，是现代 C++ 工厂的标配：所有权随返回值移动给调用方，中途抛异常也不泄漏（RAII 又一次兜底）。

痛点显而易见：加一个 YamlCodec，必须回来改 `make_codec` 的 if-else——开闭原则破了。**注册表改造**：把"类型名 → 怎么造"做成一张可运行时登记的表：

```cpp
#include <functional>
#include <unordered_map>

class CodecRegistry {
public:
    using Maker = std::function<std::unique_ptr<Codec>()>;
    static CodecRegistry& instance() {     // 注册表本身用 Meyers 单例
        static CodecRegistry r;
        return r;
    }
    void add(const std::string& name, Maker m) { makers_[name] = std::move(m); }
    std::unique_ptr<Codec> create(const std::string& name) const {
        auto it = makers_.find(name);
        return it == makers_.end() ? nullptr : it->second();
    }
    CodecRegistry(const CodecRegistry&) = delete;
    CodecRegistry& operator=(const CodecRegistry&) = delete;
private:
    CodecRegistry() = default;
    std::unordered_map<std::string, Maker> makers_;
};
// 新增产品只需登记一行，工厂代码一个字不改：
// CodecRegistry::instance().add("yaml", []{ return std::make_unique<YamlCodec>(); });
```

switch 变成了查表，"修改工厂"变成了"登记新产品"，开闭原则回来了。这张表就是第 17 节实验的主角，也是插件系统、协议解析器、驱动框架的通用骨架。

## 15. 工厂方法实战：框架的扩展点

工厂方法把"造什么"的决定权交给**子类**。关键认知：**创建者（Creator）的主业不是造对象，而是跑业务逻辑**，造对象只是业务中可被替换的一步：

```cpp
#include <cstdio>
#include <memory>
#include <string>

class ReportApp {                          // 创建者：核心业务在这里
public:
    virtual ~ReportApp() = default;
    void run(const std::string& data) {    // 业务逻辑只依赖抽象 Codec
        auto codec = create_codec();       // 这一步交给子类决定
        std::printf("输出: %s\n", codec->encode(data).c_str());
    }
protected:
    virtual std::unique_ptr<Codec> create_codec() = 0;  // 工厂方法 = 扩展点
};

class JsonApp : public ReportApp {         // 具体创建者：只改写"造什么"
protected:
    std::unique_ptr<Codec> create_codec() override {
        return std::make_unique<JsonCodec>();
    }
};
class XmlApp : public ReportApp {
protected:
    std::unique_ptr<Codec> create_codec() override {
        return std::make_unique<XmlCodec>();
    }
};

// 客户端：框架代码 run() 完全复用，换产品 = 换创建者子类
// std::unique_ptr<ReportApp> app = std::make_unique<JsonApp>();
// app->run("k=v");   // 输出: 输出: {"k=v"}
```

两个面试追问点：

1. **和模板方法的关系**：`run()` 定骨架、`create_codec()` 留钩子，这正是模板方法的结构——工厂方法可以看作模板方法的一种特殊形式（钩子恰好用来造对象）。
2. **框架怎么让用户扩展**：开源库把内部组件的创建集中到一个可重写的工厂方法里，用户继承框架类、重写该方法返回自定义组件，框架其余代码原样复用。Qt 的 `QAbstractItemView` 系列、各种 Logger 库的 sink 定制都是这个思路。

适用场景记三条：事先不知道要造哪些具体类；给库/框架留扩展钩子；想复用昂贵对象（连接池——工厂方法里查池子，有空闲返回空闲，没有才 new）。

## 16. 抽象工厂实战与三兄弟选型

当产品不是单个而是**一族配套对象**时，升级到抽象工厂。例：UI 主题要同时换按钮和复选框，两者必须风格一致：

```cpp
#include <cstdio>
#include <memory>

class Button   { public: virtual ~Button() = default;   virtual void draw() = 0; };
class Checkbox { public: virtual ~Checkbox() = default; virtual void draw() = 0; };

class DarkButton : public Button     { public: void draw() override { std::puts("深色按钮"); } };
class DarkCheckbox : public Checkbox { public: void draw() override { std::puts("深色复选框"); } };
class LightButton : public Button    { public: void draw() override { std::puts("浅色按钮"); } };
class LightCheckbox : public Checkbox { public: void draw() override { std::puts("浅色复选框"); } };

class WidgetFactory {                  // 抽象工厂：一族创建函数
public:
    virtual ~WidgetFactory() = default;
    virtual std::unique_ptr<Button>   make_button() = 0;
    virtual std::unique_ptr<Checkbox> make_checkbox() = 0;
};
class DarkFactory : public WidgetFactory {
public:
    std::unique_ptr<Button>   make_button() override   { return std::make_unique<DarkButton>(); }
    std::unique_ptr<Checkbox> make_checkbox() override { return std::make_unique<DarkCheckbox>(); }
};
class LightFactory : public WidgetFactory {
public:
    std::unique_ptr<Button>   make_button() override   { return std::make_unique<LightButton>(); }
    std::unique_ptr<Checkbox> make_checkbox() override { return std::make_unique<LightCheckbox>(); }
};
// 客户端拿一个 WidgetFactory&，造出来的按钮和复选框永远同族，不会混搭
```

选型对比与扩展方向（面试核心）：

| 维度 | 简单工厂 | 工厂方法 | 抽象工厂 |
|------|----------|----------|----------|
| 产品数量 | 一种接口 | 一种接口 | 一族接口 |
| 选择机制 | 参数 + switch/查表 | 继承 + 重写 | 继承 + 重写一组 |
| 加新产品 | 改工厂（注册表版可免） | 加创建者子类 | 改所有工厂接口与实现 |
| 加新"族" | 不涉及 | 不涉及 | 加一个工厂子类，零修改 |
| 典型场景 | 按配置造解析器 | 框架扩展点、对象池 | 跨平台 UI、整套驱动 |

演化路径也值得说：设计初期用工厂方法（简单、好定制），产品成套后演化出抽象工厂；抽象工厂内部那组创建函数，本质就是一组工厂方法。**加产品种类和加产品族是两个正交的扩展轴，没有哪种工厂能同时免修改地覆盖两个轴**——这句话答出来，选型题满分。

## 17. 实验二：插件注册表工厂

把单例 + 注册表工厂 + RAII 组装成一个完整可运行的"插件系统"：

```cpp
// plugin.cpp —— g++ -std=c++17 -Wall -Wextra plugin.cpp -o plugin && ./plugin
#include <cstdio>
#include <functional>
#include <memory>
#include <string>
#include <unordered_map>
#include <vector>

// ---------- 抽象产品 ----------
class Codec {
public:
    virtual ~Codec() = default;
    virtual std::string encode(const std::string& kv) const = 0;
};

// ---------- 注册表（Meyers 单例） ----------
class Registry {
public:
    using Maker = std::function<std::unique_ptr<Codec>()>;
    static Registry& instance() { static Registry r; return r; }
    void add(const std::string& name, Maker m) { makers_[name] = std::move(m); }
    std::unique_ptr<Codec> create(const std::string& name) const {
        auto it = makers_.find(name);
        return it == makers_.end() ? nullptr : it->second();
    }
    Registry(const Registry&) = delete;
    Registry& operator=(const Registry&) = delete;
private:
    Registry() = default;
    std::unordered_map<std::string, Maker> makers_;
};

// ---------- 具体产品：新增插件只加类 + 登记，不改工厂 ----------
class JsonCodec : public Codec {
public:
    std::string encode(const std::string& kv) const override { return "{\"" + kv + "\"}"; }
};
class XmlCodec : public Codec {
public:
    std::string encode(const std::string& kv) const override { return "<" + kv + "/>"; }
};

int main() {
    // 登记插件（真实项目里可由各插件模块自行登记）
    Registry::instance().add("json", [] { return std::make_unique<JsonCodec>(); });
    Registry::instance().add("xml",  [] { return std::make_unique<XmlCodec>();  });

    // 按名字创建，客户端全程只认识 Codec 接口
    for (const std::string& name : std::vector<std::string>{"json", "xml", "yaml"}) {
        auto codec = Registry::instance().create(name);
        if (codec)
            std::printf("%-4s -> %s\n", name.c_str(), codec->encode("k=v").c_str());
        else
            std::printf("%-4s -> 未注册的插件\n", name.c_str());
    }   // unique_ptr 出作用域自动 delete，无一处手动释放
}
```

预期输出：

```text
json -> {"k=v"}
xml  -> <k=v/>
yaml -> 未注册的插件
```

进阶玩法：让插件**自注册**——在插件类里放一个 `inline static` 的注册器成员，其初始化 lambda 调 `Registry::instance().add(...)`，程序启动即登记，main 里一行注册代码都不用写。但记住第 11 节的坑：插件打进静态库时，无人引用的编译单元会被链接器死-strip，需要 `--whole-archive` 保住它。C 世界的对照物：Linux 内核的 `file_operations` 函数指针表 + 各驱动注册函数，就是 C 语言版的注册表工厂。

## 18. 观察者：从轮询到订阅

场景：商店新品到货，关心的人想知道。两种笨办法：顾客每天跑一趟商店问（**轮询**，浪费双方资源）；商店给所有人发邮件（**广播**，骚扰不关心的人）。观察者模式给出第三种：**关心的人登记订阅，商店到货时只通知订阅者**。

角色四个，面试按这个名字说：

| 角色 | 职责 | 例子 |
|------|------|------|
| Subject（目标/发布者） | 维护订阅列表，状态变化时遍历通知 | 传感器数据源、股票行情 |
| ConcreteSubject | 具体业务 + 触发通知的时机 | 温度传感器 |
| Observer（观察者/订阅者） | 声明更新接口（通常一个 update） | 显示面板接口 |
| ConcreteObserver | 收到通知后做自己的事 | 屏幕刷新、告警器 |

通知时传数据有两种风格：**推模型** `update(data)`——发布者把数据塞给观察者，简单但可能塞了人家不需要的；**拉模型** `update(subject)`——只通知"我变了"，观察者自己调 getter 取需要的，灵活但耦合回具体接口。小数据用推，大数据/多字段用拉。

再辨析一个名词：经典观察者里**订阅者直接认识发布者**；严格的"发布-订阅"中间还有事件总线/代理按主题转发，双方互不认识。面试说"观察者也叫发布订阅"不算错，但能补一句这层区别会加分。第 22 节的事件总线就是后者的形态。

## 19. 经典观察者实现

裸指针版教科书实现，完整可运行：

```cpp
// observer.cpp —— g++ -std=c++17 -Wall -Wextra observer.cpp -o obs && ./obs
#include <algorithm>
#include <cstdio>
#include <string>
#include <vector>

class Observer {                       // 订阅者接口：只有一个更新方法
public:
    virtual ~Observer() = default;
    virtual void update(int value) = 0;
};

class Subject {                        // 发布者：列表 + 增删 + 通知
public:
    void attach(Observer* o) { obs_.push_back(o); }
    void detach(Observer* o) {         // erase-remove 惯用法，两步缺一不可
        obs_.erase(std::remove(obs_.begin(), obs_.end(), o), obs_.end());
    }
    void set_state(int v) {
        state_ = v;
        notify();                      // 状态一变就通知
    }
private:
    void notify() {
        for (auto* o : obs_)           // 遍历列表，逐个调更新接口
            o->update(state_);
    }
    std::vector<Observer*> obs_;
    int state_ = 0;
};

class Panel : public Observer {        // 具体观察者：收到就打印
public:
    explicit Panel(std::string name) : name_(std::move(name)) {}
    void update(int value) override {
        std::printf("%s 收到 %d\n", name_.c_str(), value);
    }
private:
    std::string name_;
};

int main() {
    Subject s;
    Panel a("面板A"), b("面板B");
    s.attach(&a);
    s.attach(&b);
    s.set_state(10);                   // 两个都收到
    s.detach(&a);
    s.set_state(20);                   // 只剩 B 收到
}
```

预期输出：

```text
面板A 收到 10
面板B 收到 10
面板B 收到 20
```

结构很简单，但这份代码埋着三颗雷，正是面试的区分度所在：观察者析构前忘了 detach 会怎样？通知进行到一半有人 detach 会怎样？观察者回调里又调 set_state 会怎样？下一节逐个拆。

## 20. 观察者的生死线：悬空与重入

**雷一：悬空观察者**。`Subject` 存的是裸指针，观察者对象先死、列表里的指针就悬空，下次 notify 直接 UB。靠"析构前记得 detach"的纪律不可靠——异常路径、提前 return 都可能漏。根治思路：**让列表自己知道观察者死没死**，用 `weak_ptr`：

```cpp
#include <memory>
#include <vector>

class SafeSubject {
public:
    // 观察者必须用 shared_ptr 管理（make_shared 创建）
    void attach(std::shared_ptr<Observer> o) { obs_.push_back(o); }
    void notify(int v) {
        for (auto it = obs_.begin(); it != obs_.end(); ) {
            if (auto sp = it->lock()) {    // 提升成功 = 还活着
                sp->update(v);
                ++it;
            } else {
                it = obs_.erase(it);       // 已死，顺手清理
            }
        }
    }
private:
    std::vector<std::weak_ptr<Observer>> obs_;  // 弱引用：不延长观察者寿命
};
```

`weak_ptr` 不拥有对象，`lock()` 失败说明对象已析构——悬空问题从"纪律"变成"机制"。代价：观察者必须交给 `shared_ptr` 管理，栈对象不行。

**雷二：通知期间增删订阅（重入）**。`notify()` 正在用迭代器遍历 vector，某个观察者的 update 里调了 `detach`（erase 挪动元素）或 `attach`（扩容搬家），迭代器当场失效，UB。最省心的解法是**快照遍历**：

```cpp
void notify(int v) {
    auto snapshot = obs_;              // 先拷贝一份 weak_ptr 列表（拷贝很便宜）
    for (auto& w : snapshot)           // 遍历快照，原列表随便增删
        if (auto sp = w.lock())
            sp->update(v);
}
```

快照保证遍历安全；配合 `lock()`，即使回调里把别的观察者 delete 了也只是跳过。工程上还有"标记删除、通知完再清扫"的延迟移除方案，Qt 信号槽内部就是类似思路。

**雷三：递归通知风暴**。update 里再调 `set_state` → 又 notify → 又 update……无限递归。加一个 `notifying_` 标志，通知期间的新事件排队或丢弃。另外两条纪律一并记住：**通知顺序标准不保证**（别依赖先后）；**某个观察者抛异常会中断后续通知**（要么逐个 try-catch，要么在接口文档里写明 update 不许抛）。

## 21. 现代观察者：回调与 RAII 订阅凭据

每个观察者都继承一个接口类太重了。现代 C++ 用 `std::function` 直接收回调，再用 RAII 解决"忘记退订"——**订阅成功返回一个凭据对象，凭据析构自动退订**，把第 20 节的纪律问题彻底机制化：

```cpp
#include <functional>
#include <map>
#include <memory>
#include <string>
#include <unordered_map>
#include <utility>                     // std::exchange

class Bus;                             // 前置声明

class Connection {                     // RAII 订阅凭据：析构即退订
public:
    Connection() = default;
    Connection(std::weak_ptr<Bus> bus, std::string topic, int id)
        : bus_(std::move(bus)), topic_(std::move(topic)), id_(id) {}
    ~Connection();                     // 定义放在 Bus 之后（要调它的成员）
    Connection(const Connection&) = delete;             // 凭据独占，禁拷贝
    Connection& operator=(const Connection&) = delete;
    Connection(Connection&& o) noexcept
        : bus_(std::move(o.bus_)), topic_(std::move(o.topic_)),
          id_(std::exchange(o.id_, -1)) {}
    void reset();                      // 也可手动提前退订
private:
    std::weak_ptr<Bus> bus_;           // 弱引用总线：总线先死也不悬空
    std::string topic_;
    int id_ = -1;                      // -1 表示空凭据
};

class Bus : public std::enable_shared_from_this<Bus> {
public:
    using Callback = std::function<void(const std::string&)>;
    Connection subscribe(const std::string& topic, Callback cb);
    void publish(const std::string& topic, const std::string& msg) {
        auto it = subs_.find(topic);
        if (it == subs_.end()) return;
        auto snapshot = it->second;    // 快照遍历：回调里增删订阅也安全
        for (auto& [id, cb] : snapshot) cb(msg);
    }
    void unsubscribe(const std::string& topic, int id) {
        auto it = subs_.find(topic);
        if (it != subs_.end()) it->second.erase(id);
    }
private:
    int next_id_ = 0;
    std::unordered_map<std::string, std::map<int, Callback>> subs_;
};

Connection Bus::subscribe(const std::string& topic, Callback cb) {
    int id = next_id_++;
    subs_[topic].emplace(id, std::move(cb));
    return Connection(weak_from_this(), topic, id);   // 发凭据
}
void Connection::reset() {
    if (id_ < 0) return;
    if (auto bus = bus_.lock())        // 总线还活着才需要退订
        bus->unsubscribe(topic_, id_);
    id_ = -1;
}
Connection::~Connection() { reset(); }
```

设计要点串一遍：总线用 `shared_ptr` 管理，凭据持 `weak_ptr`——**总线先死，凭据析构时 lock 失败，安静跳过**；凭据 move-only，退订动作恰好执行一次；`publish` 快照遍历防重入。这就是 RAII 与观察者的合流：**订阅是一种资源，获取即订阅、释放即退订**。Boost.Signals2 的 connection、Qt 信号槽随 QObject 析构自动断连，都是同一思想的工业实现。

## 22. 实验三：自动退订的事件总线

把第 21 节的代码存为 `bus.cpp`，接上这个 main 就是完整实验：

```cpp
// bus.cpp 末尾追加 —— g++ -std=c++17 -Wall -Wextra bus.cpp -o bus && ./bus
#include <cstdio>

int main() {
    auto bus = std::make_shared<Bus>();          // 总线交给 shared_ptr

    auto forever = bus->subscribe("temp", [](const std::string& m) {
        std::printf("常驻观察者收到: %s\n", m.c_str());
    });

    {   // 临时观察者：只在这个作用域里订阅
        auto temp = bus->subscribe("temp", [](const std::string& m) {
            std::printf("临时观察者收到: %s\n", m.c_str());
        });
        bus->publish("temp", "25C");             // 两个都在，都收到
    }   // temp 凭据析构 → 自动退订，没有任何手动 detach

    bus->publish("temp", "30C");                 // 只剩常驻观察者
}
```

预期输出：

```text
常驻观察者收到: 25C
临时观察者收到: 25C
常驻观察者收到: 30C
```

第三行没有"临时观察者"，证明退订确实发生在作用域结束的瞬间。可以再加两个验证：把 `forever` 也放进内层作用域，最后一次 publish 应无任何输出；在回调里再 subscribe 同主题，快照机制保证不崩。对比第 19 节的裸指针版——同样的功能，这一版把"悬空"和"忘退订"两类事故都从语法层面堵死了，这就是现代 C++ 的答题姿态。

## 23. 组合实战：四个模式在项目里怎么配合

真实项目里模式从不单独出现。一个典型的后端/嵌入式服务骨架：

```text
┌────────────────────────────────────────────────┐
│ Config（Meyers 单例）：全局配置，启动时加载一次      │
└──────────────┬─────────────────────────────────┘
               │ 读取"启用哪些插件"
┌──────────────▼─────────────────────────────────┐
│ CodecRegistry（单例 + 注册表工厂）                 │
│   create("json") → unique_ptr<Codec>（RAII 管寿命）│
└──────────────┬─────────────────────────────────┘
               │ 处理完数据要通知下游
┌──────────────▼─────────────────────────────────┐
│ EventBus（观察者）：publish("data_ready", ...)    │
│   各模块持 Connection 凭据，模块析构自动退订        │
└────────────────────────────────────────────────┘
```

对照你熟悉的真实代码：muduo 网络库的 EventLoop 回调注册是观察者思想；Qt 信号槽是带自动断连的观察者；Linux 内核 `file_operations`/`net_device_ops` 函数指针表是 C 版工厂 + 策略；嵌入式 HAL 层"按设备树字符串创建驱动实例"就是注册表工厂；连接池的"借出/归还"用 RAII 凭据包一层，和第 21 节的订阅凭据同构。

最后给三条工程价值观，也是面试收尾的漂亮话：

1. **模式是词汇不是指标**：说"这里用注册表工厂"是为了让同事秒懂结构，不是为了让代码显得高级。两个 if-else 能解决的事别上抽象工厂。
2. **先原则后模式**：发现"加功能要改老代码"再引入工厂，发现"轮询浪费"再引入观察者——模式是对坏味道的回应，不是预先搭的脚手架。
3. **C++ 的模式答案永远带 RAII**：工厂返回智能指针、订阅返回凭据、锁用 guard——把生命周期交给析构函数，是 C++ 区别于其他语言模式实现的核心竞争力。

## 24. 踩坑清单

1. 懒汉裸指针单例多线程下构造多次、泄漏对象——直接写 Meyers（第 7 节）。
2. `instance()` 返回值为值：每次调用拷贝一份，单例失效；必须返回引用（第 10 节）。
3. 只 delete 拷贝不 delete 移动：`std::move` 能把单例内脏搬走，四个特殊成员全删（第 10 节）。
4. 构造函数里递归调 `instance()`：未定义行为，死锁或 abort（第 10 节）。
5. 以为单例线程安全 = 成员函数线程安全：初始化安全不代表并发访问安全，该加锁加锁（第 6 节）。
6. 跨编译单元全局对象互相依赖：SIOF，用 construct-on-first-use 化解（第 11 节）。
7. 单例进静态库再被两个 so 链接：进程里出现两个"单例"，放进唯一动态库并导出符号（第 11 节）。
8. 自注册插件编译单元被链接器死-strip：注册代码没执行，`--whole-archive` 保住（第 11、17 节）。
9. 单例 A 析构里调用已析构的单例 B：死引用 UB；析构期互不引用或钉死构造顺序（第 10 节）。
10. 对同一 `once_flag` 递归 `call_once`：死锁；callable 抛异常会重试，初始化逻辑要可重入（第 10 节）。
11. 多态基类不写虚析构 + 裸 `new` 派生类赋给基类指针再 delete：UB；基类虚析构 + 工厂返回 `unique_ptr`（第 14 节）。
12. 简单工厂 switch 越写越长：每加产品改一遍工厂，注册表查表替代（第 14 节）。
13. 观察者析构忘 detach：悬空指针，下次通知 UB；weak_ptr 或 RAII 凭据机制化解决（第 20、21 节）。
14. notify 遍历中 attach/detach：迭代器失效 UB；快照遍历或延迟清扫（第 20 节）。
15. 观察者回调抛异常中断后续通知、回调里再触发通知造成递归风暴：逐个 catch + notifying 标志（第 20 节）。
16. RAII 包装器可拷贝：两个对象析构时双重释放；禁拷贝、可移动、源置空（第 4 节）。
17. 析构函数抛异常：栈展开途中直接 terminate；析构里的失败只能记日志（第 3 节）。
18. 两阶段初始化（构造 + open/close）：对象存在但资源未就绪的僵尸状态，构造失败就抛异常（第 5 节）。

## 25. 面试真题

**1. 手写一个线程安全的单例。**
① 用 Meyers 单例：`static Config& instance() { static Config inst; return inst; }`，C++11 标准保证局部 static 首次调用时线程安全地恰好构造一次。② 构造函数私有，拷贝构造、拷贝赋值、移动构造、移动赋值四个全部 delete，防止复制或被 move 出第二个实例。③ 返回引用而非值或裸指针，析构由静态存储期自动管理；若被追问 C++11 之前怎么办，再谈 atomic 版 DCL。

**2. 懒汉式单例为什么线程不安全？**
① "检查指针为空 → new → 赋值"是三步非原子操作，两个线程可同时通过空检查，各构造一个实例。② 后果是构造多次、泄漏对象、不同线程拿到不同"单例"，属于数据竞争 UB。③ 修复手段历史上是加锁或 DCL，C++11 起直接用 magic static，语言层面消灭竞争窗口。

**3. C++11 之前双重检查锁为什么是错的？**
① `inst = new T` 展开为分配内存、构造对象、写指针三步，构造与写指针可能被编译器/CPU 重排。② 另一线程第一次检查看到非空指针时对象可能尚未构造，使用即 UB；C++03 无内存模型，volatile 也救不了。③ C++11 用 `atomic` 的 release 存储/acquire 加载才能写对，但 magic static 更简单，DCL 只剩历史意义。

**4. magic static 底层怎么实现的？**
① 编译器为局部 static 配一个守卫变量，快路径原子读守卫，已初始化就直接返回，开销约一次 load。② 慢路径走 `__cxa_guard_acquire/release`（Itanium ABI），抢不到初始化权的线程阻塞等待，构造抛异常则守卫复位下次重试。③ 递归进入同一初始化会被检测并 abort；单线程嵌入式可用 `-fno-threadsafe-statics` 关掉守卫省体积。

**5. 单例的线程安全包括成员函数吗？**
① 不包括，magic static 只保证"初始化恰好一次"，不保证后续并发调用的安全。② 多线程读写单例内部状态仍需成员里自己加 mutex 或用 atomic。③ 答题时主动区分"初始化线程安全"与"访问线程安全"，是这道题的得分点。

**6. 饿汉式和懒汉式怎么选？什么是 SIOF？**
① 饿汉在 main 前构造，天然无初始化竞争，但无法延迟、无法传参，且跨编译单元的全局构造顺序标准不保证。② 一个全局对象的构造依赖另一个还没构造的全局对象就是 SIOF，UB 且无诊断。③ Meyers 单例把构造推迟到首次调用，调用顺序即构造顺序，同时拿下懒加载与顺序确定性，是现代默认答案。

**7. 单例在动态库场景为什么会变成两个？**
① 单例代码在静态库里，被两个 so 分别链接时各得一份目标文件副本，函数局部 static 也各有一份。② 进程同时加载两个 so 就出现两个独立"单例"，状态互不可见。③ 修法是把单例放进唯一的动态库供各方动态链接，配合默认可见性导出符号让链接器去重；Windows 用 dllexport/dllimport。

**8. 简单工厂、工厂方法、抽象工厂的区别？**
① 简单工厂是一个函数按参数 switch/查表选产品，加产品要改工厂（注册表版可免），违反开闭。② 工厂方法把创建做成虚函数，加产品等于加创建者子类，适合框架留扩展点，本质是模板方法的特例。③ 抽象工厂提供一族创建函数保证产品配套，加"族"容易加"种类"难——两个扩展轴正交，没有全能工厂。

**9. 工厂为什么返回 unique_ptr？基类为什么要虚析构？**
① `unique_ptr` 把所有权随返回值移交调用方，中途抛异常也自动释放，是 RAII 在工厂里的落地。② 通过基类指针 delete 派生对象而基类析构非虚是 UB，所以多态产品基类必须虚析构。③ 高频追问：`shared_ptr<Base> p = make_shared<Derived>()` 即使基类无虚析构也能正确销毁（构造时类型擦除记住了 Derived 的删除器），而 `unique_ptr<Base>` 的默认删除器按 Base* 执行 delete，仍依赖虚析构——别指望智能指针替你补上虚析构。

**10. 工厂方法和模板方法什么关系？**
① 模板方法在基类定算法骨架、把若干步骤留成虚函数钩子；工厂方法就是"钩子恰好用来创建对象"的特殊形态。② 创建者的主业是业务逻辑，创建只是其中可替换的一步，子类重写创建即改变业务所用产品。③ 工厂方法也常作为大型模板方法中的一个步骤出现，两者是包含与特化的关系而非并列。

**11. 观察者模式里观察者先析构了怎么办？**
① 裸指针列表会悬空，下次通知 UB，靠"析构前记得 detach"的纪律不可靠。② 机制化解法一：列表存 `weak_ptr`，通知前 `lock()`，失败说明已死，跳过并清理。③ 解法二：订阅返回 RAII 凭据，凭据析构自动退订，把退订绑定到观察者生命周期，Boost.Signals2/Qt 都是此思路。

**12. 通知过程中有观察者退订或新订阅会发生什么？**
① 正在遍历的 vector 被 erase/扩容，迭代器失效，UB。② 通用解法是快照遍历：先拷贝一份订阅列表（weak_ptr 拷贝很便宜）再通知，原列表随便改；或标记删除、通知结束统一清扫。③ 还要防递归通知风暴（notifying 标志）并明确通知顺序不保证、回调抛异常会中断后续通知。

**13. 什么是 RAII？为什么它异常安全？**
① 构造获取资源、析构释放资源，资源寿命绑定对象寿命，又叫作用域绑定资源管理。② 异常传播时栈展开保证途经作用域的已构造局部对象逆序析构，所以任何退出路径（正常、return、异常）资源都释放。③ 配套规则：构造失败抛异常且已构造成员自动逆序清理、析构绝不抛异常、独占资源禁拷贝可移动。

**14. RAII 能管理一切资源吗？析构函数能抛异常吗？**
① 不能，RAII 只适合"使用前须获取、用完须归还"的资源；CPU 时间、带宽、缓存容量、栈内存无法在构造时获取，得靠调度限流等手段。② 析构不能抛：C++11 起析构默认 noexcept，栈展开途中再抛直接 terminate。③ 析构里可能失败的操作（close 出错等）只能记录日志吞掉，这是写 RAII 类的铁律。

## 26. 参考资料

本章知识点覆盖对照了以下公开资料，正文、示例代码与面试答案均为用自己的话重写的原创内容，未整段复制任何来源：

1. cppreference.cn《RAII》：https://cppreference.cn/w/cpp/language/raii （定义、SBRM、逆序释放、构造失败清理、适用边界）
2. bigcpp.com《Singleton Pattern》：https://www.bigcpp.com/reference/idioms/singleton （Meyers、四删、SIOF、死引用与凤凰单例、DCL 重排、monostate、动态库复制、死-strip、依赖注入）
3. Refactoring Guru 中文《工厂方法模式》：https://refactoringguru.cn/design-patterns/factory-method （四角色、创建者主业、对象池复用、适用场景、优缺点、与模板方法/抽象工厂关系）
4. Refactoring Guru 中文《观察者模式》：https://refactoringguru.cn/design-patterns/observer （订阅机制、推/拉模型、事件管理器组合变体、通知顺序、与中介者辨析）
5. 牛客网《C++ 设计模式面试题》：https://m.nowcoder.com/discuss/853381676938850304 （单例四写法、工厂三级、观察者/策略/SOLID 高频题单，仅作考点覆盖对照）

## 27. 上一节 | 下一节

- 上一节：[7.3 SQL 优化](../../07-database/03-sql-optimization/README.md)
- 下一节：8.2 高并发系统（限流、降级、幂等、一致性哈希）（待写）

> 作者：青松与桑叶。如果这一章帮你把"背模式"变成了"懂模式"，欢迎给仓库点个 Star，也欢迎提 Issue 告诉我你还想看哪个模式的手撕版本。
