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

1. **Guaranteed Distribution**: When any node receives a packet (via radio or locally), it's distributed to ALL cluster members via cable
2. **Distributed Retransmission**: ALL nodes in the cluster retransmit received packets via radio with staggered timing
3. **Maximum Coverage**: Multiple simultaneous transmissions from different physical locations provide omnidirectional coverage
4. **Spatial Diversity**: Different propagation paths increase probability of successful delivery to remote nodes
5. **Cable as Backbone**: Wired connection ensures no cluster member misses a packet, even if radio reception fails
6. **Redundancy**: If one node fails or has poor radio conditions, others compensate automatically
7. **Transparent Operation**: External mesh nodes see the cluster as a single node (optional distributed mode available)

## Use Cases

### 1. Multi-Story Building Coverage
```
Building with 3 floors:
- Floor 1: Node A (entrance, cable connected)
- Floor 2: Node B (living area, cable connected)
- Floor 3: Node C (roof, cable connected)

When a remote node transmits:
- Only Node C receives via radio (RSSI: -85 dBm) - Floors 1-2 blocked
- Node C distributes packet to A and B via cable (guaranteed)
- ALL nodes retransmit via radio with staggered timing:
  * Node C (0ms delay): Covers North side
  * Node B (2ms delay): Covers Center/East side
  * Node A (4ms delay): Covers South/entrance side
- Result: Omnidirectional coverage from building, maximum reach
```

### 2. Rural Installation
```
Farm with multiple buildings:
- Main Building: 3 nodes via RS-485 (tower, office, workshop)
- Barn (500m away): 2 nodes via RS-485
- Radio link connects the two clusters

When Main Building receives a message:
1. Any node that receives it distributes via cable to others
2. All 3 nodes retransmit from different positions
3. Barn has 3 different propagation paths to receive from
4. Probability of successful delivery: ~99% vs ~70% single node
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
- Distributes packets to all cluster members via cable
- Coordinates staggered retransmission timing to minimize collisions
- Handles deduplication to prevent infinite loops
- Synchronizes configuration (NodeDB, Channels, etc.)

#### 3. **WiredBusInterface** (abstraction layer)
- Supports multiple physical transports:
  - RS-485 (low cost, up to 1200m, 32+ devices)
  - CAN Bus (robust, automotive-grade)
  - Ethernet (high speed, requires switch)

#### 4. **Wire Protocol**
```
Message Types:
- RX_NOTIFICATION: "I received packet X with RSSI Y"
  * packet_id: Unique identifier
  * rssi: Reception signal strength
  * member_id: Who received it
  * snr: Signal-to-noise ratio (optional)
  * Used for intelligent TX decision making

- PACKET_DISTRIBUTION: "Here is the full packet for those who didn't receive"
  * Contains full MeshPacket payload
  * Sender's member_id for tracking
  * Packet_id for deduplication
  * Sent by node that received via radio to distribute to others

- TX_DECISION: "Based on metrics, here's who should transmit"
  * Selected transmitters (member_ids)
  * Assigned delays for each
  * Calculated by coordinator or distributed algorithm

- RETRANSMIT_REQUEST: "Initial TX failed, need backup transmission"
  * Packet_id of failed transmission
  * Triggers fallback to more transmitters

- CLUSTER_DISCOVERY: Auto-discover cluster members at startup
- CLUSTER_HEARTBEAT: Periodic keepalive from each member
- CLUSTER_SYNC: Synchronize state/configuration between members

Flexible protocol: Supports both simple (full diversity) and intelligent (adaptive) modes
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

### TX Coordination Strategies

The system supports multiple strategies to balance reliability and airtime efficiency:

#### **Strategy 1: Full Diversity (Maximum Reliability)** 🎯

**Philosophy**: ALL cluster members retransmit for maximum coverage

**When to use**: Critical messages, poor RF conditions, emergency communications

#### **Strategy 2: Intelligent Selection (Airtime Efficient)** ⚡

**Philosophy**: Select best transmitter(s) based on reception quality

