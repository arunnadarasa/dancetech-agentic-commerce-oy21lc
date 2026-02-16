# DanceTech Agentic Commerce Skill

## Setup Instructions

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create a Privy wallet:
   ```bash
   node createWallet.js
   ```
   *(Requires `PRIVY_APP_ID` and `PRIVY_APP_SECRET` environment variables)*

3. Set your wallet address in `.env`:
   ```bash
   echo "WALLET_ADDRESS=your_wallet_address_here" >> .env
   ```

4. Start the service:
   ```bash
   npm start
   ```

The server will run on port 3000 by default.