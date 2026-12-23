# SUI Transaction Details - Test Results

## Overview

This document contains the execution results of SUI Transaction Details API testing using Postman.

## Test Execution Summary

- Total Tests: 8
- Passed: 8
- Failed: 0
- Success Rate: 100%

## Test Results

| Test Case | Expected Result | Actual Result | Status |
|---|---|---|---|
| Status Code Validation | 200 OK | 200 OK | PASSED |
| Transaction Data Exists | Transaction object exists | Transaction object exists | PASSED |
| Transaction Digest Exists | Digest is present | Digest is present | PASSED |
| Transaction Status | SUCCESS | SUCCESS | PASSED |
| Sender Address Exists | Address is present | Address is present | PASSED |
| Gas Computation Cost | Positive number | 1000000 | PASSED |
| Gas Storage Cost | Positive number | 1976000 | PASSED |
| Gas Storage Rebate | Zero or positive | 978120 | PASSED |

## Conclusion

All 8 test cases passed successfully.

The SUI Mainnet GraphQL API returned valid transaction details, including transaction digest, sender address, execution status, and gas summary.

## Testing Tool

Postman

## Network

SUI Mainnet
