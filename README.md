# BalanceChecker.sol
BalanceChecker.sol
pragma solidity ^0.8.20;
contract BalanceChecker {
    function getBalance(address _addr) public view returns(uint) {
        return _addr.balance;
    }
}
