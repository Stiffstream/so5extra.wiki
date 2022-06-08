# The Problem


# The Solution

A new mbox added in v1.5.2 provides a solution to that problem in form of composite-mbox:


## Usage Example

Very simple usage of composite-mbox mbox can look like this:

```cpp
#include <so_5_extra/mboxes/first_last_subscriber_notification.hpp>

#include <so_5/all.hpp>

namespace notifications_ns = so_5::extra::mboxes::first_last_subscriber_notification;

//
// Data producer part.
//

// Message to be used for data spreading.
struct msg_data final : public so_5::message_t {...};

// Agent that produces the data.
class data_producer final : public so_5::agent_t
{
  // State in that the agent waits the first consumer.
  state_t st_wait_consumers{this};
  // State in that the agent produces data.
  state_t st_consumers_connected{this};

  // Mbox for data spreading. Will be created in the constructor.
  const so_5::mbox_t data_mbox_;

public:
  data_producer(context_t & ctx)
    : so_5::agent_t{std::move(ctx)}
    , data_mbox_{ // A new mbox has to be created.
        // New mbox will be used for msg_data messages...
        notifications_ns::make_mbox<msg_data>(
          so_environment(),
          // Agent's direct mbox for notifications.
          so_direct_mbox(),
          // This is MPMC mbox.
          so_5::mbox_type_t::multi_producer_multi_consumer )
      }
  {}

  // Access to data mbox.
  [[nodiscard]]
  const so_5::mbox_t &
  data_mbox() const noexcept { return data_mbox_; }

  void so_define_agent() override
  {
    st_wait_consumers
      .event([this](mhood_t<notifications_ns::msg_first_subscriber>) {
          st_consumers_connected.activate();
        });

    st_consumers_connected
      .on_enter([]{ ... /* turn data acquisition on */ })
      .on_exit([]{ ... /* turn data acquisition off */ })
      .event([this](mhood_t<notifications_ns::msg_last_subscriber>) {
          st_no_consumers.activate();
        });
  }
  ...

private:
  ...
  void on_data_ready()
  {
    // Sending a new portion of data.
    so_5::send<msg_data>(data_mbox_, ...);
  }
};

//
// Data consumer part
//

class data_consumer final : public so_5::agent_t
{
  const so_5::mbox_t data_mbox_;

public:
  data_consumer(context_t ctx, so_5::mbox_t data_mbox)
    : so_5::agent_t{std::move(ctx)}
    , data_mbox_{std::move(data_mbox)}
  {}

  void so_define_agent() override
  {
    // It's necessary to subscribe only.
    so_subscribe(data_mbox_).event([](mhood_t<msg_data> cmd) { ... });
  }
  ...
};
```

## First-Last-Subscriber-Notification Mbox is Bound to a Single Message Type


## Composite Mbox as MPMC or MPSC mbox

An instance of composite mbox can be created as MPMC or MPSC mbox. It's specified by a parameter to `mbox_builder` function.

## Composite Mbox and Delivery Filters

Delivery filters are supported, even if first-last-subscriber-notification mbox is used as MPSC mbox.

Please note, that `so_5::agent_t::so_set_delivery_filter_for_mutable_msg` has to be used for filtering mutable messages.

# multi_consumer_builder, single_consumer_builder, and mbox_builder Functions

There are two main functions for the creation of composite mbox builder:

```c++
// Creates a builder for multi-producer/multi-consumer mbox.
[[nodiscard]] mbox_builder_t
multi_consumer_builder(
   so_5::extra::mboxes::composite::type_not_found_reaction_t type_not_found_reaction);

// Creates a multi-producer/single-consumer mbox.
[[nodiscard]] mbox_builder_t
single_consumer_builder(
   so_5::extra::mboxes::composite::type_not_found_reaction_t type_not_found_reaction);
```

Both are just thin wrappers around `mbox_builder` function that is actually used for creation of a builder. It has the following signature:

```cpp
[[nodiscard]] mbox_builder_t
mbox_builder(
   so_5::mbox_type_t mbox_type,
   so_5::extra::mboxes::composite::type_not_found_reaction_t type_not_found_reaction);
```

