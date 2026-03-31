# Merkle-Proof-Whitelist-Mint
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/utils/cryptography/MerkleProof.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract WhitelistNFT is ERC721, Ownable {
    bytes32 public merkleRoot;
    uint256 public tokenCounter;
    uint256 public maxSupply = 1000;

    constructor() ERC721("WL Base NFT", "WBNFT") Ownable(msg.sender) {}

    function mintWithProof(bytes32[] calldata proof) public {
        require(tokenCounter < maxSupply, "Sold out");
        require(MerkleProof.verify(proof, merkleRoot, keccak256(abi.encodePacked(msg.sender))), "Not whitelisted");
        
        tokenCounter++;
        _safeMint(msg.sender, tokenCounter);
    }

    function setMerkleRoot(bytes32 _merkleRoot) public onlyOwner {
        merkleRoot = _merkleRoot;
    }
}
