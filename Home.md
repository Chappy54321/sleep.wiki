``Welcome to the sleep wiki!
<html>
<head>
	<title>Sleep Calculator</title>
</head>
<body>
	<h1>Sleep Calculator</h1>
	<p>Enter your age to find out how much sleep you need:</p>
	<form>
		Age: <input type="number" name="age"><br>
		<input type="submit" value="Calculate">
	</form>
	<br>
	<p>Your recommended sleep time is:</p>
	<p id="output"></p>
	<script>
		function calculateSleep() {
			var age = document.getElementsByName("age")[0].value;
			if (age < 1) {
				document.getElementById("output").innerHTML = "Infants need at least 14-17 hours of sleep per day.";
			} else if (age >= 1 && age <= 2) {
				document.getElementById("output").innerHTML = "Toddlers need at least 12-14 hours of sleep per day.";
			} else if (age >= 3 && age <= 5) {
				document.getElementById("output").innerHTML = "Preschoolers need at least 11-13 hours of sleep per day.";
			} else if (age >= 6 && age <= 13) {
				document.getElementById("output").innerHTML = "School-aged children need at least 9-11 hours of sleep per day.";
			} else if (age >= 14 && age <= 17) {
				document.getElementById("output").innerHTML = "Teenagers need at least 8-10 hours of sleep per day.";
			} else if (age >= 18 && age <= 64) {
				document.getElementById("output").innerHTML = "Adults need at least 7-9 hours of sleep per day.";
			} else {
				document.getElementById("output").innerHTML = "Older adults need at least 7-8 hours of sleep per day.";
			}
		}
		document.getElementsByTagName("form")[0].addEventListener("submit", function(event) {
			event.preventDefault();
			calculateSleep();
		});
	</script>
</body>
</html>
