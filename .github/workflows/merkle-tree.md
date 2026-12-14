# Merkle Tree
Hash tree summarizing transactions.
- Leaves: tx hashes
- Parents: hash of child hashes
- Root stored in block header
- Enables O(log n) proof of inclusion
