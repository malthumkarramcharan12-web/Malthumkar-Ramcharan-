
from flask import Flask, render_template, request, redirect
from players import players

app = Flask(__name__)

current_index = 0

teams = {
    "Team A": {"budget": 100, "players": []},
    "Team B": {"budget": 100, "players": []}
}

@app.route('/')
def index():
    global current_index
    current_player = players[current_index]
    return render_template("index.html", player=current_player, teams=teams)

@app.route('/bid', methods=['POST'])
def bid():
    global current_index

    team = request.form['team']
    amount = int(request.form['amount'])
    player = players[current_index]

    if amount > player["base_price"] and teams[team]["budget"] >= amount:
        teams[team]["budget"] -= amount
        teams[team]["players"].append(player["name"])

        current_index += 1

    return redirect('/')

@app.route('/next')
def next_player():
    global current_index
    current_index += 1
    return redirect('/')

if __name__ == '__main__':
    app.run(debug=True)


players = [
    {"name": "Virat Kohli", "base_price": 20},
    {"name": "MS Dhoni", "base_price": 15},
    {"name": "Rohit Sharma", "base_price": 18},
    {"name": "Hardik Pandya", "base_price": 16},
    {"name": "Jasprit Bumrah", "base_price": 17}
]
<!DOCTYPE html>
<html>
<head>
    <title>IPL Auction Game</title>
    <link rel="stylesheet" href="/static/style.css">
</head>
<body>

<h1>🏏 IPL Auction Game</h1>
<h3>Created by RAMCHARAN</h3>

<h2>Current Player:</h2>
<p><b>{{ player.name }}</b> (Base Price: {{ player.base_price }})</p>

<form action="/bid" method="POST">
    <select name="team">
        {% for team in teams %}
        <option value="{{ team }}">{{ team }}</option>
        {% endfor %}
    </select>

    <input type="number" name="amount" placeholder="Enter bid" required>
    <button type="submit">Place Bid</button>
</form>

<a href="/next"><button>Skip Player</button></a>

<h2>Teams</h2>
{% for team, data in teams.items() %}
    <h3>{{ team }} (Budget: {{ data.budget }})</h3>
    <ul>
        {% for p in data.players %}
        <li>{{ p }}</li>
        {% endfor %}
    </ul>
{% endfor %}

</body>
</html>
<!DOCTYPE html>
<html>
<head>
    <title>IPL Auction Game</title>
    <link rel="stylesheet" href="/static/style.css">
</head>
<body>

<h1>🏏 IPL Auction Game</h1>
<h3>Created by RAMCHARAN</h3>

<h2>Current Player:</h2>
<p><b>{{ player.name }}</b> (Base Price: {{ player.base_price }})</p>

<form action="/bid" method="POST">
    <select name="team">
        {% for team in teams %}
        <option value="{{ team }}">{{ team }}</option>
        {% endfor %}
    </select>

    <input type="number" name="amount" placeholder="Enter bid" required>
    <button type="submit">Place Bid</button>
</form>

<a href="/next"><button>Skip Player</button></a>

<h2>Teams</h2>
{% for team, data in teams.items() %}
    <h3>{{ team }} (Budget: {{ data.budget }})</h3>
    <ul>
        {% for p in data.players %}
        <li>{{ p }}</li>
        {% endfor %}
    </ul>
{% endfor %}

</body>
</html>
body {
    font-family: Arial;
    text-align: center;
    background-color: #f5f5f5;
}

h1 {
    color: #2c3e50;
}

button {
    padding: 10px;
    margin: 10px;
    cursor: pointer;
}






