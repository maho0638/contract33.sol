# contract33.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

// Web3 Smart Contract on Base network
contract Contract33 {
    uint public value = 33;

    function getValue() public view returns (uint) {
        return value;
    }
}
