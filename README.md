# Multi-Sig Contract

A secure, M-of-N multi-signature smart contract requiring multiple owner approvals before executing transactions on-chain.

## Overview

This repository contains a smart contract implementation for a Multi-Signature (Multi-Sig) wallet/controller. Instead of relying on a single private key, transactions must be proposed by an owner and approved by a minimum threshold (`M`) of designated owners (`N`) before execution.

## Features

- **M-of-N Threshold Approval:** Configurable number of required confirmations (`numConfirmationsRequired`).
- **Transaction Lifecycle:** Submit, confirm, revoke confirmation, and execute transactions.
- **Owner Management:** Restricts critical actions strictly to authorized wallet owners.
- **Event Logging:** Emits events for deposits, submissions, confirmations, revocations, and executions.
