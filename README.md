# Flash-Loan-Receiver-Template
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

contract FlashLoanReceiver {
    address public lender;

    error NotLender();
    error LoanNotRepaid();

    constructor(address _lender) {
        lender = _lender;
    }

    function onFlashLoan(uint256 amount) external {
        if (msg.sender != lender) revert NotLender();

        // Execute arbitrage / logic here with the borrowed amount

        // Repay loan + fee (example 0.05% fee)
        uint256 fee = (amount * 5) / 10000;
        uint256 repayment = amount + fee;

        // In production, transfer repayment back to lender
        require(address(this).balance >= repayment, "Cannot repay");
    }
}
