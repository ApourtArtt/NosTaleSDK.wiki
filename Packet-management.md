It is useful for interacting with the server and adding functionnalities.\
Example : there is no packet in game for changing map fog color.\
If we want the server to set it to clients, we need the server to send the packet, and the client to handle it.\
Sending the packet from game server is out of scope of this documentation and not handled in the client modding project.\
The only work required in the client modding project, is to handle the packet received by the game server.\
Another scenario is: you created a widget and want to send a data to the server.\

## How to send/receive a packet :

```cpp
// Send a packet (example: preq). It is the packet sent to trigger a portal (to change map)
packetMng.Send("preq");

// Receive a packet (example: gold)
packetMng.Receive("gold 1500000 0");
```

## How to read sent/received packets :

```cpp
// Read a received packet (ex: mv) :
packetMng.Subscribe(PacketType::RCVD, "mv", [&](std::string& Packet)
{
    // Do whatever you want with the packet, you can print it for example
    std::cout << "Received : " << Packet << std::endl;
});

// Read a sent packet (ex: walk) :
packetMng.Subscribe(PacketType::SENT, "walk", [&](std::string& Packet)
{
    std::cout << "Sent : " << Packet << std::endl;
});
```
It is good practice to subscribe in ClientModding's child constructor (`Example::Example()` in our case) and to subscribe by calling another method.\
For example, instead of the above subscriptions (packet mv and walk), we would prefer:
```cpp
Example::Example()
{
    packetMng.Subscribe(PacketType::RCVD, "mv", [this](std::string& Packet) { on_PR_mv(Packet); }); // PR for "Packet Received"
    packetMng.Subscribe(PacketType::SENT, "walk", [this](std::string& Packet) { on_PS_walk(Packet); }); // PS for "Packet Sent"
}

// Declared as private
Example::on_PR_mv(std::string& Packet)
{
    std::cout << "Received : " << Packet << std::endl;
}

// Declared as private
Example::on_PS_walk(std::string& Packet)
{
    std::cout << "Sent: " << Packet << std::endl;
}
```

## A concrete example

Let's do the example described in the introduction : we are receiving a packet from the game server telling the client modding project to change the color of the map fog color. \
First, we need to know the packet structure, you can obviously not guess it, if you are developing the server, it is not a problem, if you are not, you will need to read his documentation or ask him.
In our scenario, the packet will probably be something like `map_fog_color [red_value] [green_value] [blue_value]`. Example : `map_fog_color 255 0 0` should set the map fog to completely red. \
We have the header : `map_fog_color` and we know there are 3 parameters splitted by space. We can start writing it.
```cpp
// First, we need to subscribe
Example::Example()
{
    packetMng.Subscribe(PacketType::Rcvd, "map_fog_color", [this](std::string& Packet) { on_PR_map_fog_color });
}

// Now, we need to create the callback
Example::on_PR_map_fog_color(std::string& Packet)
{
    auto packs = Split(Packet, " "); // Split packet by space, so we can access every parameters easily
    // packs is a list of string : packs[0] = "map_fog_color", packs[1] = "255" (red), packs[2] = "0" (green), packs[3] = "0" (blue)
    // Since they are strings, we must convert red green and blue to integer value (from 0 to 255)
    // uint8_t is exactly the value we want : 0 to 255 (1 byte, 8 bits)
    uint8_t red = ToNumber(packs[1]);
    uint8_t green = ToNumber(packs[2];
    uint8_t blue = ToNumber(packs[3]);
});
```
From now, we have access to every arguments of the packet. Note: it would be a great idea to have classes that describes a packet - I am not covering it in this tutorial though.\
Having access to each value is great, but we now need to actually do something.\
In `ClientModding`, there is a class named [MapCommon](https://github.com/ApourtArtt/NostaleWidget/blob/main/ClientModding/Api/CustomClasses/MapCommon/MapCommon.h) which stores a class named [Fog](https://github.com/ApourtArtt/NostaleWidget/blob/main/ClientModding/Api/CustomClasses/MapCommon/Fog.h). If we take a quick look at the `Fog` class, we can see:
```cpp
void SetBlue(uint8_t Blue);
void SetGreen(uint8_t Green);
void SetRed(uint8_t Red);
```
So if we want to use `SetRed`, we will need to do: `mapCommon.fog.SetRed(the_value)`.\
The final result is:
```cpp
Example::Example()
{
    packetMng.Subscribe(PacketType::Rcvd, "map_fog_color", [this](std::string& Packet) { on_PR_map_fog_color });
}

Example::on_PR_map_fog_color(std::string& Packet)
{
    auto packs = Split(Packet, " ");

    uint8_t red = ToNumber(packs[1]);
    uint8_t green = ToNumber(packs[2];
    uint8_t blue = ToNumber(packs[3]);

    mapCommon.fog.SetRed(red);
    mapCommon.fog.SetGreen(green);
    mapCommon.fog.SetBlue(blue);
});
```

## Note
If you want to stop listening to a packet, you can use the `Unsubscribe` function.\
Be careful, every listeners will be removed (even those implemented in ClientModding internal system).\
If you really need to unsubscribe a packet, I recommand to add an if condition in the callback instead of actually unsubscribing.