## How to add a new message

Adding a message involves multiple steps:

- Create a new message type in `server.proto`.
  - After adding the message, you'll likely need to do manual rebuild of the `odaproto` target in your IDE or build system.
- Add a new `svc_` message to the `svc_t` enumeration in **i_net.h** corresponding to that message.
  - This gives the message a unique numeric ID in the protocol.
- Add the new message to the list in `void InitNetMessageFormats()`, located in **i_net.cpp**.
- Add a mapping of the `svc_` enumeration to the equivalent Protocol Buffers class in `void InitMap()`, located in **svc_map.cpp**.
- Create a new function in **svc_message.cpp** that takes input values and serializes them into a protobuf message.
  - Note that this function should be taking as many parameters as possible and reaching into global state as little as possible.  This approach makes the function more flexible, though obviously there are some instances where global usage is unavoidable.
- Create a new function in **cl_parse.cpp** that parses the protobuf message and does the appropriate clientside things.
  - You can't really avoid touching global state at this point, so go nuts with whatever you need to.
- Later in **cl_parse.cpp**, add the appropriate `SV_MSG` entry inside `parseError_e CL_ParseCommand()`.