**When to use**: Normal traffic, good RF conditions, duty cycle constrained regions

#### **Strategy 3: Adaptive Hybrid (Recommended)** 🌟

**Philosophy**: Dynamically choose between full diversity and selective transmission based on conditions

**How it works**: Use RSSI metrics shared via cable to make intelligent decisions

---

### Adaptive Hybrid Strategy (Detailed)

**Approach**: Distributed Retransmission with Intelligent Scaling

```
Scenario 1: Good reception - Single transmitter (Efficient)
────────────────────────────────────────────────────────────
1. Node C receives packet via radio (RSSI: -75 dBm) - GOOD signal
2. Node C sends RX_NOTIFICATION to cluster: {packet_id, rssi: -75, member: 3}
3. Nodes A and B did NOT receive the packet (blocked/out of range)
4. Wait 50ms for other RX_NOTIFICATIONS
5. Decision: Only one node received → Use BEST transmitter
   - Node C has only/best RSSI → Node C transmits
   - Nodes A and B remain silent (save airtime)
6. Result: 1 transmission, airtime efficient
   → If successful delivery confirmed: optimal
   → If no ACK: Trigger fallback (see Scenario 4)

Scenario 2: Poor reception - Multiple transmitters (Reliable)
──────────────────────────────────────────────────────────────
1. Three nodes receive simultaneously:
   - Node A: RSSI -92 dBm (POOR)
   - Node B: RSSI -88 dBm (POOR)
   - Node C: RSSI -90 dBm (POOR)
2. All send RX_NOTIFICATION via cable with their RSSI values
3. Wait 50ms to collect all notifications
4. Decision: ALL RSSIs are poor (< -85 dBm threshold)
   → Use FULL DIVERSITY for reliability
5. ALL nodes retransmit with staggered delays:
   - Node A: 0ms delay
   - Node B: 2ms delay
   - Node C: 4ms delay
6. Result: 3 transmissions from different locations
   → Maximum probability of successful delivery

Scenario 3: Mixed reception - Selective diversity (Balanced)
─────────────────────────────────────────────────────────────
1. Two nodes receive:
   - Node A: RSSI -78 dBm (GOOD)
   - Node C: RSSI -91 dBm (POOR)
   - Node B: Did not receive
2. Both send RX_NOTIFICATION via cable
3. Wait 50ms to collect notifications
4. Decision: Mixed quality → Use TOP 2 transmitters
   - Node A (best RSSI) transmits at 0ms
   - Node C (spatial diversity) transmits at 2ms
   - Node B remains silent (didn't receive, no value added)
5. Result: 2 transmissions (50% airtime savings vs full diversity)
   → Good balance of coverage and efficiency

Scenario 4: Delivery failure - Fallback escalation (Adaptive)
──────────────────────────────────────────────────────────────
1. Initial attempt: Node C transmits (best RSSI)
2. Expected ACK timeout expires (no ACK received)
3. Fallback triggered via cable: RETRANSMIT_REQUEST
4. Remaining nodes (A and B) now transmit with delays
5. Result: Escalated from 1 → 3 transmissions
   → Started efficient, escalated to reliable when needed

Scenario 5: Critical message - Force full diversity (Override)
───────────────────────────────────────────────────────────────
1. Emergency alert packet received (portnum = ADMIN_APP)
2. Packet flagged as "want_ack" + high priority
3. Configuration override: critical_ports_full_diversity = true
4. Decision: Ignore RSSI optimization → ALL transmit
5. Result: Maximum reliability for critical messages
   → Airtime cost accepted for safety-critical traffic

Scenario 6: Locally generated message (Cable distribution)
───────────────────────────────────────────────────────────
1. User on Node B sends text message
2. Node B sends PACKET_DISTRIBUTION via cable
   {packet_id, payload, local_origin: true, rssi: N/A}
3. All nodes receive via cable (guaranteed)
4. Decision: Local origin, no RSSI data
   → Default to configured strategy:
   * If tx_strategy=ADAPTIVE → Use best positioned node (configurable)
   * If tx_strategy=FULL_DIVERSITY → All transmit
5. Result: Depends on configuration and network conditions
```

