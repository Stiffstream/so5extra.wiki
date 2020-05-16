# Purpose

The purpose of `asio_one_thread` dispatcher is to provide a possibility to handle IO-events from Asio and SO-events from SObjectizer on the context of the Asio's `io_context`. It means that SObjectizer-agents can perform IO-operations during ordinary processing of SObjectizer-messages. For example:

```cpp
class request_sender : public so_5::agent_t
{
    asio::io_context & io_ctx_;
public:
    request_sender(context_t ctx, asio::io_context & io_svc)
        : so_5::agent_t(std::move(ctx)), io_ctx_(io_svc)
    {...}
    
    ...
private:
    void on_perform_request(mhood_t<perform_request> req)
    {
        using asio::ip::tcp;
        tcp::socket s(io_ctx_);
        tcp::resolver resolver(io_ctx_);
        asio::connect(s, resolver.resolve(req->host(), req->port()));
        
        asio::write(s, asio::buffer(req->payload()));
        
        std::array<char, 1024> reply_buf;
        const auto n = asio::read(s, asio::buffer(reply_buf));
        so_5::send<request_result>(req->reply_to(), reply_buf.data(), n);
    }
};
```

# Working Principle

An instance of `asio_one_thread` dispatcher starts one worker thread and calls `asio::io_context::run()` on it. Then the dispatcher dispatches event handlers of all agents bound to the dispatcher via `asio::post()`. It means that Asio's `io_context` handles the agent's events just like any other Asio's events (like results of async IO-operations).

The `asio_one_thread` closes and joins this worker thread when the dispatcher is no more used (as well as result of SObjectizer Environment's shutdown).

# How To Use

A header file `so_5_extra/disp/asio_one_thread/pub.hpp` must be included. The main SObjectizer's header file `so_5/pub.hpp` can also be necessary:

```cpp
// Definition of asio_one_thread dispatcher.
#include <so_5_extra/disp/asio_one_thread/pub.hpp>

// Main SObjectizer header.
#include <so_5/pub.hpp>
```

Then `disp_params_t` instance must be prepared. For example:

```cpp
namespace asio_disp = so_5::extra::disp::asio_one_thread;
asio_disp::disp_params_t params;
// Dispatcher must use its own io_context object.
params.use_own_io_context();
```

Then an instance of dispatcher must be created:

```cpp
auto disp = asio_disp::make_dispatcher(
    // SObjectizer Environment to work in.
    env,
    // Name for data source.
    "my_asio_disp",
    // Parameters for new dispatcher.
    std::move(params) );
```

Then binders for agents can be obtained via `dispatcher_handle_t::binder()` method:

```cpp
env.introduce_coop([&](so_5::coop_t & coop) {
    // Create agent and add it to the dispatcher.
    coop.make_agent_with_binder<request_sender>(
         disp.binder(),
         disp.io_context());
});
```

## There Is No Need To Specify A Strand Object

Unlike `asio_thread_pool` dispatcher there is no need to specify a strand object for agents bound to `asio_one_thread` dispatcher. It's because those agents will be invoked on the context of just one worker thread.

## Own Or External Asio's io_context

`asio_one_thread` can use its own copy of Asio's `io_context`. This must be specified by `disp_params_t::use_own_io_context` method:

```cpp

so_5::extra::disp::asio_one_thread::disp_params_t params;
params.use_own_io_context(); // New instance of io_context will be created dynamically here.
```

This `io_context` instance will be destroyed with the instance of `asio_one_thread` dispatcher.

But `asio_one_thread` can also use an `io_context` created by someone else. For example:

```cpp
int main()
{
    // An io_context which will live to the end of the whole application.
    asio::io_context io_svc;
    ...
    // Start of SObjectizer Environment.
    so_5::launch([&](so_5::environment_t & env) {
        // Create an asio_thread_pool dispatcher.
        so_5::extra::disp::asio_one_thread::disp_params params;
        params.use_external_io_context(io_svc);
        auto disp = so_5::extra::disp::asio_one_thread::make_dispatcher(
            env, "my_asio_disp", std::move(params));
        ...
    });
    ...
}
```

In such case `asio_one_thread` won't control lifetime of `io_context` instance. But `asio_one_thread` will call `io_context::run()` and `io_context::stop()` methods.

# Custom Traits

`asio_one_thread` is implemented by template-classes which behaviour is contrilled by specific traits. By default `default_traits_t` is used as traits type. It means that a call:

```cpp
auto disp = so_5::extra::disp::asio_one_thread::make_dispatcher(...);
```

is equivalent to that call:

```cpp
auto disp = so_5::extra::disp::asio_one_thread::make_dispatcher<
        so_5::extra::disp::asio_one_thread::default_traits_t>(...);
```

A user can specify its own traits type:

```cpp
struct my_traits {
    ... // Some stuff
};
...
auto disp = so_5::extra::disp::asio_one_thread::make_dispatcher<my_traits>(...);
```

## Requirements For Custom Traits Type

A custom traits type must be a type which defines the following internals types:

* `thread_type`. A type of thread class which must be used by `asio_one_thread` dispatcher for creation of worker thread.

For example:

```cpp
struct my_traits {
    using thread_type = my_custom_type;
};
```

## Custom Thread Type

`std::thread` is used as a class for working with threads by default. But a user can specify its own custom thread type via name `thread_type` in a custom traits type.

A custom thread type must be a class which looks like:

```cpp
class custom_thread_type {
public :
    // Must provide this constructor.
    // F -- is a type of functional object which can be converted
    // into std::function<void()>.
    template<typename F>
    custom_thread_type(F && f) {...}

    // Destructor must join thread if it is not joined yet.
    ~custom_thread_type() noexcept {...}

    // The same semantic like std::thread::join.
    void join() noexcept {...}
};
```

This class doesn't need to be DefaultConstructible, CopyConstructible, MoveConstructible, Copyable or Moveable.

Sometimes the constructor of custom thread type requires some additional arguments. For example:

```cpp
class my_pthread_wrapper {
   pthread_t thread_;
   std::string instance_name_;
   ...

public:
   template<typename F>
   my_pthread_wrapper(
         F && f,
         int priority,
         std::string instance_name,
         std::size_t stack_size)
      : instance_name_{std::move(instance_name)}
   {
      pthread_attr_t attr;
      pthread_attr_init(&attr);
      // Setting up 'priority' and `stack_size` to attr.
      ...

      // Launching a new thread.
      int rc = pthread_create(&thread_, &attr, ...);
      ...
   }
   ...
};

struct my_pthread_traits {
   using thread_type = my_pthread_wrapper;
};
```

Then those additional parameters should be passed to the `make_dispatcher` function:

```cpp
using namespace so_5::extra::disp::asio_one_thread;
auto disp = make_dispatcher<my_pthread_traits>(
   env,
   "my-asio-disp",
   disp_params{}.use_own_io_context(),
   // Those parameters will be passed as additional arguments
   // to the my_pthread_wrapper's constructors.
   2, "my-pthread", 8192);
```

