Login System using PHP, HTML, and MYSQLI

<form action="includesTest/signup.php method="POSTS">
<input type="text" name="firstName" placeholder="First Name"> <br>
<input type="text" name="lastName" placeholder="Last Name"> <br>
<input type="text" name="email" placeholder="E-Mail"> <br>
<input type="password" name="pwd" placeholder="Password"> <br>
<button type="submit" name="submit"> Sign up! </button>
</form>

// DB file // XAMPP
<?php

$DBServerName = "localhost";  
$DBUser = "root";
$DBPwd = "";
$DBname = "Insert Database name";

$conn = mysqli_connect($DBServerName, $DBUser, $DBPwd, $DBname);


// Signup file 

<?php

INCLUDE_ONCE DB file

$first = $_POST['firstName'];
$last = $_POST['lastName'];
$email = $_POST['email'];
$pwd = $_POST['pwd'];

$sql = "INSERT INTO XYZ (DATABASE FIELDS) VALUES ('$first','$last','$email','$pwd');";
mysqli_query($conn, $sql)

header (Location ../(HREF)?signup=success)




