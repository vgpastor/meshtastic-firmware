# [Feature Request]: Wired Device Clusters - Multi-Node Cable Connection with Radio Integration

## Problem Statement

Currently, Meshtastic devices communicate exclusively via radio (LoRa/WiFi/BLE) or via serial/USB for phone/client connectivity. There is no native support for **device-to-device wired communication** where multiple Meshtastic nodes can be interconnected via cable (RS-485, CAN, Ethernet) and act as a coordinated cluster while interfacing with the broader mesh network via radio.

## Proposed Feature

Implement a **Wired Cluster** system that allows N Meshtastic devices to be physically connected via cable and function as a coordinated unit with the following capabilities:

### Core Concept

```
Radio Mesh Network
    ↓
  Radio Link
    ↓
┌─────────────────────────────────┐
│   Wired Cluster (Building A)   │
│  ┌──────┐  ┌──────┐  ┌──────┐  │
│  │Node 1│──│Node 2│──│Node 3│  │
│  │Floor1│  │Floor2│  │Floor3│  │
│  └──────┘  └──────┘  └──────┘  │
│    (Connected via RS-485/CAN)   │
└─────────────────────────────────┘
    ↓
  Radio Link
    ↓
┌─────────────────────────────────┐
│   Wired Cluster (Building B)   │
│  ┌──────┐  ┌──────┐             │
│  │Node 4│──│Node 5│             │
│  └──────┘  └──────┘             │
└─────────────────────────────────┘
```

### Key Features

1. **Spatial Diversity**: When a packet is received by any node in the cluster, all nodes know about it via the cable connection
2. **Intelligent TX Selection**: The cluster automatically selects which node should retransmit based on best RSSI or other metrics
3. **Coverage Extension**: Physically distribute antennas throughout a building/area while maintaining mesh cohesion
4. **Redundancy**: If one node fails, others in the cluster continue operating
5. **Transparent Operation**: External mesh nodes see the cluster as a single node (optional distributed mode available)

## Use Cases

### 1. Multi-Story Building Coverage
```
Building with 3 floors:
- Floor 1: Node A (entrance, cable connected)
- Floor 2: Node B (living area, cable connected)
- Floor 3: Node C (roof, cable connected)

When a remote node transmits:
- Node B receives packet (RSSI: -90 dBm)
- Node C also receives packet (RSSI: -85 dBm)
- Cluster elects Node C to retransmit (better signal)
- Result: Better coverage and signal quality
```

### 2. Rural Installation
```
Farm with multiple buildings:
- Main Building: 3 nodes via RS-485 (one with elevated antenna)
- Barn (500m away): 2 nodes via RS-485
- Radio link connects the two clusters
- Each cluster optimizes its own transmissions
```

### 3. Mobile Applications
```
Vehicle with multiple antennas:
- Front roof antenna
- Rear roof antenna    ← Connected via CAN bus
- Side-mounted antenna

Provides spatial diversity as vehicle moves
```

## Technical Architecture (High-Level)

### Proposed Components

#### 1. **WiredInterface** (extends RadioInterface)
- Acts as a "virtual radio" over cable
- Handles packet transmission/reception via physical cable
- No airtime restrictions (cable has higher bandwidth than LoRa)

#### 2. **WiredCluster** (new class)
- Manages cluster membership and discovery
- Coordinates TX selection among cluster members
- Handles synchronization (NodeDB, Channels, etc.)

#### 3. **WiredBusInterface** (abstraction layer)
- Supports multiple physical transports:
  - RS-485 (low cost, up to 1200m, 32+ devices)
  - CAN Bus (robust, automotive-grade)
  - Ethernet (high speed, requires switch)

#### 4. **Wire Protocol**
```
Message Types:
- MESH_PACKET: Forward mesh packets through cable
- CLUSTER_DISCOVERY: Auto-discover cluster members
- RX_NOTIFICATION: "I received packet X with RSSI Y"
- TX_GRANT: "I will transmit this packet"
- TX_COMPLETE: "Transmission finished"
- CLUSTER_SYNC: Synchronize state between members
```

### Operation Modes

#### Mode 1: Transparent Cluster (Recommended Initial)
- All cluster members share the same Node ID
- External mesh sees cluster as a single device
- Internal coordination invisible to mesh
- **Advantage**: No changes to existing mesh protocol

#### Mode 2: Distributed Cluster (Advanced)
- Each member has individual Node ID
- Members share a Cluster ID
- More flexibility but requires routing modifications

### TX Coordination Strategy

**Problem**: Avoid all cluster members retransmitting the same packet

