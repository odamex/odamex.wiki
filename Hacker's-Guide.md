# Hacker's Guide

## Getting Started

You'll want to have a look at our [svn](https://odamex.net/wiki/Svn) and [bugs](https://odamex.net/wiki/Bugs) pages. Also, having familiarity with Doom's usage of [fixed-point](https://odamex.net/wiki/Fixed-point) numbers would be handy as well.

## Code structure

### Conventional file prefix

* **am_***: automap related code
* **c_***: console related code
* **cl_***: client only code
* **d_***: game/net code
* **f_***: finale related code
* **g_***: game related code
* **hu_***: hud related code
* **i_***: system/hardware dependant code
* **m_***: ???
* **p_***: game/object related code
* **r_***: render related code
* **s_***: sound related code
* **sv_***: server only code
* **st_***: ??? (mostly hud render related code)
* **v_***: video related code
* **wi_***: intermission related code
* **z_***: memory allocation related code

### Files of interest

* **i_main.cpp**: application entry point

## Style and guidelines

See the [[Coding Standard]].

## Subsystems, APIs, and Interfaces

Odamex is a very large and deep program with around 13 years worth of hacks and additions added to it. It can be very daunting to a new developer, so in this section we will try to document some of the interfaces provided by the source and some of the quirks that need to be accounted for.

### Network

Odamex uses the User Datagram Protocol (UDP) for its communcations, data may or may not be compressed (server dependant), data is always converted to little endian format. 

#### Design practices

Designing network code isn't an easy task, you must take into account bandwidth usage, server load requirements, security and many other things.

Our goal for networking in Odamex is to reduce as much bandwidth and server load usage as possible.. To put it into perspective, if it can be done (ie calculated, executed etc) on the clients machine, then that is the best solution most of the time.

We also want to provide good security against cheating, server attacks and such, so robust code must be written to prevent such things happening, the server (and even the master server) should be the most solid foundation, it should resist anything that is thrown at it (oversized buffers, forged packets etc)

#### Interface

The network interface is rather simple and is composed of multiple Read/Write functions. These functions wrap converting from host to network byte order, building packets, and sending data. They are mainly composed of **MSG_Read*** and **MSG_Write*** The wildcards can be replaced with anything from the following table.

<table>
	<tr>
		<th>
			Function 
		</th>
		<th>
			Description
		</th>
	</tr>
	<tr>
		<th>
			Functions that write data to a buffer
		</th>
		<th>
		</th>
	</tr>
	<tr>
		<td>
			void MSG_WriteMarker(buf_t *, svc_t)
		</td>
		<td>
			Writes a data block identifier (from server messages to client)
		</td>
	</tr>
	<tr>
		<td>
			void MSG_WriteMarker(buf_t *, clc_t)
		</td>
		<td>
			Writes a data block identifier (used for client messages to server)
		</td>
	</tr>
	<tr>
		<td>
			void MSG_WriteBool(buf_t *, bool)
		</td>
		<td>
			Writes a boolean (true/false) value
		</td>
	</tr>
	<tr>
		<td>
			void MSG_WriteByte(buf_t *, int)
		</td>
		<td>
			Writes an 8bit value
		</td>
	</tr>
	<tr>
		<td>
			void MSG_WriteShort(buf_t *, int)
		</td>
		<td>
			Writes a 16bit value
		</td>
	</tr>
	<tr>
		<td>
			void MSG_WriteLong(buf_t *, int)
		</td>
		<td>
			Writes a 32bit value
		</td>
	</tr>
	<tr>
		<td>
			void MSG_WriteFloat(buf_t *, float)
		</td>
		<td>
			Writes a 32bit floating point value
		</td>
	</tr>
	<tr>
		<td>
			void MSG_WriteString(buf_t *, const char *)
		</td>
		<td>
			Writes a null-terminated string
		</td>
	</tr>
	<tr>
		<td>
			void MSG_WriteChunk(buf_t *, const void *, unsigned l)
		</td>
		<td>
			Writes a block of data, last parameter is the length
		</td>
	</tr>
	<tr>
		<th>
			Functions that read data from a received buffer
		</th>
		<th>
		</th>
	</tr>
	<tr>
		<td>
			bool MSG_ReadBool(void)
		</td>
		<td>
			Reads a boolean value
		</td>
	</tr>
	<tr>
		<td>
			int MSG_WriteByte(void)
		</td>
		<td>
			Reads an 8bit value
		</td>
	</tr>
	<tr>
		<td>
			int MSG_ReadShort(void)
		</td>
		<td>
			Reads a 16bit value
		</td>
	</tr>
	<tr>
		<td>
			int MSG_ReadLong(void)
		</td>
		<td>
			Reads a 32bit value
		</td>
	</tr>
	<tr>
		<td>
			float MSG_ReadFloat(void)
		</td>
		<td>
			Reads a 32bit floating point value
		</td>
	</tr>
	<tr>
		<td>
			const char *MSG_ReadString(void)
		</td>
		<td>
			Reads a null-terminated string
		</td>
	</tr>
	<tr>
		<td>
			void *MSG_ReadChunk(size_t &)
		</td>
		<td>
			Reads a block of data, the parameter is the size to read
		</td>
	</tr>
</table>

Miscellaneous network functions and their descriptions are included in the table below.

<table>
	<tr>
		<th>
			Function 
		</th>
		<th>
			Description
		</th>
	</tr>
	<tr>
		<td>
			MSG_BytesLeft(void)
		</td>
		<td>
			Returns the number of bytes left in the received buffer
		</td>
	</tr>
	<tr>
		<td>
			MSG_NextByte(void)
		</td>
		<td>
			Returns the next byte (similar to MSG_ReadByte, only it peeks)
		</td>
	</tr>
	<tr>
		<td>
			SZ_Clear(buf_t *)
		</td>
		<td>
			Clears the data from a buffer
		</td>
	</tr>
</table>

To learn more about Odamex's network message protocol, visit [[Odamex's Protocol]].

### Players

(to be filled)

### Map Objects

#### szp pointers

(to be filled)

## Debugging the client on Linux

There's a problem with breakpoints and SDL under Linux. When a breakpoint pauses execution, the client keeps a lock on the mouse and keyboard (you can no longer do anything). If you kill the client process, you lose the breakpoint info. The current workaround is to use the `-nomouse` commandline parameter.