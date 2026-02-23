# Blockchain Implementation

A simple blockchain implementation in Python with a Flask-based REST API. This project demonstrates the fundamental concepts of blockchain technology including proof-of-work consensus, transaction management, and distributed node networking.

## Features

- **Blockchain Core**: Basic blockchain data structure with block creation and chaining
- **Proof of Work**: Mining algorithm requiring 4 leading zeros in hash
- **Transaction Management**: Create and store transactions in blocks
- **Distributed Nodes**: Register and communicate with multiple nodes
- **Consensus Algorithm**: Resolve conflicts by adopting the longest valid chain
- **REST API**: Full HTTP API for interacting with the blockchain

## Requirements

- Python 3.6+
- Flask

## Installation

1. Clone or download this repository

2. Install dependencies:
```bash
pip install flask
```

## Usage

### Starting a Node

Run the blockchain node on the default port (5050):

```bash
python blockchain.py
```

To run multiple nodes on different ports:

```bash
python blockchain.py  # Terminal 1 (port 5050)
# Modify the port in the code or use environment variables for additional nodes
```

## API Endpoints

### 1. Mine a Block

**Endpoint**: `GET /mine`

Mines a new block by finding a valid proof-of-work and adds a mining reward transaction.

**Example**:
```bash
curl http://localhost:5050/mine
```

**Response**:
```json
{
  "message": "New Block Forged",
  "index": 2,
  "transactions": [...],
  "proof": 35293,
  "previous_hash": "abc123..."
}
```

### 2. Create a New Transaction

**Endpoint**: `POST /transactions/new`

Creates a new transaction to be added to the next mined block.

**Example**:
```bash
curl -X POST http://localhost:5050/transactions/new \
  -H "Content-Type: application/json" \
  -d '{
    "sender": "address1",
    "recipient": "address2",
    "amount": 5
  }'
```

**Response**:
```json
{
  "message": "Transaction will be added to Block 3"
}
```

### 3. View the Full Chain

**Endpoint**: `GET /chain`

Returns the complete blockchain and its length.

**Example**:
```bash
curl http://localhost:5050/chain
```

**Response**:
```json
{
  "chain": [...],
  "length": 2
}
```

### 4. Register Nodes

**Endpoint**: `POST /nodes/register`

Registers new nodes in the network for consensus.

**Example**:
```bash
curl -X POST http://localhost:5050/nodes/register \
  -H "Content-Type: application/json" \
  -d '{
    "nodes": ["http://192.168.1.100:5050", "http://192.168.1.101:5050"]
  }'
```

**Response**:
```json
{
  "message": "New nodes have been added",
  "total_nodes": ["192.168.1.100:5050", "192.168.1.101:5050"]
}
```

### 5. Consensus Algorithm

**Endpoint**: `GET /nodes/resolve`

Resolves conflicts between nodes by replacing the chain with the longest valid chain in the network.

**Example**:
```bash
curl http://localhost:5050/nodes/resolve
```

**Response**:
```json
{
  "message": "Our chain was replaced",
  "new_chain": [...]
}
```

## How It Works

### Blockchain Structure

Each block contains:
- `index`: Position in the chain
- `timestamp`: When the block was created
- `transactions`: List of transactions in the block
- `proof`: The proof-of-work value
- `previous_hash`: Hash of the previous block

### Proof of Work

The mining algorithm finds a number (proof) such that when hashed with the previous proof, the resulting hash contains 4 leading zeros. This computational difficulty secures the blockchain.

### Consensus

When conflicts arise between nodes, the network resolves them by accepting the longest valid chain. This ensures all nodes eventually agree on a single version of the blockchain.

## Example Workflow

1. Start the node:
```bash
python blockchain.py
```

2. Create a transaction:
```bash
curl -X POST http://localhost:5050/transactions/new \
  -H "Content-Type: application/json" \
  -d '{"sender": "Alice", "recipient": "Bob", "amount": 10}'
```

3. Mine a block:
```bash
curl http://localhost:5050/mine
```

4. View the blockchain:
```bash
curl http://localhost:5050/chain
```

## Project Structure

```
.
├── blockchain.py       # Main blockchain implementation and Flask API
└── README.md          # This file
```

## Future Enhancements

- Add wallet functionality with public/private key pairs
- Implement transaction signatures
- Add peer-to-peer node discovery
- Create a web interface
- Implement transaction fees
- Add smart contract functionality

## License

This project is for educational purposes.

## Acknowledgments

Based on concepts from distributed systems and blockchain technology fundamentals.
