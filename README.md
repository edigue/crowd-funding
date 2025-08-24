# Crowd Funding Smart Contract

A comprehensive crowdfunding smart contract built on the Stacks blockchain using Clarity. This contract enables decentralized fundraising with advanced features for campaign management, platform administration, and community engagement.

## Features

### 🚀 Core Functionality

- **Campaign Creation**: Set funding goals and deadlines
- **STX Contributions**: Secure blockchain-based funding
- **Automatic Fund Distribution**: Claim funds when goals are met
- **Refund System**: Automatic refunds for failed campaigns

### ⚙️ Platform Management

- **Configurable Fees**: Platform monetization with percentage-based fees
- **Minimum Contributions**: Set minimum contribution thresholds
- **Admin Controls**: Owner-only platform configuration
- **Real-time Statistics**: Track campaign performance and metrics

### 📊 Advanced Features

- **Milestones**: Project progress tracking with completion status
- **Campaign Updates**: Owner announcements and progress reports
- **Community Reporting**: Report suspicious or fraudulent campaigns
- **Contributor Analytics**: Detailed statistics and insights

## Smart Contract Functions

### Core Functions

- `create-campaign(goal, deadline)` - Create a new crowdfunding campaign
- `contribute(campaign-id, amount)` - Contribute STX to a campaign
- `claim-funds(campaign-id)` - Claim funds for successful campaigns
- `refund(campaign-id)` - Get refund from failed campaigns

### Read-Only Functions

- `get-campaign-details(campaign-id)` - Get campaign information
- `get-campaign-progress(campaign-id)` - Calculate funding progress
- `get-campaign-time-left(campaign-id)` - Time remaining until deadline
- `is-campaign-successful(campaign-id)` - Check if campaign met its goal

### Management Functions

- `update-minimum-contribution(amount)` - Set minimum contribution (owner only)
- `update-platform-fee(percentage)` - Set platform fee (owner only)
- `add-campaign-milestone(...)` - Add project milestone (campaign owner only)
- `post-campaign-update(...)` - Post campaign update (campaign owner only)

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Clarity development environment
- [Stacks CLI](https://docs.stacks.co/docs/cli) - Stacks blockchain CLI

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/edigue/crowd-funding.git
   cd crowd-funding
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Run tests:
   ```bash
   clarinet test
   ```

### Deployment

1. Check contract syntax:

   ```bash
   clarinet check
   ```

2. Deploy to devnet:
   ```bash
   clarinet deploy --devnet
   ```

## Contract Architecture

### Data Structures

- **Campaigns**: Core campaign information (owner, goal, raised, deadline, claimed)
- **Contributions**: Individual contributor amounts per campaign
- **Campaign Stats**: Analytics data (contributors, averages, largest contribution)
- **Milestones**: Project progress markers with completion tracking
- **Updates**: Campaign announcements and progress reports
- **Reports**: Community-driven campaign reporting system

### Error Codes

- `u100` - Owner only operation
- `u101` - Campaign not found
- `u102` - Already exists
- `u103` - Invalid amount
- `u104` - Deadline passed
- `u105` - Goal not reached
- `u106` - Already claimed
- `u107` - Transfer failed
- `u108` - Campaign still active
- `u109` - Below minimum contribution
- `u110` - Already reported
- `u111` - Milestone not found

## Usage Examples

### Create a Campaign

```clarity
;; Create campaign with 1000 STX goal, deadline at block 1000
(contract-call? .crowd_fund create-campaign u1000000000 u1000)
```

### Contribute to Campaign

```clarity
;; Contribute 10 STX to campaign #0
(contract-call? .crowd_fund contribute u0 u10000000)
```

### Check Campaign Progress

```clarity
;; Get progress percentage for campaign #0
(contract-call? .crowd_fund get-campaign-progress u0)
```

## Security Features

- **Owner Verification**: Critical functions protected with owner-only assertions
- **Input Validation**: All user inputs validated for security
- **Secure Transfers**: STX transfers use `as-contract` pattern
- **Deadline Enforcement**: Time-based validations prevent abuse
- **Double-spending Prevention**: Contribution tracking prevents exploits

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Testing

Run the test suite:

```bash
clarinet test
```

Tests cover:

- Campaign creation and validation
- Contribution mechanics
- Fund claiming and refunds
- Platform administration
- Edge cases and error conditions

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Roadmap

- [ ] Integration with Stacks Web3 providers
- [ ] Frontend dApp interface
- [ ] Advanced analytics dashboard
- [ ] Multi-token support beyond STX
- [ ] Governance token integration
- [ ] Mobile app support

## Support

For questions or support, please:

- Open an issue on GitHub
- Join our [Discord community](#)
- Check the [documentation](#)

---

Built with ❤️ on the Stacks blockchain