**Key Design Decisions**:
- **RSSI-based intelligence**: Share reception quality via cable to make informed decisions
- **Dynamic scaling**: Use 1, 2, or N transmitters based on conditions
- **Threshold-based**: RSSI thresholds determine poor/good reception (configurable)
- **Fallback mechanism**: Start efficient, escalate to reliable if delivery fails
- **Message priority**: Critical messages override optimization for maximum reliability
- **Staggered timing** (2ms per node): Reduces direct collisions between cluster members
- **Deduplication by packet_id**: Each packet processed exactly once, even if received multiple times
- **Cable guarantees delivery**: All nodes receive via cable, decision is about TX coordination

### Loop Prevention and Deduplication

**Challenge**: When Node A retransmits via radio, Node B (same cluster) might receive it again via radio, creating potential loop.

**Multi-Layer Solution**:

1. **Primary Defense - Packet ID Cache** (10-second window)
   - Each node maintains `recently_processed_packets` set
   - Contains packet_id of all packets seen in last 10 seconds
   - If packet_id already in cache → ignore completely
   - Works for packets received via radio OR cable

2. **Secondary Defense - TTL in Cable Messages**
   - Cable messages have TTL=1 (not forwarded again to cable)
   - Prevents cable-to-cable loops

3. **Existing Mesh Protection**
   - Leverage existing `PacketHistory` deduplication
   - Hop limit prevents infinite mesh propagation
   - Flood routing already handles duplicate detection

**Example Loop Prevention**:
```
1. Node A receives packet ID 12345 via radio
2. Adds 12345 to recently_processed_packets
3. Distributes via cable to B and C
4. All three retransmit via radio
5. Node B receives Node A's retransmission via radio
6. Checks cache: 12345 already processed → IGNORE
7. No loop occurs
```

**Result**: Each unique packet is retransmitted exactly once per cluster member, regardless of how many times it's heard.

## Benefits

### Reliability Benefits
✅ **Maximum Coverage**: Multiple simultaneous transmissions provide omnidirectional reach when needed
✅ **Extreme Reliability**: ~99% delivery probability vs ~70% with single node (in Full Diversity mode)
✅ **Spatial Diversity**: Different propagation paths overcome obstacles and interference
✅ **Guaranteed Distribution**: Cable ensures all cluster members get every packet
✅ **Graceful Degradation**: System continues working even if some nodes fail
✅ **Obstruction Resilient**: Walls, buildings, terrain affect each path differently

### Efficiency Benefits (Adaptive Strategy)
✅ **Intelligent Airtime Usage**: ~48% airtime savings vs always transmitting from all nodes
✅ **Dynamic Scaling**: Uses 1-N transmitters based on actual RF conditions
✅ **Duty Cycle Friendly**: 2x throughput vs Full Diversity in EU868 regions
✅ **Fallback Protection**: Starts efficient, escalates to reliable when needed
✅ **Priority-Based**: Critical messages get full diversity, normal traffic optimized

### Infrastructure Benefits
✅ **Extended Range**: Cable can span hundreds of meters (1200m for RS-485)
✅ **Cost Effective**: RS-485 hardware ~$0.50 per node
✅ **Backward Compatible**: Transparent to existing mesh nodes
✅ **No Protocol Changes**: Uses existing MeshPacket format (in Transparent mode)
✅ **Flexible Configuration**: Choose reliability, efficiency, or adaptive balance

### The Best of Both Worlds
**Adaptive Strategy achieves**:
- ⚡ **Efficiency** of single-node transmission when conditions are good
- 🛡️ **Reliability** of multi-node diversity when conditions are poor
- 🎯 **Intelligence** to know the difference automatically
- 🔄 **Adaptability** to changing RF environment in real-time