**Solution**: Election-based transmission
```
1. Node A receives packet via radio (RSSI: -80 dBm)
2. Node A broadcasts RX_NOTIFICATION to cluster via cable
3. Nodes B and C also received the packet
   - Node B: RSSI -85 dBm
   - Node C: RSSI -92 dBm
4. After election timeout (100ms):
   - Node A (best RSSI) transmits via radio
   - Nodes B and C remain silent
5. Result: Only one transmission, from best position
```

**Alternative strategies**:
- Round-robin (fair distribution)
- Lowest Member ID (deterministic)
- Diversity transmission with time slots (redundancy)

### Loop Prevention

- Leverage existing `PacketHistory` for deduplication
- Add `cluster_origin` tracking to packets
- Flag `came_from_cable` to prevent re-injection
- Cluster-specific hop count

## Benefits

✅ **Improved Coverage**: Distribute antennas across larger areas
✅ **Better Signal Quality**: Automatic selection of best TX position
✅ **Increased Reliability**: Redundancy through multiple receivers
✅ **Extended Range**: Cable can span hundreds of meters
✅ **Cost Effective**: RS-485 hardware ~$0.50 per node
✅ **Backward Compatible**: Transparent to existing mesh nodes
✅ **No Protocol Changes**: Uses existing MeshPacket format (in Transparent mode)

## Configuration (Protobuf Extension)

```protobuf
message WiredClusterConfig {
    bool enabled = 1;

    enum ClusterMode {
        TRANSPARENT = 0;  // Shared Node ID
        DISTRIBUTED = 1;  // Individual Node IDs
    }
    ClusterMode mode = 2;

    uint32 cluster_id = 3;
    uint32 member_id = 4;

    enum BusType {
        RS485 = 0;
        CAN = 1;
        ETHERNET = 2;
    }
    BusType bus_type = 5;

    uint32 bus_baudrate = 6;
    uint32 bus_pins_tx = 7;
    uint32 bus_pins_rx = 8;
    uint32 bus_pins_de = 9;  // Driver Enable for RS-485

    bool bridge_to_mesh = 10;

    enum TxStrategy {
        BEST_RSSI = 0;
        ROUND_ROBIN = 1;
        LOWEST_ID = 2;
        ALL_DIVERSITY = 3;
    }
    TxStrategy tx_strategy = 11;
}
```

## Implementation Phases

### Phase 1: Basic P2P (Foundation)
- Two devices connected via cable
- Basic packet forwarding
- RS-485 implementation for ESP32

### Phase 2: Multi-Device Discovery
- N devices on cable with auto-discovery
- Member table management
- Heartbeat and health checks

### Phase 3: TX Coordination (Critical)
- RSSI-based election
- Collision avoidance
- Grant/Complete protocol

### Phase 4: Transparent Cluster
- Shared Node ID
- NodeDB synchronization
- Configuration persistence

### Phase 5: Loop Prevention & Optimization
- Robust deduplication
- Metrics and telemetry
- Performance tuning

### Phase 6+: Advanced Features
- Distributed mode
- Additional bus types (CAN, Ethernet)
- QoS and intelligent routing

## Hardware Requirements

**Minimal setup (RS-485)**:
- ESP32 with 2+ UARTs available
- MAX485 or SP485 transceiver (~$0.50)
- Two-wire cable (twisted pair recommended)
- 120Ω termination resistors

**Supported platforms** (initial target):
- ESP32 (3 UARTs available)
- nRF52 (1+ UART available after Serial0)
- STM32WL (multiple UARTs)

## Questions for Community

1. **Is anyone already working on something similar?**
2. **What are the preferred use cases?** (building, rural, mobile, other)
3. **Transport preference?** RS-485, CAN, Ethernet, or all?
4. **Typical cluster size?** 2-3 nodes or 10+ nodes?
5. **Power supply?** PoE, shared DC, or independent batteries?
6. **Should this be a separate module or core feature?**

## Related Work

- SerialModule: Currently handles UART for phone/PC connectivity
- StreamAPI: Already has 0x94C3 framing for serial communication
- PacketHistory: Deduplication infrastructure exists
- RadioInterface: Abstract interface allows adding new transport types

This feature would extend existing abstractions rather than replace them.

## Willingness to Contribute

I am willing to implement this feature and submit PRs. Before starting development, I would like community feedback on:
- Architecture approach (Transparent vs Distributed mode priority)
- Transport layer priority (RS-485, CAN, or Ethernet first)
- Integration points and potential conflicts with existing code
- Testing methodology and hardware setups

## References

- Existing exploration in fork: `vgpastor/meshtastic-firmware` branch `claude/plan-wired-protocol-QVOm7`
- Similar concepts in other mesh systems (Zigbee coordinator clustering, Bluetooth mesh relay nodes)

---

Looking forward to feedback and discussion from the community!
