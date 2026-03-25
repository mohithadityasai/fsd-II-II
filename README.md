// fsd-II-II
//Stock market dashboard
<!DOCTYPE html>
<html>

<head>
  <title>My Stock Page</title>

  <style>
    body {
      background-color: #f0f0f0;
      font-family: Arial;
    }

    h1 {
      color: darkgreen;
      text-align: center;
    }

    .stockbox {
      background-color: white;
      border: 2px solid black;
      padding: 10px;
      margin: 10px;
      width: 300px;
    }

    .up {
      color: green;
    }

    .down {
      color: red;
    }

    table {
      border-collapse: collapse;
      width: 90%;
      margin: 20px auto;
      background-color: white;
    }

    table, th, td {
      border: 1px solid black;
    }

    th {
      background-color: darkgreen;
      color: white;
      padding: 8px;
    }

    td {
      padding: 8px;
      text-align: center;
    }

    button {
      background-color: green;
      color: white;
      padding: 8px 15px;
      border: none;
      cursor: pointer;
      font-size: 15px;
      margin-top: 10px;
    }

    button:hover {
      background-color: darkgreen;
    }

    #myinput {
      padding: 6px;
      font-size: 15px;
      width: 200px;
    }

    .searcharea {
      text-align: center;
      margin: 15px;
    }

    #result {
      text-align: center;
      font-size: 18px;
      margin-top: 10px;
    }

    .topbar {
      background-color: darkgreen;
      color: white;
      padding: 10px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .topbar span {
      font-size: 13px;
    }
  </style>
</head>

<body>
  <div class="topbar">
    <b>📈 StockWatch</b>
    <span id="theclock">Loading time...</span>
  </div>

  <h1>Stock Market Prices</h1>

  <p style="text-align:center; color:gray; font-size:14px;">
    These prices update every 5 seconds (not real prices hehe)
  </p>
  <div class="searcharea">
    <input type="text" id="myinput" placeholder="Type stock name like AAPL" />
    <button onclick="searchStock()">Search</button>
    <div id="result"></div>
  </div>

  <table>
    <tr>
      <th>Company</th>
      <th>Symbol</th>
      <th>Price ($)</th>
      <th>Change</th>
      <th>% Change</th>
    </tr>

    <tr>
      <td>Apple</td>
      <td>AAPL</td>
      <td id="price-AAPL">182.50</td>
      <td id="change-AAPL" class="up">+1.20</td>
      <td id="pct-AAPL" class="up">+0.66%</td>
    </tr>

    <tr>
      <td>Google</td>
      <td>GOOGL</td>
      <td id="price-GOOGL">141.75</td>
      <td id="change-GOOGL" class="down">-0.85</td>
      <td id="pct-GOOGL" class="down">-0.60%</td>
    </tr>

    <tr>
      <td>Microsoft</td>
      <td>MSFT</td>
      <td id="price-MSFT">378.20</td>
      <td id="change-MSFT" class="up">+2.10</td>
      <td id="pct-MSFT" class="up">+0.56%</td>
    </tr>

    <tr>
      <td>Tesla</td>
      <td>TSLA</td>
      <td id="price-TSLA">195.30</td>
      <td id="change-TSLA" class="down">-3.40</td>
      <td id="pct-TSLA" class="down">-1.71%</td>
    </tr>

    <tr>
      <td>Amazon</td>
      <td>AMZN</td>
      <td id="price-AMZN">178.90</td>
      <td id="change-AMZN" class="up">+0.60</td>
      <td id="pct-AMZN" class="up">+0.34%</td>
    </tr>

    <tr>
      <td>Meta</td>
      <td>META</td>
      <td id="price-META">501.10</td>
      <td id="change-META" class="up">+5.30</td>
      <td id="pct-META" class="up">+1.07%</td>
    </tr>

  </table>

  <br>
  <div style="display:flex; flex-wrap:wrap; justify-content:center;">

    <div class="stockbox">
      <b>Market Status</b><br><br>
      <span style="color:green;">● OPEN</span><br>
      NYSE &amp; NASDAQ are open
    </div>

    <div class="stockbox">
      <b>Top Gainer Today</b><br><br>
      META &nbsp; <span class="up">+5.30 (+1.07%)</span>
    </div>

    <div class="stockbox">
      <b>Top Loser Today</b><br><br>
      TSLA &nbsp; <span class="down">-3.40 (-1.71%)</span>
    </div>

  </div>

  <br>
  <p style="text-align:center; font-size:12px; color:gray;">
    made by me &nbsp;|&nbsp; prices are fake &nbsp;|&nbsp; not financial advice!!
  </p>


  <script>

    function showTime() {
      var now = new Date();
      var hours = now.getHours();
      var minutes = now.getMinutes();
      var seconds = now.getSeconds();

      if (minutes < 10) { minutes = "0" + minutes; }
      if (seconds < 10) { seconds = "0" + seconds; }

      document.getElementById("theclock").innerHTML = "🕐 " + hours + ":" + minutes + ":" + seconds;
    }

    setInterval(showTime, 1000);
    showTime();

    var stocks = {
      "AAPL": 182.50,
      "GOOGL": 141.75,
      "MSFT": 378.20,
      "TSLA": 195.30,
      "AMZN": 178.90,
      "META": 501.10
    };

    function updatePrices() {
      for (var symbol in stocks) {

        var oldPrice = stocks[symbol];

        var randomChange = (Math.random() * 4 - 2);
        randomChange = Math.round(randomChange * 100) / 100;

        var newPrice = oldPrice + randomChange;
        newPrice = Math.round(newPrice * 100) / 100;

        stocks[symbol] = newPrice;

        var pct = (randomChange / oldPrice) * 100;
        pct = Math.round(pct * 100) / 100;

        document.getElementById("price-" + symbol).innerHTML = newPrice.toFixed(2);

        var changeCell = document.getElementById("change-" + symbol);
        var pctCell = document.getElementById("pct-" + symbol);

        if (randomChange >= 0) {
          changeCell.innerHTML = "+" + randomChange.toFixed(2);
          changeCell.className = "up";
          pctCell.innerHTML = "+" + pct.toFixed(2) + "%";
          pctCell.className = "up";
        } else {
          changeCell.innerHTML = randomChange.toFixed(2);
          changeCell.className = "down";
          pctCell.innerHTML = pct.toFixed(2) + "%";
          pctCell.className = "down";
        }
      }
    }
    setInterval(updatePrices, 5000);

    function searchStock() {
      var typed = document.getElementById("myinput").value.toUpperCase();
      var resultDiv = document.getElementById("result");

      if (stocks[typed] != undefined) {
        var price = stocks[typed];
        resultDiv.innerHTML = "✅ <b>" + typed + "</b> is currently at $" + price.toFixed(2);
        resultDiv.style.color = "darkgreen";
      } else {
        resultDiv.innerHTML = "❌ Stock not found. Try: AAPL, GOOGL, MSFT, TSLA, AMZN, META";
        resultDiv.style.color = "red";
      }
    }
    document.getElementById("myinput").addEventListener("keyup", function(e) {
      if (e.key === "Enter") {
        searchStock();
      }
    });

  </script>

</body>
<head>
    <title>Stock Dashboard</title>
    <style>
        body {
            font-family: Arial;
            background-color: #f2f2f2;
            margin: 0;
            padding: 0;
        }

        header {
            background-color: #333;
            color: white;
            padding: 15px;
            text-align: center;
        }

        .container {
            padding: 20px;
        }

        .card {
            background-color: white;
            padding: 15px;
            margin: 10px 0;
            border-radius: 8px;
            box-shadow: 0 0 5px rgba(0,0,0,0.1);
        }

        button {
            padding: 10px;
            background-color: #4CAF50;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background-color: #45a049;
        }
    </style>
</head>
<body>
<div class="container">

    <div class="card">
        <h2>Stock: Apple</h2>
        <p>Price: $150</p>
        <p>Change: +2%</p>
        <button onclick="alert('More details coming soon!')">View More</button>
    </div>

    <div class="card">
        <h2>Stock: Google</h2>
        <p>Price: $2800</p>
        <p>Change: -1.2%</p>
        <button onclick="alert('More details coming soon!')">View More</button>
    </div>

    <div class="card">
        <h2>Stock: Amazon</h2>
        <p>Price: $3400</p>
        <p>Change: +0.5%</p>
        <button onclick="alert('More details coming soon!')">View More</button>
    </div>

</div>
</body>
</html>
