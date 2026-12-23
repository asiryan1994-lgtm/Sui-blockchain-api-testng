# SUI Transaction Details API Testing

## Overview

This test verifies transaction details on the SUI Mainnet blockchain using GraphQL and Postman.

## API Configuration

- Method: POST
- Endpoint: https://graphql.mainnet.sui.io/graphql
- Content-Type: application/json

## GraphQL Query

{
  "query": "query { transaction(digest: \"81CZFZxTJwbiQgfgn3C18ykEht7dUnoqbqXvprpNdrKG\") { digest sender { address } effects { status gasEffects { gasSummary { computationCost storageCost storageRebate } } } } }"
}

## Data Fields Tested

- Transaction Digest
- Sender Address
- Transaction Status
- Computation Cost
- Storage Cost
- Storage Rebate

Testing Tool

Postman

Network

SUI Mainnet
