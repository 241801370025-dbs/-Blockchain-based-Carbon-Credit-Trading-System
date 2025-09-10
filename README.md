# -Blockchain-based-Carbon-Credit-Trading-System
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

contract CarbonCredits {
    struct Entity {
        string name;
        bool verified;
    }

    struct Credit {
        uint256 id;
        address issuer;
        address owner;
        uint256 amount; // in metric tons CO2e
        uint256 expiryTimestamp;
        bool redeemed;
    }

    uint256 private _creditIdCounter;
    mapping(address => Entity) public entities;
    mapping(uint256 => Credit) public credits;

    event EntityVerified(address indexed entity, string name);
    event CreditIssued(uint256 indexed creditId, address indexed issuer, address indexed owner, uint256 amount, uint256 expiry);
    event CreditTransferred(uint256 indexed creditId, address indexed from, address indexed to);
    event CreditRedeemed(uint256 indexed creditId, address indexed owner);

    modifier onlyVerified() {
        require(entities[msg.sender].verified, "Not verified");
        _;
    }

    // Register entity (for demo, verification simply requires owner approval)
    address public owner;
    constructor() {
        owner = msg.sender;
    }
    modifier onlyOwner() {
        require(msg.sender == owner, "Only owner");
        _;
    }
    function registerEntity(address entityAddress, string memory name) external onlyOwner {
        entities[entityAddress] = Entity(name, true);
        emit EntityVerified(entityAddress, name);
    }

    // Issue new carbon credits
    function issueCredit(address to, uint256 amount, uint256 expiryTimestamp) external onlyVerified returns (uint256) {
        require(expiryTimestamp > block.timestamp, "Expiry in past");
        _creditIdCounter++;
        credits[_creditIdCounter] = Credit(_creditIdCounter, msg.sender, to, amount, expiryTimestamp, false);
        emit CreditIssued(_creditIdCounter, msg.sender, to, amount, expiryTimestamp);
        return _creditIdCounter;
    }

    // Transfer credits to another entity
    function transferCredit(uint256 creditId, address to) external {
        Credit storage c = credits[creditId];
        require(msg.sender == c.owner, "Not owner");
        require(!c.redeemed, "Already redeemed");
        c.owner = to;
        emit CreditTransferred(creditId, msg.sender, to);
    }

    // Redeem credit (mark as used)
    function redeemCredit(uint256 creditId) external {
        Credit storage c = credits[creditId];
        require(msg.sender == c.owner, "Not owner");
        require(!c.redeemed, "Already redeemed");
        require(block.timestamp <= c.expiryTimestamp, "Credit expired");
        c.redeemed = true;
        emit CreditRedeemed(creditId, msg.sender);
    }

    // View credit details
    function getCredit(uint256 creditId) external view returns (Credit memory) {
        return credits[creditId];
    }
}
