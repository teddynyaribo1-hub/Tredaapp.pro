<script>
    // 1. Setup your secret key and connection settings
    const DERIV_APP_ID = '1089'; // This is a free template testing ID provided by Deriv
    const socketUrl = `wss://://derivws.com{DERIV_APP_ID}`;
    const websocket = new WebSocket(socketUrl);

    // 2. Wake up the connection to Deriv
    websocket.onopen = function(evt) {
        console.log("Connected to the market server!");
        
        // Ask Deriv to send us continuous live ticks for the Volatility 50 Index
        const requestData = JSON.stringify({
            ticks: "R_50"
        });
        websocket.send(requestData);
    };

    // 3. Listen to the data sent back by Deriv
    websocket.onmessage = function(msg) {
        const data = JSON.parse(msg.data);
        
        // Check if the server sent us an updated stock price ticket
        if (data.tick) {
            const currentPrice = data.tick.quote;
            
            // Find our HTML price field and change the text instantly
            const priceDisplay = document.querySelector('.asset-price');
            priceDisplay.textContent = currentPrice + " USD";
            
            // Extract the very last digit of the price (e.g., if price is 245.83, last digit is 3)
            const priceString = currentPrice.toString();
            const lastDigit = priceString.charAt(priceString.length - 1);
            
            // Run our visual highlighting function below
            highlightActiveCircle(lastDigit);
        }
    };

    // 4. Make the number circles pulse and glow based on the live market
    function highlightActiveCircle(targetNumber) {
        // Find every circle element on our webpage
        const allCircles = document.querySelectorAll('.circle');
        
        allCircles.forEach((circle, index) => {
            // Remove the glowing style from last second's circle
            circle.classList.remove('highlight');
            
            // If this circle matches the exact last digit from the market, turn it blue!
            if (index.toString() === targetNumber) {
                circle.classList.add('highlight');
            }
        });
    }

    // 5. Connect the buttons to print alerts when clicked
    document.querySelector('.btn-over').addEventListener('click', () => {
        alert("Sending 'Over' contract request to Deriv servers...");
    });

    document.querySelector('.btn-under').addEventListener('click', () => {
        alert("Sending 'Under' contract request to Deriv servers...");
    });
</script>
