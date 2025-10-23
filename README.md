# EnergyVault - Peer-to-Peer Renewable Energy Market

A decentralized energy trading platform built on Clarity smart contracts that enables direct peer-to-peer renewable energy transactions, grid management, and incentivizes sustainable energy practices.

## Overview

EnergyVault creates a transparent marketplace where energy producers can sell excess renewable energy directly to consumers, bypassing traditional centralized utilities. The platform includes features for energy storage, generation tracking, green certification, and demand response management.

## Key Features

### Core Trading Functions
- **Direct P2P Energy Trading**: Buy and sell energy units directly between participants
- **Energy Listings**: Producers can list energy with custom rates
- **Grid Settlement**: Sell excess energy back to the grid operator
- **Bulk Distribution**: Distribute energy to multiple recipients in one transaction

### Advanced Features
- **Recurring Subscriptions**: Set up automatic energy deliveries from preferred producers
- **Reserve Pricing**: Producers can set minimum acceptable prices
- **Peak Demand Management**: Rewards for reducing consumption during high-demand periods
- **Energy Storage**: Store and discharge energy with time-based releases
- **Generation Tracking**: Monitor energy generation with block-based bonuses
- **Green Certification**: Verified renewable energy sources receive credits and incentives

## Contract Architecture

### Data Variables
- `kwh-rate`: Base price per kilowatt-hour (default: 100 units)
- `grid-fee`: Transaction fee percentage (default: 5%)
- `settlement-ratio`: Percentage paid when selling to grid (default: 90%)
- `grid-capacity`: Maximum energy the grid can handle (default: 1,000,000 units)
- `generation-bonus`: Bonus multiplier for energy generation (default: 10%)
- `green-incentive`: One-time reward for green certification (default: 50 units)

### Key Maps
- `producer-storage`: Tracks each producer's available energy units
- `producer-earnings`: Tracks accumulated earnings for each participant
- `energy-offers`: Active energy listings with units and rates
- `energy-subscriptions`: Recurring energy delivery agreements
- `green-certified`: Verified renewable energy producers
- `reserve-prices`: Minimum acceptable prices set by producers

## Function Reference

### Grid Operator Functions
Only callable by the contract deployer (grid operator):

#### `adjust-kwh-rate (rate uint)`
Updates the base rate per kilowatt-hour.

#### `adjust-grid-fee (fee uint)`
Sets transaction fee percentage (0-100).

#### `adjust-settlement-ratio (ratio uint)`
Sets the percentage paid when producers sell to grid (0-100).

#### `adjust-grid-capacity (capacity uint)`
Updates maximum grid capacity.

#### `certify-green (producer principal)`
Certifies a producer as using renewable energy sources. Awards 100 credits and green incentive bonus.

#### `set-producer-capacity (capacity uint)`
Sets maximum production capacity per producer.

#### `set-generation-bonus (bonus uint)`
Adjusts generation bonus multiplier (0-100).

#### `set-green-incentive (incentive uint)`
Sets reward amount for green certification.

### Producer Functions

#### `list-energy (units uint) (rate uint)`
List energy units for sale at specified rate per unit.
- Validates sufficient storage
- Updates grid capacity
- Creates or updates energy offer

#### `delist-energy (units uint)`
Remove energy units from marketplace.
- Reduces listed units
- Adjusts grid capacity

#### `sell-to-grid (units uint)`
Sell energy directly to grid operator at settlement rate.
- Transfers energy to grid operator
- Receives payment based on settlement ratio
- Reduces grid load

#### `start-generation (units uint)`
Begin energy generation process.
- Locks units in generation
- Records start block height

#### `complete-generation (units uint)`
Complete generation and receive time-based bonus.
- Bonus calculated based on duration
- Returns units to storage

#### `store-energy (units uint) (hours uint)`
Store energy for future use.
- Locks units for specified duration
- Sets discharge time based on blocks

#### `discharge-storage ()`
Release stored energy back to available storage.
- Only available after discharge time
- Returns all stored units

#### `set-reserve-price (min-rate uint)` **[NEW]**
Set minimum acceptable rate for your energy.
- Establishes price floor for listings
- Protects against low-ball offers

#### `distribute-energy (recipients (list 10 {producer: principal, units: uint}))`
Send energy to multiple recipients in one transaction.
- Maximum 10 recipients per call
- Validates total units available

### Consumer Functions

#### `purchase-energy (producer principal) (units uint)`
Buy energy from a specific producer's listing.
- Pays listing rate plus grid fee
- Transfers energy to buyer's storage
- Awards producer credit

#### `subscribe-energy (producer principal) (units-per-block uint) (duration-blocks uint)` **[NEW]**
Set up recurring automatic energy delivery.
- Pays upfront for entire subscription
- Automatically delivers energy per block
- Expires after duration blocks