**Trade-offs by Mode**:
- **Full Diversity**: Maximum reliability, 3x airtime cost
- **Intelligent Select**: Maximum efficiency, some reliability loss
- **Adaptive Hybrid**: Best balance - 1.55x airtime cost, near-maximum reliability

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

    // TX Strategy Selection
    enum TxStrategy {
        FULL_DIVERSITY = 0;     // All nodes always retransmit (max reliability)
        INTELLIGENT_SELECT = 1; // Best node(s) only (max efficiency)
        ADAPTIVE_HYBRID = 2;    // Dynamic decision based on conditions (recommended)
    }
    TxStrategy tx_strategy = 11;  // Default: ADAPTIVE_HYBRID

    // Retransmission control
    uint32 tx_delay_per_member_ms = 12;  // Default: 2ms stagger between nodes
    uint32 rx_notification_window_ms = 13;  // Default: 50ms to collect RSSI data

    // Adaptive strategy parameters
    int32 rssi_threshold_good = 14;  // Default: -85 dBm (better = good signal)
    int32 rssi_threshold_poor = 15;  // Default: -95 dBm (worse = very poor)
    uint32 max_transmitters = 16;    // Default: 3 (cap on diversity transmission)
    bool enable_fallback = 17;       // Default: true (escalate if delivery fails)

    // Message priority overrides
    bool critical_ports_full_diversity = 18;  // Default: true
    repeated uint32 critical_port_nums = 19;  // Ports that always use full diversity
    // Default: [TEXT_MESSAGE_APP, ADMIN_APP, POSITION_APP]

    // Airtime optimization
    repeated uint32 suppress_retransmit_ports = 20;  // Ports to never retransmit
    // Example: [TELEMETRY_APP, TRACEROUTE_APP] for duty-cycle limited regions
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

### Phase 3: Full Diversity Mode (Baseline)
- Implement staggered timing based on member_id
- Collision avoidance through time slots
- Deduplication by packet_id
- All nodes retransmit with coordinated delays
- **Deliverable**: Full reliability, simple implementation

### Phase 4: Transparent Cluster
- Shared Node ID
- NodeDB synchronization
- Configuration persistence

### Phase 5: Loop Prevention & Basic Optimization
- Robust deduplication
- Metrics and telemetry
- Performance tuning for Full Diversity mode

### Phase 6: Adaptive Strategy (Intelligence)
- Implement RX_NOTIFICATION with RSSI sharing
- TX decision algorithm based on reception quality
- RSSI threshold configuration
- Fallback mechanism for failed deliveries
- **Deliverable**: Intelligent airtime efficiency while maintaining reliability

### Phase 7: Message Priority System
- Port-based strategy overrides
- Critical messages force full diversity
- Suppress retransmission for low-priority traffic
- Dynamic priority based on network conditions
- **Deliverable**: Fine-grained control for EU868 duty cycle compliance

### Phase 8+: Advanced Features
- Distributed mode (individual Node IDs)
- Additional bus types (CAN, Ethernet)
- QoS and intelligent routing
- Machine learning for optimal threshold tuning
- Network-wide coordination between multiple clusters

## Airtime and Duty Cycle Considerations

### Airtime Impact by Strategy

| Strategy | Avg TX per packet | Best Case | Worst Case | Efficiency |
|----------|-------------------|-----------|------------|------------|
| **Full Diversity** | N (all nodes) | N TX | N TX | Low (1.0x baseline) |
| **Intelligent Select** | 1-2 nodes | 1 TX | 2 TX | High (3x-6x better) |
| **Adaptive Hybrid** | 1-N dynamic | 1 TX | N TX | **Variable (2x-4x better)** |

### Detailed Analysis for 3-Node Cluster

**Scenario Distribution** (estimated typical network):
- 60% packets: Good reception (RSSI > -85 dBm) → 1 transmitter
- 25% packets: Mixed reception → 2 transmitters
- 15% packets: Poor reception (RSSI < -85 dBm) → 3 transmitters

**Adaptive Hybrid Average**:
- (0.60 × 1) + (0.25 × 2) + (0.15 × 3) = **1.55 transmissions per packet**
- **~48% airtime savings** vs Full Diversity (3 TX)
- **Only 55% more** than single node (1 TX)

