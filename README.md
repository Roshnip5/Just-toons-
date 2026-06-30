<button id="connectWallet">🔗 Connect Wallet</button>

<p id="wallet">Wallet: Not Connected</p>
<p id="status"></p>

<script>
document.getElementById("connectWallet").onclick = async () => {
  if (!window.ethereum) {
    alert("Please install MetaMask!");
    return;
  }

  try {
    const accounts = await window.ethereum.request({
      method: "eth_requestAccounts"
    });

    const wallet = accounts[0];

    document.getElementById("wallet").innerHTML =
      "Wallet: " + wallet;

    // Demo: Har connected wallet ko WL dikhayega
    document.getElementById("status").innerHTML =
      "✅ Congratulations! You're Whitelisted 🎉";
    document.getElementById("status").style.color = "#00ff66";

  } catch (err) {
    console.log(err);
  }
};
</script>