#### `report-peak-reduction (units-reduced uint)` **[NEW]**
Report reduced consumption during peak demand.
- Receives reward (rate / 10 per unit)
- Earns 5 producer credits
- Tracked per block height

### Read-Only Functions

#### Grid State
- `get-kwh-rate ()`: Current base rate
- `get-grid-fee ()`: Current transaction fee
- `get-settlement-ratio ()`: Grid buyback percentage
- `get-grid-capacity ()`: Maximum grid capacity
- `get-energy-in-grid ()`: Current grid load

#### Producer Information
- `get-producer-storage (producer principal)`: Available energy units
- `get-producer-earnings (producer principal)`: Accumulated earnings
- `get-energy-offer (producer principal)`: Active listing details
- `get-generation-status (producer principal)`: Current generation state
- `get-stored-energy (producer principal)`: Storage status and discharge time
- `get-producer-credits (producer principal)`: Earned credits
- `is-green-certified (producer principal)`: Certification status
- `get-reserve-price (producer principal)`: Minimum acceptable rate

#### Subscription & Demand
- `get-subscription (consumer principal) (producer principal)`: Subscription details
- `get-peak-demand (block uint)`: Peak demand data for specific block

## Error Codes

| Code | Error | Description |
|------|-------|-------------|
| u100 | `forbidden` | Action restricted to grid operator |
| u101 | `energy-deficit` | Insufficient energy units |
| u102 | `transfer-failed` | Transfer operation failed |
| u103 | `rate-invalid` | Invalid rate specified |
| u104 | `units-invalid` | Invalid unit amount |
| u105 | `fee-invalid` | Invalid fee/ratio (must be ≤100) |
| u106 | `settlement-failed` | Grid settlement failed |
| u107 | `same-producer` | Cannot trade with yourself |
| u108 | `capacity-exceeded` | Grid capacity exceeded |
| u109 | `grid-overload` | Cannot reduce capacity below current load |
| u110 | `generation-active` | Generation/storage not ready |
| u111 | `certification-absent` | Green certification required |
| u112 | `already-certified` | Already certified green |
| u113 | `incentive-failed` | Insufficient funds for incentive |
| u114 | `no-active-subscription` | No active subscription found |
| u115 | `invalid-duration` | Invalid subscription duration |

## Usage Examples

### For Producers

```clarity
;; List 1000 units at 120 per unit
(contract-call? .energyvault list-energy u1000 u120)

;; Set minimum acceptable price
(contract-call? .energyvault set-reserve-price u110)

;; Start generating 500 units
(contract-call? .energyvault start-generation u500)

;; Complete generation after some blocks
(contract-call? .energyvault complete-generation u500)

;; Sell excess to grid
(contract-call? .energyvault sell-to-grid u200)
```

### For Consumers

```clarity
;; Purchase 100 units from a producer
(contract-call? .energyvault purchase-energy 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7 u100)

;; Subscribe for recurring delivery (50 units/block for 1000 blocks)
(contract-call? .energyvault subscribe-energy 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7 u50 u1000)

;; Report peak demand reduction
(contract-call? .energyvault report-peak-reduction u75)
```

### For Grid Operator

```clarity
;; Adjust rates and fees
(contract-call? .energyvault adjust-kwh-rate u110)
(contract-call? .energyvault adjust-grid-fee u3)

;; Certify green energy producer
(contract-call? .energyvault certify-green 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7)
```

## Economic Model

### Transaction Flow
1. **Listing**: Producers list energy at their chosen rate
2. **Purchase**: Consumers pay (rate × units) + grid fee
3. **Settlement**: Grid operator receives fee, producer receives payment
4. **Credits**: Successful transactions earn producer credits

### Incentive Structure
- **Generation Bonus**: Time-based rewards for active generation
- **Green Certification**: 100 credits + incentive bonus
- **Peak Reduction**: Rewards for demand response participation
- **Producer Credits**: Earned through successful sales

### Fee Distribution
- Base transaction fee: 5% (configurable)
- Grid settlement: Producers receive 90% of base rate
- Remaining 10%: Grid operator maintenance

## Security Considerations

- Only grid operator can adjust system parameters
- Self-trading is prevented
- All transactions validate available balances
- Grid capacity limits prevent overload
- Time-locks prevent premature energy discharge
- Reserve prices protect producer interests

## Development

### Prerequisites
- Clarity CLI
- Stacks blockchain testnet/mainnet access

### Deployment
Deploy to Stacks blockchain using:
```bash
clarinet deploy
```

### Testing
Run comprehensive test suite:
```bash
clarinet test
```

## Future Enhancements

- [ ] Multi-token support for different energy types
- [ ] Dynamic pricing based on supply/demand
- [ ] Carbon credit integration
- [ ] Advanced analytics and reporting
- [ ] Mobile app integration
- [ ] IoT smart meter integration

## License

MIT License - See LICENSE file for details

## Contributing

Contributions welcome! Please submit pull requests or open issues for bugs and feature requests.