### Regional Comparison

| Region | Duty Cycle | Strategy | Packets/hr | vs Single Node | vs Full Diversity |
|--------|------------|----------|------------|----------------|-------------------|
| **EU868** | 1% | Single Node | ~360 | 100% | +200% |
| **EU868** | 1% | **Adaptive** | ~232 | **64%** | **+93%** |
| **EU868** | 1% | Full Diversity | ~120 | 33% | - |
| **US915** | None | Any | Thousands | No limit | No limit |

### Benefits of Adaptive Strategy

**For EU868** (duty cycle critical):
- ✅ **2x throughput** vs Full Diversity mode
- ✅ Maintains high reliability (diversity when needed)
- ✅ Efficient for normal traffic (single TX when good signal)
- ✅ Critical messages still get full diversity

**For US915** (no duty cycle):
- ✅ Reduces channel congestion
- ✅ Allows more nodes on network
- ✅ Lowers power consumption
- ✅ Still provides reliability when conditions degrade

### Configuration Examples

**Example 1: EU868 Optimal (Duty Cycle Limited)**
```protobuf
tx_strategy = ADAPTIVE_HYBRID;
rssi_threshold_good = -85;  // Conservative threshold
enable_fallback = true;     // Escalate if needed
critical_ports_full_diversity = true;
critical_port_nums = [TEXT_MESSAGE_APP, ADMIN_APP];
suppress_retransmit_ports = [TELEMETRY_APP, TRACEROUTE_APP];
```

**Example 2: US915 Reliability Focus (No Duty Cycle)**
```protobuf
tx_strategy = ADAPTIVE_HYBRID;
rssi_threshold_good = -75;  // Higher bar for "good"
rssi_threshold_poor = -90;  // More likely to use full diversity
max_transmitters = 3;       // No limit needed
enable_fallback = true;
```

**Example 3: Emergency/Critical Installation (Maximum Reliability)**
```protobuf
tx_strategy = FULL_DIVERSITY;
// All packets always transmitted by all nodes
// Accept airtime cost for mission-critical reliability
```

**Recommendation**: Start with ADAPTIVE_HYBRID for best balance of reliability and efficiency.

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
2. **What are the preferred use cases?** (building, rural, mobile, emergency comms, other)
3. **Transport preference?** RS-485, CAN, Ethernet, or all?
4. **Typical cluster size?** 2-3 nodes or 10+ nodes?
5. **Power supply?** PoE, shared DC, or independent batteries?
6. **Should this be a separate module or core feature?**

### Strategy-Specific Questions
7. **Default strategy preference**: Should default be Full Diversity (max reliability) or Adaptive Hybrid (balanced)?
8. **RSSI threshold values**: Are -85 dBm (good) and -95 dBm (poor) reasonable defaults?
9. **Coordination window**: Is 50ms acceptable latency to collect RSSI data before TX decision?
10. **Fallback mechanism**: Should failed deliveries automatically trigger additional transmitters?

### Regional and Airtime Questions
11. **Regional priority**: Should we optimize for US915 (no duty cycle) first, or EU868 (duty cycle limited)?
12. **EU868 viability**: Does the Adaptive strategy (1.55x avg airtime) make clusters practical for EU868?
13. **Critical message definition**: Which port numbers should default to full diversity?
    - Suggested: TEXT_MESSAGE_APP, ADMIN_APP, POSITION_APP
    - Suppress: TELEMETRY_APP, TRACEROUTE_APP

### Implementation Priority
14. **Phase priority**: Should we implement Full Diversity first (simpler) then add Adaptive, or go straight to Adaptive?
15. **Configuration complexity**: Is the proposed protobuf config too complex, or appropriately detailed?

## Related Work

- SerialModule: Currently handles UART for phone/PC connectivity
- StreamAPI: Already has 0x94C3 framing for serial communication
- PacketHistory: Deduplication infrastructure exists
- RadioInterface: Abstract interface allows adding new transport types

This feature would extend existing abstractions rather than replace them.

## Willingness to Contribute

