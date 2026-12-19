# python.guess-game
import webbrowser
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

PORT = 8000

# The web page. Python sends this to the browser, and the JavaScript
# inside it runs the game right in the browser.
PAGE = """<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Guess the Number</title>
  <style>
    body { font-family: Arial, sans-serif; background: #1e1e2e; color: #fff;
           display: flex; justify-content: center; padding-top: 60px; margin: 0; }
    .box { background: #2b2b40; padding: 30px 40px; border-radius: 16px;
           text-align: center; width: 320px; }
    h1 { margin-top: 0; }
    .msg { font-size: 20px; color: #ffd166; min-height: 60px; margin: 15px 0; }
    input { font-size: 18px; padding: 10px; border-radius: 8px; border: none;
            width: 100px; text-align: center; }
    button { font-size: 16px; padding: 10px 16px; border-radius: 8px; border: none;
             background: #7c5cff; color: #fff; cursor: pointer; margin: 4px; }
    button:disabled { background: #555; cursor: default; }
    .tries { color: #ccc; margin-top: 15px; }
  </style>
</head>
<body>
  <div class="box">
    <h1>🎯 Guess the Number</h1>
    <p>I'm thinking of a number from 1 to 100.</p>
    <div class="msg" id="message">Make your first guess!</div>
    <input type="number" id="guess" min="1" max="100" autofocus>
    <br>
    <button id="guessBtn" onclick="makeGuess()">Guess</button>
    <button id="againBtn" onclick="newGame()" disabled>Play again</button>
    <div class="tries" id="tries">Guesses so far: 0</div>
  </div>

  <script>
    let number = 0;
    let tries = 0;

    function newGame() {
      number = Math.floor(Math.random() * 100) + 1;
      tries = 0;
      document.getElementById("message").textContent = "Make your first guess!";
      document.getElementById("tries").textContent = "Guesses so far: 0";
      document.getElementById("guess").value = "";
      document.getElementById("guess").disabled = false;
      document.getElementById("guess").focus();
      document.getElementById("guessBtn").disabled = false;
      document.getElementById("againBtn").disabled = true;
    }

    function makeGuess() {
      const box = document.getElementById("guess");
      const text = box.value.trim();
      const message = document.getElementById("message");

      if (text === "" || !/^\\d+$/.test(text)) {
        message.textContent = "Please type a whole number.";
        return;
      }

      const guess = parseInt(text, 10);
      if (guess < 1 || guess > 100) {
        message.textContent = "Pick a number between 1 and 100.";
        return;
      }

      tries++;
      document.getElementById("tries").textContent = "Guesses so far: " + tries;
      box.value = "";

      if (guess < number) {
        message.textContent = "Too low. Try higher!";
      } else if (guess > number) {
        message.textContent = "Too high. Try lower!";
      } else {
        message.textContent = "🎉 Yes! It was " + number + "! You got it in " + tries + " tries.";
        box.disabled = true;
        document.getElementById("guessBtn").disabled = true;
        document.getElementById("againBtn").disabled = false;
      }
    }

    // Pressing Enter also makes a guess.
    document.getElementById("guess").addEventListener("keydown", function (event) {
      if (event.key === "Enter") makeGuess();
    });

    newGame();
  </script>
</body>
</html>
"""


class GameHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/":
            body = PAGE.encode("utf-8")
            self.send_response(200)
            self.send_header("Content-Type", "text/html; charset=utf-8")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)
        else:
            self.send_error(404, "Page not found")

    def log_message(self, format, *args):
        pass  # keep the terminal quiet


if __name__ == "__main__":
    address = f"http://127.0.0.1:{PORT}"
    try:
        server = ThreadingHTTPServer(("127.0.0.1", PORT), GameHandler)
    except OSError:
        print(f"Port {PORT} is already in use. Close the other program using it, then try again.")
        raise SystemExit(1)

    print("=" * 50)
    print(f"Game running at: {address}")
    print("Copy that address into your browser if it doesn't open by itself.")
    print("Press Ctrl + C to stop.")
    print("=" * 50)

    try:
        webbrowser.open(address)
    except Exception:
        pass  # some editors can't open a browser; the address above still works

    try:
        server.serve_forever()
    except KeyboardInterrupt:
        print("\nGame stopped.")
    finally:
        server.server_close()
