# templine
<visualization>
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-950 text-white min-h-screen p-6">
  <div class="max-w-2xl mx-auto">
    <!-- Header -->
    <div class="text-center mb-8">
      <h1 class="text-3xl font-bold text-purple-400">📱 TempLine</h1>
      <p class="text-gray-400 mt-1 text-sm">Virtual SMS Number Generator — Powered by SMSPool</p>
    </div>

    <!-- API Key Input -->
    <div class="bg-gray-900 rounded-xl p-5 mb-5 border border-gray-800">
      <label class="block text-xs text-gray-400 mb-2 uppercase tracking-widest">SMSPool API Key</label>
      <div class="flex gap-2">
        <input id="apiKey" type="password" placeholder="Paste your SMSPool API key here..."
          class="flex-1 bg-gray-800 text-white rounded-lg px-4 py-2 text-sm border border-gray-700 focus:outline-none focus:border-purple-500" />
        <button onclick="saveKey()" class="bg-purple-600 hover:bg-purple-700 text-white px-4 py-2 rounded-lg text-sm font-semibold transition">Save</button>
      </div>
      <p id="keyStatus" class="text-xs mt-2 text-gray-500"></p>
    </div>

    <!-- Service + Country -->
    <div class="bg-gray-900 rounded-xl p-5 mb-5 border border-gray-800">
      <div class="grid grid-cols-2 gap-4 mb-4">
        <div>
          <label class="block text-xs text-gray-400 mb-2 uppercase tracking-widest">Service</label>
          <select id="service" class="w-full bg-gray-800 text-white rounded-lg px-3 py-2 text-sm border border-gray-700 focus:outline-none focus:border-purple-500">
            <option value="discord">Discord</option>
            <option value="telegram">Telegram</option>
            <option value="google">Google</option>
            <option value="twitter">Twitter / X</option>
            <option value="instagram">Instagram</option>
            <option value="tiktok">TikTok</option>
            <option value="whatsapp">WhatsApp</option>
            <option value="uber">Uber</option>
            <option value="paypal">PayPal</option>
          </select>
        </div>
        <div>
          <label class="block text-xs text-gray-400 mb-2 uppercase tracking-widest">Country</label>
          <select id="country" class="w-full bg-gray-800 text-white rounded-lg px-3 py-2 text-sm border border-gray-700 focus:outline-none focus:border-purple-500">
            <option value="US">🇺🇸 United States</option>
            <option value="GB">🇬🇧 United Kingdom</option>
            <option value="CA">🇨🇦 Canada</option>
            <option value="AU">🇦🇺 Australia</option>
            <option value="FR">🇫🇷 France</option>
            <option value="DE">🇩🇪 Germany</option>
          </select>
        </div>
      </div>
      <button onclick="requestNumber()" id="requestBtn"
        class="w-full bg-purple-600 hover:bg-purple-700 text-white py-3 rounded-lg font-bold text-sm transition">
        🔢 Request Virtual Number
      </button>
    </div>

    <!-- Number Display -->
    <div id="numberBox" class="hidden bg-gray-900 rounded-xl p-5 mb-5 border border-purple-700">
      <div class="flex justify-between items-center mb-3">
        <span class="text-xs text-purple-400 uppercase tracking-widest font-semibold">Your Temp Number</span>
        <span id="orderBadge" class="text-xs bg-purple-900 text-purple-300 px-2 py-1 rounded-full">Order Active</span>
      </div>
      <div class="flex items-center gap-3">
        <span id="phoneNumber" class="text-2xl font-mono font-bold text-white tracking-wider"></span>
        <button onclick="copyNumber()" class="text-xs bg-gray-700 hover:bg-gray-600 px-3 py-1 rounded-lg transition">📋 Copy</button>
      </div>
      <p class="text-xs text-gray-500 mt-2">Use this number on your target service, then click <strong>Check for SMS</strong> below.</p>
    </div>

    <!-- SMS Checker -->
    <div id="smsBox" class="hidden bg-gray-900 rounded-xl p-5 mb-5 border border-gray-800">
      <div class="flex justify-between items-center mb-3">
        <span class="text-xs text-gray-400 uppercase tracking-widest">Incoming SMS</span>
        <button onclick="checkSMS()" class="text-xs bg-green-700 hover:bg-green-600 px-3 py-2 rounded-lg font-semibold transition">🔄 Check for SMS</button>
      </div>
      <div id="smsResult" class="bg-gray-800 rounded-lg p-4 text-sm text-gray-300 min-h-16">
        Waiting for SMS... Enter the number above into your service, then check here.
      </div>
    </div>

    <!-- Free Numbers Section -->
    <div class="bg-gray-900 rounded-xl p-5 border border-gray-800">
      <div class="flex justify-between items-center mb-3">
        <span class="text-xs text-gray-400 uppercase tracking-widest">🆓 Free Public Numbers</span>
        <span class="text-xs text-yellow-500">No API key needed</span>
      </div>
      <p class="text-xs text-gray-500 mb-3">These are shared public numbers — anyone can see the SMS. Good for quick tests.</p>
      <div class="grid grid-cols-1 gap-2">
        <a href="https://receive-smss.com" target="_blank" class="flex justify-between items-center bg-gray-800 hover:bg-gray-700 rounded-lg px-4 py-3 transition">
          <span class="text-sm font-medium">receive-smss.com</span>
          <span class="text-xs text-green-400">🟢 Free</span>
        </a>
        <a href="https://www.receivesms.co" target="_blank" class="flex justify-between items-center bg-gray-800 hover:bg-gray-700 rounded-lg px-4 py-3 transition">
          <span class="text-sm font-medium">receivesms.co</span>
          <span class="text-xs text-green-400">🟢 Free</span>
        </a>
        <a href="https://www.textverified.com/free" target="_blank" class="flex justify-between items-center bg-gray-800 hover:bg-gray-700 rounded-lg px-4 py-3 transition">
          <span class="text-sm font-medium">textverified.com/free</span>
          <span class="text-xs text-green-400">🟢 Free (Non-VoIP)</span>
        </a>
      </div>
    </div>

    <p class="text-center text-xs text-gray-600 mt-6">TempLine • Built with SMSPool API</p>
  </div>

  <script>
    let currentOrderId = null;
    let currentNumber = null;

    function saveKey() {
      const key = document.getElementById('apiKey').value.trim();
      if (!key) return;
      localStorage.setItem('smspool_key', key);
      document.getElementById('keyStatus').textContent = '✅ API key saved to browser storage.';
      document.getElementById('keyStatus').className = 'text-xs mt-2 text-green-400';
    }

    function getKey() {
      const stored = localStorage.getItem('smspool_key');
      const input = document.getElementById('apiKey').value.trim();
      return input || stored || '';
    }

    async function requestNumber() {
      const key = getKey();
      if (!key) {
        alert('Please enter your SMSPool API key first.');
        return;
      }
      const service = document.getElementById('service').value;
      const country = document.getElementById('country').value;
      const btn = document.getElementById('requestBtn');
      btn.textContent = '⏳ Requesting...';
      btn.disabled = true;

      try {
        const res = await fetch(`https://api.smspool.net/purchase/sms?key=${key}&service=${service}&country=${country}`, {
          method: 'POST'
        });
        const data = await res.json();
        if (data.number) {
          currentNumber = data.number;
          currentOrderId = data.order_id;
          document.getElementById('phoneNumber').textContent = '+' + data.number;
          document.getElementById('numberBox').classList.remove('hidden');
          document.getElementById('smsBox').classList.remove('hidden');
        } else {
          alert('Error: ' + (data.message || 'Could not get a number. Check your API key and credits.'));
        }
      } catch (e) {
        alert('Request failed. Check your API key or try a free number below.');
      }
      btn.textContent = '🔢 Request Virtual Number';
      btn.disabled = false;
    }

    async function checkSMS() {
      const key = getKey();
      if (!currentOrderId) return;
      const res = document.getElementById('smsResult');
      res.textContent = '🔄 Checking...';
      try {
        const response = await fetch(`https://api.smspool.net/sms/check?key=${key}&orderid=${currentOrderId}`, {
          method: 'POST'
        });
        const data = await response.json();
        if (data.sms) {
          res.innerHTML = `<span class="text-green-400 font-bold text-lg">✅ Code Received!</span><br><span class="text-white text-xl font-mono mt-2 block">${data.sms}</span><br><span class="text-gray-400 text-xs">Full message: ${data.full_sms || data.sms}</span>`;
        } else {
          res.textContent = '⏳ No SMS yet. Try again in a few seconds after entering the number on your service.';
        }
      } catch (e) {
        res.textContent = 'Check failed. Verify your API key.';
      }
    }

    function copyNumber() {
      if (currentNumber) {
        navigator.clipboard.writeText('+' + currentNumber);
        alert('Number copied!');
      }
    }

    // Load saved key on startup
    window.addEventListener('load', () => {
      const saved = localStorage.getItem('smspool_key');
      if (saved) {
        document.getElementById('apiKey').value = saved;
        document.getElementById('keyStatus').textContent = '✅ API key loaded from storage.';
        document.getElementById('keyStatus').className = 'text-xs mt-2 text-green-400';
      }
    });

    function notifyResize() {
      window.parent.postMessage({ type: 'visualization-resize', height: document.body.scrollHeight }, '*');
    }
    window.addEventListener('load', notifyResize);
    new ResizeObserver(notifyResize).observe(document.body);
  </script>
</body>
</html>
</visualization>
