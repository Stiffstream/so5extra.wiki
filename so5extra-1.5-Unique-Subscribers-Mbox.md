# The Problem


# The Solution


## Usage Example


## Unique-Subscribers Mbox Working Principle

## Unique-Subscribers Mbox and Delivery Filters

The delivery filters are not supported for unique-subscribers mboxes. It's because the current version of SObjectizer doesn't support delivery filters for MPSC mboxes, and unique-subscribers mbox is a kind of MPSC mbox.

An attempt to set a delivery filter for a unique-subscribers mbox will lead to an exception.

# make_mbox Template Function

`make_mbox` function that is used for creation of unique-subscribers mbox instance is a template function with the following signature:
 
```cpp
template< typename Lock_Type = std::mutex >
mbox_t
make_mbox( environment_t & env );
```
 
It has a single template parameter: `Lock_Type`. This parameter specifies a type of lock object to protect mbox's internals in a multithreaded application. By default, this type is `std::mutex`. But it can be changed to something that more appropriate for the user's environment.
 
For example, a custom implementation of spinlock can be used as `Lock_Type`. Or it can `so_5::null_mutex_t` for single-threaded environments.
