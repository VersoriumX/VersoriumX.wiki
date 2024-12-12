// Import Web3
import Web3 from 'web3';

// Initialize Web3
const web3 = new Web3(window.ethereum);

// Request account access
async function connectWallet() {
    try {
        await window.ethereum.request({ method: 'eth_requestAccounts' });
        const accounts = await web3.eth.getAccounts();
        console.log('Connected account:', accounts[0]);
        return accounts[0]; // Your wallet address
    } catch (error) {
        console.error('User  denied account access:', error);
    }
}

// Function to send a transaction
async function sendTransaction(toAddress, amount) {
    const fromAddress = await connectWallet();
    const transactionParameters = {
        to: toAddress, // 0x608cfC1575b56a82a352f14d61be100FA9709D75
        from: fromAddress, // 0xb4423b2a11afda5565856ffd6476c7f1ceb1a7f2
        value: web3.utils.toHex(web3.utils.toWei(amount, 'ether')), // 1960000000000000000000000
    };

    try {
        const txHash = await window.ethereum.request({
            method: 'eth_sendTransaction',
            params: [transactionParameters],
        });
        console.log('Transaction sent with hash:', txHash);
    } catch (error) {
        console.error('Transaction failed:', error);
    }
}