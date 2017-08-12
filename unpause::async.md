### Task
```
template<class R, class... Args>
struct task : public detail::task_container
```
Container that holds a task that can be executed asynchronously.  It is possible for tasks to return values,
but for practical purposes generally you would use `task::after` to retrieve the result.

```
template<class R, class... Args>
inline task<R,Args...> make_task(R&& r, Args&&... args)
```
Construct and return a task based on a lambda or other function type. For example:

```
int val = 10;
auto t = make_task([](int& val) { std::cout << "val is " << val << std::endl; }, val);
t();
```
Result:
```
val is 10
```

`std::function<void(R)> after;`

Is run after execution of the task and takes the result of the task as the parameter.  For example:

```
int val = 10;
auto t = make_task([](int& val) { return val * 2; }, val);
t.after = [](int val) { std::cout << "val is " << val << std::endl; };
t();
```

Result:
```
val is 20.
```
