+++
date = '2026-12-07T00:00:00+05:30'
draft = false
title = 'Networking Components'
tags = ['linux', 'networking']
+++

My knowledge of computer networks improves every time I read more about it, because we tend to have
only an abstract understanding of a few concepts. That's not really bad, because when you read about
a new concept for the first time, an abstract idea is better than having every detail from the
bottom up. Networking is the same. First you say a computer sending bytes from one device to another
is basically a computer network. Then you learn about different protocols. Then you learn about the
networking stacks, OSI and TCP/IP. Then you kind of develop a sense of how each of these layers
works. I think it's better to explain these concepts in a practical way than with pure theory,
because once you get the data flow between devices and how they use protocols, you will develop a
more detailed understanding.

At this point I can say that I have a good understanding of this data flow in a network. I won't go
much into layers here and will just write about the different devices, physical and software, that
come up in these concepts.

**Router**: In plain terms, a router is a device that routes packets based on the IP address. When
you get an Ethernet frame, you look at the destination IP of the packet and then look into your
routing table, where each entry says which path a set of IPs can take. Then you check your neighbour
table for the next hop's MAC address. If you don't have it, you send an ARP request to find the next
hop's MAC. Then you rewrite the source IP (only during Network Address Translation) and the source
and destination MACs, and forward the frame. The routers we have in our homes are usually router +
modem + DHCP server + NAT in one box. So a router is a layer 3 device, but it uses layer 2 and layer
1 concepts to deliver the Ethernet frame. By the way, the routing table is populated by connected
networks, static routes, and routing protocols like OSPF or BGP (BGP is used between ISPs).

**Modem**: Talking about the modem after the router felt right, or maybe I should have put it as the
first component. A modem's job is to turn digital data into a line signal and the line signal back
into digital data. So a modem is mostly a layer 1 device.

**Bridge**: A bridge is a layer 2 device that connects network segments. A classic bridge had two
ports, each connected to a network segment. When it receives an Ethernet frame, it reads the
destination MAC and looks up which port that device is reachable through in its MAC table (the MAC
table is built from the source MAC addresses of incoming frames). If the destination is on the other
segment, it forwards the frame. If it's on the same segment the frame came from, it drops it. If the
MAC is unknown or the frame is a broadcast, it floods the frame.

**Switch**: A switch is also a layer 2 device that works like a multi-port bridge. Managed switches
support VLANs, which turn one physical switch into multiple logical switches. The advantage is that
you can isolate each domain's traffic to its own domain.

**Hub**: A hub is a layer 1 device. It doesn't understand frames at all. It gets an electrical
signal and repeats it on every port. Because all ports share one collision domain, if two devices on
the network try to send data at the same time, the signals can collide and get corrupted.

Those were some physical components everyone should know about. But I'm into virtualization and
virtual machines, so knowing about host-to-guest networking is important for me. We will learn about
more than that, but I will cover some software networking components.

**TUN**: A TUN device acts as an interface like your NIC, but instead of a wire on the other end,
you have a user-space program handling the delivery. The best example: when you set up a VPN, you
usually get a TUN interface (layer 3). So all your traffic goes into this interface, and on the
other end the program decides how to handle those IP packets. Usually a VPN program encrypts the IP
packets and sends them to its own server to continue the request, and when it gets a response, it
writes it back to the TUN device. From the kernel's perspective, it is just writing to or reading
from a network interface. That is basically what TUN is.

**TAP**: TAP is very similar to TUN, but it is a layer 2 device. It is heavily used with VMs.
Usually, when you need to interact with a guest, you create a TAP device for it, and the guest's
traffic comes out of this TAP device. The other end of the TAP is attached to the guest's virtual
NIC exposed by the hypervisor. So whenever the guest writes something to the card, the hypervisor
writes it to the TAP, and the TAP delivers the frame to the host.

**Virtual Bridges**: Virtual bridges work like physical switches. On top of that, a bridge itself
can have an IP. Usually TAP devices, veth ends, and physical NICs get attached to it. TUN devices
can't be attached, because a bridge works with Ethernet frames and TUN only carries IP packets.

**veth**: A virtual Ethernet (veth) device is a pair of connected interfaces. You usually see them
in containers. Data sent into one end gets delivered at the other end. That's it. It works like a
physical wire.

**virtio-net**: virtio is a standard for VMs to do efficient I/O, and virtio-net is its
implementation for networking. The guest runs a virtio-net driver, and QEMU (the hypervisor)
implements the matching virtual device. So the guest has a network interface that is a virtual card
instead of a physical one, and the guest itself knows it is writing to a virtual card. When the
guest wants to send some data, its driver writes it into shared memory called virtqueues. These live
in guest RAM, which is mapped into the QEMU process, so QEMU can read the message and put it into
the TAP. This is far more efficient than an emulated card, but there is still inefficiency in this
method. Every packet goes guest → VM exit → KVM → switch to QEMU in user space → `write()` syscall
to the TAP → back into the kernel. Those context switches add up for every single packet.

**vhost-net**: That is why vhost-net was born. It lives inside the host kernel. When the network
interface is set up, QEMU opens `/dev/vhost-net` and hands it the TAP device, the guest memory
layout (so the kernel can find the virtqueues), and two eventfds, one for kicks and one for
interrupts. Now when the guest wants to send data, its driver writes into the virtqueue and sends a
kick signal (not an interrupt). The kick traps into KVM, and KVM signals the eventfd. That wakes up a
vhost thread in the host kernel, which reads from the virtqueue and writes to the TAP device. QEMU
is not involved here at all. After the operation, vhost signals the other eventfd and KVM injects an
interrupt into the guest to let it know the space is free to use. Receiving works the same way in
reverse: vhost reads from the TAP, writes into the guest's buffers, and interrupts the guest to tell
it new packets have arrived. So QEMU only does the setup, and the actual data moves inside the host
kernel.
