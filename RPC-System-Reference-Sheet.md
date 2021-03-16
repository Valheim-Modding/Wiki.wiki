## Introduction

Valheim uses an RPC system that uses a ZPackage as the data to send. The RPC system allows for communication between all clients and the host of the server. You can use the RPC system to communicate between the client and server on your own without needing any external dependencies. 


### What are ZPackages?

ZPackages are serializable data packets that can be sent over the RPC system. You can write almost all standard types of data to them including `bool, byte, byte[], char, double, int, long, Quaternion, sbyte, float, string, uint, ulong, Vector2i, Vector3, and ZDOID`. While `Quaternion`, `Vector2i`, and `Vector3` are Unity types, you can still de/serialize them with ZPackages.

## Creating your own RPC methods.

When you want to create custom RPC methods, you can easily register them in your game. For instance if we wanted to send a string to a client when they connect, we can create an RPC method for that. It's recommended you create your own RPC class for custom methods that you will register to the ZRoutedRpc instance. First we need to create a custom RPC handler for the client to receive the message from the server. Below is an example of that inside a custom RPC class:

```cs
namespace MyMod {
  public class CustomRPC {
    // In this function, sender is UID of the client or server that invoked the RPC message.
    // pkg is the ZPackage sent by the sender
    public static void RPC_CustomMessage(long sender, ZPackage pkg) {
      // Since the client is the only one who needs to handle this, we can make sure that it's the server sending the RPC message
      if (sender == ZRoutedRpc.instance.GetServerPeerID()) {
        // Now we know that the sender is the server host
        // Check if our ZPackage is populated with data
        if (pkg != null && pkg.Size() > 0) {
          // We know our package is not null and also has data because the size is greater than 0.
          string message = pkg.ReadString(); // We assume that the server sent a string, which is the desired message to show to the client
          if (message.Length > 0) { // Confirm our message isn't an empty string
            // Lets make the message display in the chat
            if (Chat.instance != null) // Make sure chat isn't null
              Chat.instance.AddString("Server", message, Talker.Type.Normal); // Add Our Message from the server as a normal chat
          }
        }
      }
    }
  }
}
```

We now have the ability to register `RPC_CustomMessage` as a custom RPC handler. To do this, we patch the `Game` class with Harmony. In the `Start` method, make a Postfix registering our new method:

```cs
[HarmonyPatch(typeof(Game), "Start")]
public static class GameStartPatch {
    private static void Prefix() {
        ZRoutedRpc.instance.Register("CustomMessage", new Action<long, ZPackage>(RPC.RPC_CustomMessage); // Our New Handler
    }
}
```

Now on for the server, we can patch the `ZNet.RPC_PeerInfo` method which is one of the last methods that get called when a player is connecting. 

```cs
using HarmonyLib;

namespace MyMod.Patches {
  [HarmonyPatch(typeof(ZNet), "RPC_PeerInfo")] // Patch PeerInfo
  public static class PeerInfo_Patch {
    private static void Postfix(ref ZNet __instance, ref ZRpc rpc, ref ZPackage pkg) {
      // Here we have access to the rpc argument which is the rpc instance of the new player
      // First we check that we are a server and not a client so we dont waste time patching if we dont have to
      if (ZNet.instance.IsServer() || ZNet.instance.IsDedicated()) {
        // Grab the ZNetPeer from the RPC so we can have the ID to send to
        ZNetPeer peer = ZNet.instance.GetPeer(rpc);
        if (peer != null) { // Check that peer is not null
          // Create a new ZPackage with our message for the client
          ZPackage zpkg = new ZPackage();
          zpkg.Write("Welcome to our server!");
          // Send it to the client. Pass the UID from peer, our custom method name, and the ZPackage
          ZRoutedRpc.instance.InvokeRoutedRpc(peer.m_uid, "CustomMessage", new object[] { zpkg });
        }
      }
    } 
  }
}
```

Now when a player connects, the server will invoke this custom RPC with the message: "Welcome to our server!". The client will receive this, and our custom handler will add it to the chat instance!

## Useful Functions

**Get the server host's RPC uid:**
```cs
ZRoutedRpc.instance.GetServerPeerID();
```

**Get a UID from a ZRpc instance:**
```cs
ZNetPeer peer = ZNet.instance.GetPeer(rpc);
peer.m_uid // The UID
```

**Get a UID from a player's name:**
```cs
ZNetPeer peer = ZNet.instance.GetPeerByPlayerName(name);
peer.m_uid // The UID
```