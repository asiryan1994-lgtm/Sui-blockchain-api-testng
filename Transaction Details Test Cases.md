# SUI Transaction Details - Test Cases

## Overview

This document describes the test cases used to validate SUI Mainnet transaction details through GraphQL API.

## Test Cases

### TC-01: Status Code Validation
- Verify HTTP response status is 200 OK.
- Expected Result: Status code is 200.

### TC-02: Transaction Data Exists
- Verify transaction data is returned.
- Expected Result: Transaction object exists.

### TC-03: Transaction Digest Exists
- Verify transaction digest is present.
- Expected Result: Digest is not empty.

### TC-04: Transaction Status Validation
- Verify transaction execution status.
- Expected Result: Status is SUCCESS.

### TC-05: Sender Address Exists
- Verify sender address is returned.
- Expected Result: Sender address is present.

### TC-06: Gas Computation Cost Validation
- Verify computation cost is greater than zero.
- Expected Result: Valid positive number.

### TC-07: Gas Storage Cost Validation
- Verify storage cost is greater than zero.
- Expected Result: Valid positive number.

### TC-08: Gas Storage Rebate Validation
- Verify storage rebate is not negative.
- Expected Result: Zero or positive number.

## Testing Tool

Postman

## Network

SUI Mainnet
