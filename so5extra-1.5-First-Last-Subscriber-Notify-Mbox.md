# The Problem

# The Solution


## Usage Example

Very simple usage of unique-subscribers mbox can look like this:

```cpp
#include <so_5_extra/mboxes/first_last_subscriber_notification.hpp>

#include <so_5/all.hpp>

```

## First-Last-Subscriber-Notification Mbox is Bound to a Single Message Type

## First-Last-Subscriber-Notification Mbox as MPMC or MPSC mbox

## First-Last-Subscriber-Notification Mbox and Delivery Filters

Delivery filters are supported, even if first-last-subscriber-notification mbox is used as MPSC mbox.

Please note, that `so_5::agent_t::so_set_delivery_filter_for_mutable_msg` has to be used for filtering mutable messages.

# make_mbox Template Function

`make_mbox` function that is used for creation of first-last-subscriber-notification mbox instance is a template function with the following signature:

```cpp
template< typename Msg_Type, typename Lock_Type = std::mutex >
mbox_t
make_mbox(
   environment_t & env,
   const so_5::mbox_t & notification_mbox,
   so_5::mbox_type_t mbox_type );
```

Template parameter `Msg_Type` specifies a message type to be used with the created mbox. Please note that if a first-last-subscriber-notification mbox is being created for mutable message then `so_5::mutable_msg` should be used, for example:

```cpp
using namespace so_5::extra::mboxes::first_last_subscriber_notification;

auto my_mpsc_mbox = make_mbox< so_5::mutable_msg<my_msg> >(...);
```

Template parameter `Lock_Type` specifies a type of lock object to protect mbox's internals in a multithreaded application. By default, this type is `std::mutex`. But it can be changed to something that more appropriate for the user's environment.

For example, a custom implementation of spinlock can be used as `Lock_Type`. Or it can `so_5::null_mutex_t` for single-threaded environments.