I am willing to implement this feature and submit PRs. Before starting development, I would like community feedback on:
- **Architecture validation**: Is the three-strategy approach (Full/Intelligent/Adaptive) the right balance?
- **Transparent vs Distributed mode priority**: Which should be implemented first?
- **Transport layer priority**: RS-485, CAN, or Ethernet first? (Leaning toward RS-485 for cost/simplicity)
- **Strategy implementation order**:
  - Option A: Full Diversity (Phase 3) → Adaptive (Phase 6) - Safer, incremental
  - Option B: Jump to Adaptive from start - More complex, but better end result
- **Integration points**: Any conflicts with existing RadioInterface implementations?
- **Testing methodology**: Hardware setups and validation criteria
- **RSSI threshold tuning**: How to determine optimal values for different regions/environments?

**Proposed Initial Approach**: Planning to start with:
1. **Hardware**: RS-485 transport on ESP32 (cost effective, simple)
2. **Mode**: Transparent Cluster mode (shared Node ID)
3. **Strategy Path A** (Recommended):
   - Phase 3: Implement Full Diversity first (all nodes always TX)
   - Validate reliability and stability
   - Phase 6: Add Adaptive intelligence on proven foundation
4. **Strategy Path B** (Alternative):
   - Jump directly to Adaptive Hybrid implementation
   - More complex but reaches end goal faster
5. **Region**: Start with US915 testing (no duty cycle pressure)
6. **Validation**: EU868 compliance testing once Adaptive is working

**Development Philosophy**:
- **Incremental**: Each phase delivers working, usable functionality
- **Data-driven**: Collect real-world RSSI data to validate thresholds
- **Configurable**: Allow users to choose strategy based on their needs
- **Backward compatible**: Ensure no disruption to existing mesh networks

**Timeline Estimate**:
- Phases 1-3 (Basic + Full Diversity): 2-3 months
- Phase 4-5 (Transparent + Loop prevention): 1-2 months
- Phase 6-7 (Adaptive + Priority): 2-3 months
- **Total to production-ready Adaptive system**: 5-8 months

Community feedback will help prioritize features and validate the approach before significant development begins.

## References

- Existing exploration in fork: `vgpastor/meshtastic-firmware` branch `claude/plan-wired-protocol-QVOm7`
- Similar concepts in other mesh systems (Zigbee coordinator clustering, Bluetooth mesh relay nodes)

## Why This Approach?

**Compared to traditional mesh repeaters**:
- Traditional: Single device in optimal location
- Wired Cluster: Multiple devices in different locations acting as one unit
- **Advantage**: Overcomes line-of-sight limitations, walls, and local interference

**Compared to just adding more independent nodes**:
- Independent nodes: Each acts selfishly, may miss packets
- Wired Cluster: Cable guarantees every member receives every packet
- **Advantage**: No member left behind, even with poor radio conditions

**Philosophy**:
- **Adaptive Intelligence**: Use what you need, when you need it
- **Reliability when Critical**: Full diversity for important messages or poor conditions
- **Efficiency when Possible**: Single transmission when conditions are good
- **Infrastructure over Ad-hoc**: Suitable for permanent installations (buildings, sites)
- **Coordination over Competition**: Nodes cooperate via cable rather than competing for airtime

**Ideal For**:
- Fixed installations (homes, buildings, farms)
- Emergency communication infrastructure
- Critical message delivery (safety, alerts)
- Areas with complex RF propagation (urban, multi-floor)
- **EU868 regions** (Adaptive mode provides duty cycle efficiency)
- **Mixed traffic** (critical + telemetry) with priority system

**Less Ideal For**:
- Mobile/portable deployments (cable impractical, though CAN bus viable for vehicles)
- **Very sparse networks** (single node may be sufficient)
- **Dense mesh networks** (may not need additional reliability)

**Key Insight**: Adaptive strategy dramatically expands viable use cases by removing the "bandwidth-constrained" limitation. EU868 networks can now benefit from cluster reliability without excessive duty cycle consumption.

---

Looking forward to feedback and discussion from the community!
