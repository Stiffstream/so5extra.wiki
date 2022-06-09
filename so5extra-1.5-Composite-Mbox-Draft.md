# The Problem

Suppose we have an agent-producer that sends messages of different types (e.g. M1 and M2) to a single mbox. And we want to implement different strategies for delivering those messages to actual handlers. For example, we want to have a round_robin mbox for M1 messages, and retained_msg for M2 messages.

The problem is that instances of round_robin and retained_msg mboxes will be separate mboxes, but our producer sends all messages to just one mbox.

So we need some kind of facade mbox that will hide our round_robin and retained_msg mboxes under the hood.

# The Solution

A new mbox added in v1.5.2 provides a solution to that problem in the form of composite-mbox. That mbox can be seen as a dictionary of several independent mboxes with message type as a key.

For example, we can have an instance of round_robin mbox and set that mbox as the destination for messages of type M1. And we can also have an instance of retained_msg mbox that is used as the destination for messages of type M2.

![](img/composite-mbox-simple.png)

When a message of type M1 is being sent to a composite-mbox it will seek for a destination for M1 type and will find a round_robin mbox instance, so the message will be redirected to that mbox. The same for messages of type M2: an instance of retained_msg mbox will be found and the message will be redirected to it.

Composite-mbox works as a simple conductor: it doesn't hold subscribers and/or delivery filters, it only holds reference to actual mboxes and delegates all actions to the appropriate destinations.

## Usage Example

Very simple usage of composite-mbox mbox can look like this:

```cpp
#include <so_5_extra/mboxes/composite.hpp>

#include <so_5/all.hpp>

namespace composite_ns = so_5::extra::mboxes::composite;

//
// Data producer part.
//

// Message to be used for data spreading.
struct msg_data final : public so_5::message_t {...};
// Message to be used for reporting statistics.
struct msg_generation_stats final : public so_5::message_t {...};
// Signals to be used for updating status.
struct msg_generation_started final : public so_5::message_t {...};
struct msg_generation_finished final : public so_5::message_t {...};

// Agent that produces the data.
class data_producer final : public so_5::agent_t
{
  // Signal for data generation.
  struct msg_generate final : public so_5::signal_t {};

  // Mbox for data spreading.
  const so_5::mbox_t distribution_mbox_;

  // Timer for data generation.
  so_5::timer_id_t generation_timer_;

public:
  data_producer(context_t & ctx, so_5::mbox_t distribution_mbox)
    : so_5::agent_t{std::move(ctx)}
    , distribution_mbox_{std::move(distribution_mbox)}
  {}

  ...
  void so_evt_start() override
  {
    generation_timer_ = so_5::send_periodic<msg_generate>(*this);
    ...
  }

private:
  ...
  void evt_generate(mhood_t<msg_generate>)
  {
    // Generate the next portion of data and related messages.
    // NOTE: all messages are sent to the same mbox.
    so_5::send<msg_generation_started>(distribution_mbox_);
    ...
    so_5::send<msg_data>(distribution_mbox_, ...);
    so_5::send<msg_generation_finished>(distribution_mbox_);
    ...
    so_5::send<msg_generation_stats>(distribution_mbox_, ...);
  }
};

//
// Data consumer part
//

// All agents receive messages/signals from their direct mboxes.

class data_consumer final : public so_5::agent_t
{
public:
  ...
  void so_define_agent() override
  {
    so_subscribe_self.event([](mhood_t<msg_data> cmd) { ... });
  }
  ...
};

class statuses_consumer final : public so_5::agent_t
{
public:
  ...
  void so_define_agent() override
  {
    so_subscribe_self()
      .event([](mhood_t<msg_generation_started>) {...})
      .event([](mhood_t<msg_generation_finished>) {...});
  }
};

class stats_consumer final : public so_5::agent_t
{
public:
  ...
  void so_define_agent() override
  {
    so_subscribe_self().event([](mhood_t<msg_generation_stats>) {...});
  }
};

...
// Creation of producer and consumers.
env.introduce_coop([](so_5::coop_t & coop) {
    // Create consumers.
    auto data_consumer_mbox = coop.make_agent<data_consumer>(...)->so_direct_mbox();
    auto statuses_consumer_mbox = coop.make_agent<statuses_consumer>(...)->so_direct_mbox();
    auto stats_consumer_mbox = coop.make_agent<stats_consumer>(...)->so_direct_mbox();

    // Mbox to be used for data distribution.
    auto distribution_mbox =
      // Use MPMC mbox because all messages are sent as immutable.
      composite_ns::multi_consumer_builder(composite_ns::throw_if_not_found())
        // Destinations.
        .add<msg_data>(data_consumer_mbox)
        .add<msg_generation_started>(statuses_consumer_mbox)
        .add<msg_generation_finished>(statuses_consumer_mbox)
        .add<msg_generation_stats>(stats_consumer_mbox)
        // Build the mbox.
        make(coop.environment());

    // Data generator can be created now.
    coop.make_agent<data_producer>(distribution_mbox);
  });
```

## Every Destination is Bound to a Distinct Message Type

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

